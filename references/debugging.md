# Deep debugging: when a node loads but doesn't show up

Everything here was learned shipping a node that loaded without a single exception, in the
same package as three working nodes, and still never appeared in the panel. Log-level bumps,
a private browser window, and a full container recreate all came back clean before the
actual cause surfaced.
The lesson that generalizes: **"loads without exception" and "registered and visible" are two
different claims, and n8n gives you almost no signal for the gap between them.**

---

## Gotcha #1: a codex category of `"AI"` hides the node from the panel search

If the node has a `<Node>.node.json` codex file with `"categories": ["AI", ...]`, on this n8n
version (2.18.x) the node is **filtered out of the standard node-panel search** — while still
loading and registering perfectly correctly on the backend. There is no error, no warning, no
log line. The node's description object is fully populated, its credentials resolve, its
`loadOptions` methods are wired — it is simply absent from what the search box returns.

**Symptom checklist that means this, not a loading problem:**
- The module requires without throwing (confirm with a temporary `try/catch` around the load,
  or just watch for exceptions in `N8N_LOG_LEVEL=debug` logs during startup).
- Other nodes in the *same package* show up fine.
- A full `docker compose down && up` (not just `restart`) doesn't fix it.
- A genuinely fresh private-window load (zero cache, zero cookies) doesn't fix it either.

**Fix:** drop `"AI"` from `categories`. Use `"Utility"` or `"Productivity"`, or delete the codex
file entirely — n8n falls back to categorizing the node under "Custom Nodes", which is a safe
default. A node filed under `"Productivity"` does not hit this filter.

This is genuinely the single most expensive gotcha in this file. Check it **first**, before
touching logs, loaders, or the browser, whenever a node loads cleanly but the panel shows
nothing.

---

## Gotcha #2: `displayOptions` inside a `collection`/`fixedCollection` can't reference an outer field

This one doesn't block the node from appearing — it blocks the *workflow* from saving, with:

```
Problem saving workflow
Could not resolve parameter dependencies. Max iterations reached! Hint: If `displayOptions`
are specified in any child parameter of a parent `collection` or `fixedCollection`, remove
the `displayOptions` from the child parameter.
```

n8n's own error message names the fix, but the trap is easy to walk into: a `collection`
(e.g. an "Options" advanced-settings box) whose children are conditionally shown based on a
*sibling of the collection itself* — not another field inside the same collection. Example
of the broken pattern:

```javascript
// Top-level property, outside any collection
{ displayName: 'Provider', name: 'provider', type: 'options', options: [...] }

// Inside an "Options" collection — THIS BREAKS
{
  displayName: 'Options',
  name: 'options',
  type: 'collection',
  options: [
    {
      displayName: 'Base URL',
      name: 'baseUrl',
      type: 'string',
      displayOptions: { show: { provider: ['gateway'] } },  // <- provider lives outside this collection
    },
  ],
}
```

This same pattern works fine at the *top level* (two sibling properties both outside any
collection, one gating the other) — it's specifically the collection/fixedCollection
boundary that the dependency resolver can't cross.

**Fix:** either hoist the field out of the collection to the top level (where conditional
`displayOptions` against a sibling works normally), or drop the `displayOptions` and let the
field always show inside the collection. The second is usually fine for advanced/optional
settings — a field that's irrelevant for one code path but harmless to leave visible costs
nothing at runtime.

**This won't surface while building or testing the node** — only when someone actually tries
to save a workflow using it. Don't treat a clean save-free test run as proof the node's
property tree is valid; save the workflow at least once before shipping.

---

## Ground truth: replicate n8n's own loader instead of guessing

When logs are silent and the browser panel is silent, stop trying to infer what happened from
the outside. n8n's custom-node loading is plain, synchronous, side-effect-free code — you can
just run it yourself, inside the same container, and read exactly what it returns. No auth, no
browser, no DevTools.

```bash
docker exec <container> sh -c '
CORE_BASE=$(find /usr/local/lib/node_modules/n8n/node_modules/.pnpm -maxdepth 1 -iname "n8n-core@*" | head -1)/node_modules/n8n-core
WORKFLOW_MODULES=$(find /usr/local/lib/node_modules/n8n/node_modules/.pnpm -maxdepth 1 -iname "n8n-workflow@*" | head -1)/node_modules
cat > /tmp/probe.js << EOF
// n8n-workflow does not resolve normally from a file this deep in a bind-mounted
// package — this mirrors the NODE_PATH trick LoadNodesAndCredentials.init() itself
// does at boot, so nested requires inside the node file actually resolve.
process.env.NODE_PATH = "$WORKFLOW_MODULES";
require("module").Module._initPaths();

const { CustomDirectoryLoader } = require("$CORE_BASE/dist/nodes-loader/custom-directory-loader.js");

(async () => {
  const loader = new CustomDirectoryLoader("/home/node/.n8n/custom", [], []);
  await loader.loadAll();
  console.log("LOADED NODE TYPES:", Object.keys(loader.nodeTypes));

  const yours = loader.nodeTypes["yourNodeName"];  // description.name, not the display name
  console.log("present:", !!yours);
  if (yours) {
    console.log("credentials:", JSON.stringify(yours.type.description.credentials));
    console.log("codex:", JSON.stringify(yours.type.description.codex));
  }
})();
EOF
node /tmp/probe.js
'
```

`CustomDirectoryLoader` is what actually handles a bind-mounted `~/.n8n/custom` folder — it
globs `**/*.node.js` under the whole custom directory (including inside `node_modules/`, which
is how an npm-installed package there gets picked up too), independent of the `n8n.nodes` array
in `package.json`. If you're testing a node installed as a real npm package elsewhere (not via
`N8N_CUSTOM_EXTENSIONS`), swap in `PackageDirectoryLoader` from the same `nodes-loader` folder,
pointed at the package directory instead.

If this prints your node in `LOADED NODE TYPES` with a sane `description`, the backend is not
the problem — stop debugging the loader and look at the frontend/panel side (gotcha #1 above,
or a stale browser state — see next section). If it throws or the node is missing from the
list, the exception or its absence tells you exactly where to look next, instead of guessing
from log silence.

Clean up `/tmp/probe.js` in the container when done; it's not part of the image.

---

## A restarted backend doesn't mean the browser saw it

The n8n editor is a single-page app. It fetches the node-types list once, on page load, and
then keeps a websocket open for live updates (executions, collaboration). When the backend
restarts, that websocket **reconnects automatically and silently** — the tab picks the
connection back up and even reopens whatever workflow was open, without a full page reload.
Node-types data fetched at the original page load is not part of what gets refreshed on
reconnect.

Practical effect: after fixing something server-side and restarting the container, checking
the *already-open* editor tab can show you stale state and look like the fix didn't work. Close
the tab and open a fresh one (or a real hard reload — not just watching the tab reconnect)
before concluding anything about whether a backend change took effect.

---

## Diagnostic order, updated

1. **Codex category check** (`grep categories` on the node's `.node.json`, if it has one) — free, instant, catches gotcha #1.
2. `N8N_LOG_LEVEL=debug` logs for exceptions during startup.
3. Loader replication (above) — settles "is it registered" with certainty.
4. A genuinely fresh page load (new tab / hard reload), not just an already-open tab.
5. Only then: package.json `n8n.nodes` paths, `dist/` contents, file permissions (the checks in SKILL.md section 9).

Saving a workflow that uses the node at least once, to catch gotcha #2, is a separate check —
do it regardless of whether the node showed up cleanly.
