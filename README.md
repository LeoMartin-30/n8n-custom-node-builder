# n8n custom node builder

How to scaffold, run, and install a private n8n community node on a self-hosted n8n, without the public npm registry.

The guide is [`SKILL.md`](SKILL.md). The copy-paste node is [`references/template-programmatic.md`](references/template-programmatic.md). The two failures that waste an afternoon are in [`references/debugging.md`](references/debugging.md):

- A codex category of `"AI"` hides a node that loaded cleanly.
- `displayOptions` inside a `collection` cannot depend on a field outside that collection. The workflow then refuses to save.

Local loop: scaffold from [n8n-io/n8n-nodes-starter](https://github.com/n8n-io/n8n-nodes-starter), then `npm run dev`. Ship with a `.tgz` into `~/.n8n/custom`, installed with `--legacy-peer-deps`.
