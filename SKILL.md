---
name: n8n-custom-node-builder
description: >
  Scaffold, build, install, and ship a custom n8n community node for a
  self-hosted n8n. Use it to create a node, wrap an API, package a node,
  publish to ~/.n8n/custom, or ship a private node without the public npm
  registry. Also for the n8n-node CLI, the n8n node starter, declarative vs
  programmatic nodes, and the install pitfalls: isolated-vm compile errors,
  a node that does not show up in the panel, custom-folder permissions.
model: sonnet
---

# n8n custom node builder

This skill walks you through the full lifecycle of a custom n8n community node on a self-hosted n8n, without publishing to the public npm registry.

The opinionated default for a private instance: programmatic node, packaged as a `.tgz`, installed via a bind-mounted `~/.n8n/custom/` folder. No image rebuild, no npm registry.

The opinionated default for **local development**: scaffold from [`n8n-io/n8n-nodes-starter`](https://github.com/n8n-io/n8n-nodes-starter), use the `@n8n/node-cli` tooling (`npm run dev` for hot-reload, `npm run build` for the TS pipeline). Iteration is way faster than rebuilding tarballs.

For the full copy-paste node template, see `references/template-programmatic.md`. For deeper debugging — including two gotchas that will otherwise cost you a full afternoon each — see `references/debugging.md`.

## When to use each workflow

| Goal | Use |
|---|---|
| Iterate on a node locally with hot-reload | **Starter scaffold + `npm run dev`** (section 5b) |
| Test in the same n8n install you use day-to-day | **npm link** (section 5b) |
| Final smoke test in a clean Docker container | **Tarball + Docker** (section 6) |
| Ship to a self-hosted n8n | **Tarball + bind-mount** (section 7) |

---

## 1 — Decide before you scaffold

### Declarative or programmatic?

Both are valid. For a private node, **default to programmatic** — it's faster to write, easier to debug, and doesn't constrain you when the API doesn't fit a clean REST mold.

| Pick **declarative** if… | Pick **programmatic** if… |
|---|---|
| The API is straight REST with predictable URLs and JSON | You need pre/post-processing, retry orchestration, conditional logic |
| You want it eligible for the "verified community node" badge on n8n Cloud | The node stays private |
| Auth fits one of n8n's standard credential types | You want to read the token from `$vars.SOMETHING` |

If you're unsure, write programmatic. Switching styles later is cheap; getting trapped in declarative routing constraints mid-build is expensive.

### Authentication: credentials UI or `$vars`?

| Use **credentials UI** when… | Use **`$vars.TOKEN`** when… |
|---|---|
| Multiple workflows reuse the same secret across users | One token serves the whole instance, rotated upstream |
| You want n8n to encrypt the secret at rest in its DB | A daily workflow already manages token refresh |
| Distributing the node externally | Internal-only, simpler ops |

For one token that serves the whole instance, use the second column. The node exposes a `Bearer Token` field with default `={{ $vars.YOUR_TOKEN_NAME }}` and the user never has to touch it.

### JavaScript or TypeScript source?

Both work in the starter scaffold (`allowJs: true` in `tsconfig.json`). Keep existing JS nodes as-is when porting; write new nodes in TS only when you want the static-type net. n8n loads compiled JS either way.

Parse the external API at the boundary. If the node can be retried by n8n, the second call converges to the same end state. When a local test path exists, write the failing test first. Done means the Docker loop in section 6 (install the tarball, run the node), not a clean compile.

---

## 2 — Project structure

### Single-node package (legacy / minimum viable)

```
n8n-nodes-<service>/
├── package.json
├── index.js
├── README.md
├── LICENSE.md
└── nodes/
    └── <Service>/
        ├── <Service>.node.js
        └── <service>.svg
```

No `src/`, no `dist/`, no TypeScript build. JS lives where it's executed. Use this when shipping a one-off node directly via `.tgz` and you don't want any build tooling.

### Monorepo from the starter (recommended going forward)

```
n8n-nodes-<service>/
├── package.json                 # @n8n/node-cli scripts, files: ["dist"]
├── tsconfig.json                # allowJs: true, outDir: ./dist
├── eslint.config.mjs            # imports @n8n/node-cli/eslint
├── .gitignore                   # node_modules, dist, *.tgz
├── README.md
├── credentials/                 # optional credentials classes
├── icons/                       # optional shared icons
└── nodes/
    └── YourService/
        ├── YourService.node.ts
        ├── YourService.node.json
        └── yourservice.svg
```

Naming: `n8n-nodes-<lowercase-service>` — n8n's loader keys off this prefix. Class names in PascalCase (`YourService`, not `yourservice`).

---

## 3 — The package.json that actually loads

Three things gate discovery — get them wrong and `npm install` succeeds but the node panel stays empty:

1. **`keywords` must contain `n8n-community-node-package`.** Without it, n8n classifies the package as "not a node" and silently skips it.
2. **`n8n.nodes` paths must resolve.** They're relative to the package root.
3. **`n8nNodesApiVersion: 1`** — required, no other valid value as of n8n 1.x.

### Minimal package.json (legacy single-node, no build step)

```json
{
  "name": "n8n-nodes-yourservice",
  "version": "1.0.0",
  "keywords": ["n8n-community-node-package"],
  "license": "MIT",
  "main": "index.js",
  "files": ["index.js", "nodes", "README.md", "LICENSE.md"],
  "n8n": {
    "n8nNodesApiVersion": 1,
    "nodes": ["nodes/YourService/YourService.node.js"]
  },
  "engines": { "node": ">=18.10" },
  "peerDependencies": { "n8n-workflow": "*" }
}
```

### Starter-based package.json (recommended)

```json
{
  "name": "n8n-nodes-yourservice",
  "version": "0.1.0",
  "keywords": ["n8n-community-node-package", "n8n"],
  "license": "MIT",
  "scripts": {
    "build": "n8n-node build",
    "build:watch": "tsc --watch",
    "dev": "n8n-node dev",
    "lint": "n8n-node lint",
    "lint:fix": "n8n-node lint --fix",
    "pack:tgz": "npm run build && npm pack"
  },
  "files": ["dist"],
  "n8n": {
    "n8nNodesApiVersion": 1,
    "strict": false,
    "credentials": [],
    "nodes": [
      "dist/nodes/YourService/YourService.node.js"
    ]
  },
  "devDependencies": {
    "@n8n/node-cli": "*",
    "eslint": "9.39.4",
    "prettier": "3.8.3",
    "release-it": "20.0.1",
    "typescript": "5.9.3"
  },
  "peerDependencies": { "n8n-workflow": "*" }
}
```

Note `files: ["dist"]` — the tarball ships compiled output, not source. `strict: false` lets JS-only nodes coexist with TS ones. Always use `--legacy-peer-deps` when installing tarballs into `~/.n8n/custom/` — otherwise npm tries to fetch `n8n-workflow` and chokes on the `isolated-vm` native compile.

---

## 4 — Writing the node

A programmatic node is one class with a `description` object and an `execute()` method:

```javascript
'use strict';
const { NodeApiError, NodeOperationError } = require('n8n-workflow');

class YourService {
  constructor() {
    this.description = { /* properties, operations, etc. */ };
  }
  async execute() {
    const items = this.getInputData();
    const out = [];
    for (let i = 0; i < items.length; i++) {
      try {
        // read params with this.getNodeParameter('name', i, default)
        // call this.helpers.httpRequest({ method, url, qs, body, headers, json: true })
        // push { json: response, pairedItem: { item: i } }
      } catch (e) {
        if (this.continueOnFail()) { out.push({ json: { error: e.message } }); continue; }
        if (e.response) throw new NodeApiError(this.getNode(), e, { itemIndex: i });
        throw e;
      }
    }
    return [out];
  }
}

module.exports = { YourService };
```

For the full annotated template (property descriptors, `displayOptions`, `fixedCollection` for line items, error handling), read `references/template-programmatic.md`.

### Conventions worth keeping

- **Module export shape:** `module.exports = { ClassName }` (named export). n8n iterates `Object.values(require(file))` so this works.
- **`subtitle` expression:** show the operation/resource on the canvas — `={{ $parameter["operation"] + ": " + $parameter["resource"] }}`. Saves a click when scanning a workflow. If a field can switch between a dropdown and a free-text fallback (see below), branch the subtitle expression on that too, or it'll show the literal `"custom"` sentinel instead of the real value.
- **`$vars` defaults:** for the auth token field, set `default: '={{ $vars.YOUR_TOKEN_NAME }}'`.
- **Reuse a built-in credential type when the API genuinely matches one** — `openAiApi` for anything OpenAI-compatible, `googleApi` for a Google service account. Saves the user from setting up a redundant custom credential, and it's what `httpRequestWithAuthentication` expects as its first argument either way. Only write a bespoke `.credentials.ts` when the auth shape genuinely doesn't fit an existing type (custom headers, a compound token).
- **Dropdown + "Custom" escape hatch for a field whose valid values evolve** (model IDs, API versions, anything you can't or don't want to live-fetch): a `type: 'options'` list of the common values plus a `Custom` entry, paired with a second `type: 'string'` property shown only `displayOptions: { show: { theField: ['custom'] } }`. Cheaper and more maintainable than trying to live-fetch a list from an API that doesn't make it easy, and better UX than a bare free-text field. The `Model` field in `references/template-programmatic.md` is the reference.
- **Give every property a `description` or `hint`** — `description` shows as a tooltip, `hint` as small text under the field. A property with neither is the single most common "how do I know what to put here" support question. GCP project/region IDs, credential-shaped fields, and anything with a non-obvious default are the ones people actually forget.
- **Validate IDs before the API call.** A regex check that throws `NodeOperationError` is more debuggable than a 404.
- **`pairedItem`** on every output — n8n needs it to track which input produced which output.
- **Always set `timeout: 30000`** on `httpRequest` calls.
- **Codex category: avoid `"AI"`.** If you add a `<Node>.node.json` codex file at all, keep `categories` to things like `"Utility"` or leave the file out entirely (defaults to "Custom Nodes"). See the pitfalls below — this one is silent and expensive.
- **Never let a property inside a `collection`/`fixedCollection` reference a parameter outside that collection in its `displayOptions`.** Also covered below — it doesn't fail until someone tries to save the workflow.

### Anti-patterns

- Don't hand-roll auth retry inside the node. Use n8n's *Retry on Fail* node config.
- Don't `console.log` everywhere — n8n captures stdout but it's noisy. Throw clear errors.
- Don't add a "Server" select unless you actually have a second environment.

---

## 5 — Build the tarball (single-node legacy flow)

```bash
cd n8n-nodes-yourservice
npm pack
```

Produces `n8n-nodes-yourservice-1.0.0.tgz`. Verify:

```bash
tar -tzf n8n-nodes-yourservice-1.0.0.tgz
```

Expected: `package/package.json`, `package/index.js`, `package/nodes/...`, plus `README.md` and `LICENSE.md`. Anything else means the `files` whitelist is wrong.

Smoke test that the JS parses (legacy flow):

```bash
mkdir -p /tmp/n8n-stub/node_modules/n8n-workflow
cat > /tmp/n8n-stub/node_modules/n8n-workflow/index.js <<'EOF'
class NodeApiError extends Error { constructor(_n,e){ super(e.message||'api'); } }
class NodeOperationError extends Error { constructor(_n,m){ super(m); } }
module.exports = { NodeApiError, NodeOperationError };
EOF

cd /tmp/n8n-stub
node -e "
  const M = require('module');
  const orig = M._resolveFilename;
  M._resolveFilename = (r,p) => r==='n8n-workflow' ? require('path').resolve('node_modules/n8n-workflow') : orig.apply(this,arguments);
  const m = require('/path/to/n8n-nodes-yourservice/nodes/YourService/YourService.node.js');
  const inst = new m.YourService();
  console.log('OK -', inst.description.displayName, 'props:', inst.description.properties.length);
"
```

If that prints "OK", the node loads. From here on, failures are environment-specific, not code.

---

## 5b — Local dev loop with the starter scaffold (recommended)

This is the modern path. It uses `@n8n/node-cli` from `n8n-nodes-starter` and replaces the "build tgz → Docker → restart" cycle with a hot-reloaded local n8n.

### Bootstrap a new monorepo from the starter

```bash
mkdir n8n-nodes-yourservice && cd n8n-nodes-yourservice
git clone --depth 1 https://github.com/n8n-io/n8n-nodes-starter.git .
rm -rf .git nodes/Example nodes/GithubIssues credentials/*
# Edit package.json: rename, replace nodes/credentials arrays, keep scripts
# Drop your node folder into nodes/
npm install
```

### Option A — `npm run dev` (fastest iteration)

`@n8n/node-cli` starts a local n8n with the package wired in, watches source files, hot-reloads on save.

```bash
npm run dev
# n8n opens at http://localhost:5678
# edit nodes/<X>/<X>.node.{ts,js} → save → reload the editor tab
```

If the CLI prompts to install a local n8n, accept — it goes into `node_modules` and stays sandboxed to this project.

### Option B — `npm link` into a system-wide n8n install

Use when you want the same n8n you use day-to-day (with existing workflows and credentials).

```bash
# Once per machine
npm install -g n8n

# In the monorepo
npm run build
npm link

# Hook the link into ~/.n8n/custom
mkdir -p ~/.n8n/custom && cd ~/.n8n/custom
[ -f package.json ] || npm init -y
npm link n8n-nodes-<org>

# Start n8n
n8n start
```

After source edits: `npm run build` → reload the n8n editor tab.

### Iteration loop comparison

| Loop | Edit-to-test latency | Setup cost |
|---|---|---|
| `npm run dev` | <2s (hot reload) | none (CLI manages n8n) |
| `npm link` + global n8n | ~5s (build + reload) | one-time `npm install -g n8n` |
| `.tgz` + Docker | 30s+ (rebuild + container restart) | Docker running |

Use `.tgz` + Docker only when you're about to ship to production — it's the final pre-flight, not the daily loop.

---

## 6 — Final smoke test with Docker (pre-prod check)

```bash
mkdir -p /tmp/n8n-custom
npm run pack:tgz
cp n8n-nodes-yourservice-1.0.0.tgz /tmp/n8n-custom/

docker run -d --name n8n-test \
  -p 5678:5678 \
  -v /tmp/n8n-custom:/home/node/.n8n/custom \
  -e N8N_CUSTOM_EXTENSIONS=/home/node/.n8n/custom \
  -e N8N_LOG_LEVEL=debug \
  n8nio/n8n:latest

# Install AS THE NODE USER — running as root creates root-owned files n8n can't traverse
docker exec -u node n8n-test sh -c '
  cd /home/node/.n8n/custom &&
  [ -f package.json ] || npm init -y &&
  npm install --legacy-peer-deps ./n8n-nodes-yourservice-1.0.0.tgz
'

docker restart n8n-test
sleep 8

# Verify the loader saw it
docker logs n8n-test 2>&1 | grep -iE "custom|community|yourservice|loaded.*nodes" | tail -20
```

Open `http://localhost:5678` and search for your node in the panel.

### The six pitfalls that cost the most time

1. **`isolated-vm` compile error during `npm install`.** Cause: npm tries to install `n8n-workflow` (peer dep), which pulls native modules. Fix: always pass `--legacy-peer-deps`.
2. **No load message in logs.** Cause: n8n logs custom-node discovery at *debug* level only. Fix: set `N8N_LOG_LEVEL=debug`. Absence at info ≠ failure.
3. **Node panel doesn't show the node — files check out, package.json checks out.** Before re-checking section 3 (keywords, `n8n.nodes` paths), check the node's `.node.json` codex file (if it has one) for `"categories": ["AI", ...]`. On this n8n version, an "AI" category makes an otherwise perfectly-registered node invisible in the standard panel search — confirmed by loading the exact same `CustomDirectoryLoader` code n8n uses, directly inside the container, and seeing the node come back in the loaded list while the browser panel showed nothing. Dropping "AI" from `categories` (or deleting the codex file) fixed it immediately. This one cost a multi-hour session because every other lead (loader logs, browser cache, private window, full container recreate) came back clean — the node genuinely was registered, just filtered from view. See `references/debugging.md` for the exact reproduction steps.
4. **"Could not resolve parameter dependencies. Max iterations reached!" when saving the workflow** — the node loads and shows up fine, so this one only bites once someone actually tries to use it. Cause: a property inside a `collection` or `fixedCollection` has `displayOptions` referencing a parameter *outside* that collection (e.g. an "Options" collection's child field gated on a top-level "Provider" dropdown). n8n's own hint names the fix exactly: remove the `displayOptions` from the child parameter. There is no conditional-inside-a-collection workaround — either hoist the field to the top level, or make it always visible.
5. **Files owned by root, n8n can't read them.** Cause: `docker exec` defaults to root. Fix: use `docker exec -u node`, or `chown -R node:node`.
6. **A restarted/recreated container doesn't fix it, and neither does the already-open editor tab.** A websocket reconnect (which the n8n editor does silently after the backend comes back) is not a page load — the frontend's in-memory node-types list survives the reconnect untouched. Close the tab and open a fresh one (or a genuine hard reload), not just wait for the tab to reconnect, before concluding a backend fix didn't work.

For more, see `references/debugging.md`.

---

## 7 — Ship to a self-hosted n8n

The GUI's *Install community node* form only accepts public npm packages, so a private node goes through `~/.n8n/custom/`.

**Two options. Default to A.**

### Option A — Bind-mount + npm install (recommended)

One-time compose change:

```yaml
# docker-compose / values.yaml
volumes:
  - /opt/n8n/custom:/home/node/.n8n/custom
environment:
  N8N_CUSTOM_EXTENSIONS: /home/node/.n8n/custom
```

Per-version: drop the `.tgz` on the host, run `npm install --legacy-peer-deps ./...tgz` inside the container as `node`, restart. No image rebuild.

### Option B — Bake into the image

```Dockerfile
USER root
COPY n8n-nodes-yourservice-1.0.0.tgz /tmp/
RUN cd /home/node/.n8n/custom && \
    npm init -y && \
    npm install --legacy-peer-deps /tmp/n8n-nodes-yourservice-1.0.0.tgz && \
    rm /tmp/n8n-nodes-yourservice-1.0.0.tgz && \
    chown -R node:node /home/node/.n8n
USER node
```

Trade-off: every node update = full image rebuild + redeploy.

### What to write down with the change

- **What the node does** (one sentence: which API, which operations).
- **Auth model** — credentials UI or `$vars.SOMETHING`. Name the variable.
- **Side effects** — does it write anywhere? rate limits? known fragility?
- **Test evidence** — the node loads in the panel and one execution succeeds locally.
- **Update process** — replace the `.tgz` and restart. A code-only update does not need an image rebuild.

## 8 — Iteration: shipping v1.1, v1.2…

Bump `version` in `package.json`. `npm run pack:tgz` (or `npm pack` for legacy). Drop the new `.tgz` in `/opt/n8n/custom`. Run the install command. Restart.

```bash
docker compose exec -u node n8n sh -c '
  cd /home/node/.n8n/custom &&
  npm install --legacy-peer-deps ./n8n-nodes-yourservice-1.1.0.tgz
'
docker compose restart n8n
```

n8n's package-lock tracks the version, so rollback is `npm install ./...1.0.0.tgz` again.

---

## 9 — When things still don't work

In order, the diagnostic chain:

```bash
# 1. Did npm install actually wire the dep?
docker exec n8n-test cat /home/node/.n8n/custom/package.json

# 2. Does the inner package have the right metadata?
docker exec n8n-test cat /home/node/.n8n/custom/node_modules/n8n-nodes-yourservice/package.json

# 3. Are the node files where n8n.nodes claims they are?
docker exec n8n-test ls /home/node/.n8n/custom/node_modules/n8n-nodes-yourservice/dist/nodes/

# 4. Permissions correct?
docker exec n8n-test ls -la /home/node/.n8n/custom/node_modules/

# 5. n8n loader output (debug level required)
docker logs n8n-test 2>&1 | grep -iE "custom|community|yourservice|loadNodes"

# 6. Still nothing, and the module clearly loads without exceptions? Stop guessing from
#    logs — run n8n's own loader class directly inside the container and read its actual
#    output. This is the technique that finally cracked the "AI category hides the node"
#    bug (pitfall #3 above): the module loaded fine, the panel showed nothing, and no log
#    line explained the gap. See `references/debugging.md` for the exact snippet
#    (needs a NODE_PATH / Module._initPaths() trick to resolve n8n-workflow from inside
#    the container).
```

For local-dev failures (using the starter):

```bash
# Verify build output matches n8n.nodes paths
ls dist/nodes/
cat package.json | jq .n8n.nodes

# Force a fresh build
rm -rf dist && npm run build

# Confirm npm link wiring
npm ls -g --depth=0 | grep n8n-nodes
ls -la ~/.n8n/custom/node_modules/
```

`references/debugging.md` has the full ground-truth technique — replicating n8n's own node loader inside the container, which settles "is it registered or not" definitively when logs and the browser panel both stay silent. (The obvious-looking shortcut, curling `/types/nodes.json` yourself, needs an authenticated session and isn't worth fighting for — the loader replication doesn't need any auth at all.)

---

## Before you choose the operations

Read the API's own docs first. The node wraps what the API actually does, not a guessed resource list.
