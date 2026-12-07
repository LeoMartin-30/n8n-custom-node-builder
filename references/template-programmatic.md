# Annotated programmatic node template

A copy-paste starting point that already avoids every gotcha in `references/debugging.md`.
Written for the TypeScript/starter monorepo layout (`nodes/YourService/YourService.node.ts`);
strip the types for a plain-JS single-node package.

## File layout

```
nodes/YourService/
├── YourService.node.ts       # description + execute()
├── YourService.node.json     # codex metadata — OPTIONAL, see note below
├── icon.svg                  # light theme
└── icon-dark.svg             # dark theme
```

If the API needs npm packages or Node built-ins that n8n's lint forbids importing directly
into a node file (`@n8n/community-nodes/no-restrictedimports`), re-export them from a
`RestrictedImports.ts` file in the same folder (it's the one file exempted in
`eslint.config.mjs`) and import from there instead.

## The codex file — optional, and a known trap if you get the category wrong

```json
{
  "node": "n8n-nodes-yourservice.yourService",
  "nodeVersion": "1.0",
  "codexVersion": "1.0",
  "categories": ["Utility"],
  "resources": {
    "primaryDocumentation": [{ "url": "https://docs.yourservice.com" }]
  }
}
```

**Never put `"AI"` in `categories`** — on this n8n version it silently removes the node from
the standard panel search, even though the node registers correctly. See
`references/debugging.md` gotcha #1. If you don't need the documentation links, skip this file
entirely; n8n defaults an uncategorized custom node to "Custom Nodes", which is safe.

## The node

```typescript
import {
	IDataObject,
	IExecuteFunctions,
	INodeExecutionData,
	INodeType,
	INodeTypeDescription,
	NodeApiError,
	NodeConnectionTypes,
	NodeOperationError,
} from 'n8n-workflow';

export class YourService implements INodeType {
	description: INodeTypeDescription = {
		displayName: 'Your Service',
		name: 'yourService',
		icon: { light: 'file:icon.svg', dark: 'file:icon-dark.svg' },
		group: ['transform'],
		version: 1,
		// Eligible for use as an AI Agent tool. Drop this if the node has side effects
		// an agent shouldn't trigger unsupervised.
		usableAsTool: true,
		// If a field can fall back to a "Custom" free-text value (see Model below),
		// branch the subtitle on it too, or it shows the literal word "custom".
		subtitle: '={{ $parameter["operation"] }}',
		description: 'One sentence: what this node does and which API it wraps',
		defaults: { name: 'Your Service' },
		inputs: [NodeConnectionTypes.Main],
		outputs: [NodeConnectionTypes.Main],
		credentials: [
			// Reuse a built-in credential type when the API genuinely matches one —
			// saves the user a redundant credential setup:
			//   { name: 'openAiApi', required: true }   — anything OpenAI-compatible
			//   { name: 'googleApi', required: true }   — Google service account
			// Only write a bespoke credential when the auth shape does not fit an existing type.
			{ name: 'yourServiceApi', required: true },
		],
		properties: [
			{
				displayName: 'Operation',
				name: 'operation',
				type: 'options',
				noDataExpression: true,
				default: 'list',
				options: [
					{ name: 'List', value: 'list', action: 'List items' },
					{ name: 'Get', value: 'get', action: 'Get an item' },
				],
			},
			{
				displayName: 'Item ID',
				name: 'itemId',
				type: 'string',
				default: '',
				required: true,
				hint: 'The ID as shown in the Your Service dashboard URL',
				// Top-level sibling referencing top-level sibling — this is fine.
				// The trap (see debugging.md gotcha #2) is only when the CHILD lives
				// inside a collection/fixedCollection and the field it depends on
				// does not.
				displayOptions: { show: { operation: ['get'] } },
			},
			// --- Dropdown + "Custom" escape hatch -------------------------------
			// Use this shape for any field whose valid values evolve over time
			// (model IDs, API versions) and that you can't or don't want to
			// live-fetch. Cheaper to maintain than a loadOptions call, better UX
			// than a bare free-text field.
			{
				displayName: 'Model',
				name: 'model',
				type: 'options',
				default: 'model-a',
				required: true,
				description: 'Which model variant to use',
				options: [
					{ name: 'Custom', value: 'custom', description: 'Enter any model ID not listed above' },
					{ name: 'Model A', value: 'model-a', description: 'Fast, cheap default' },
					{ name: 'Model B', value: 'model-b', description: 'Higher quality, slower' },
				],
			},
			{
				displayName: 'Custom Model ID',
				name: 'customModel',
				type: 'string',
				default: '',
				required: true,
				placeholder: 'model-c-preview',
				hint: 'The exact model ID from the provider catalog',
				displayOptions: { show: { model: ['custom'] } },
			},
			// --- Advanced options collection ------------------------------------
			// Every child here is either unconditional, or its displayOptions only
			// reference OTHER fields inside this same collection. Never reach
			// outside the collection from in here — see debugging.md gotcha #2.
			{
				displayName: 'Options',
				name: 'options',
				type: 'collection',
				placeholder: 'Add Option',
				default: {},
				options: [
					{
						displayName: 'Timeout (Ms)',
						name: 'timeout',
						type: 'number',
						default: 30000,
						description: 'How long to wait for the API before failing',
						typeOptions: { minValue: 1000 },
					},
				],
			},
		],
	};

	async execute(this: IExecuteFunctions): Promise<INodeExecutionData[][]> {
		const items = this.getInputData();
		const returnData: INodeExecutionData[] = [];

		for (let i = 0; i < items.length; i++) {
			try {
				const operation = this.getNodeParameter('operation', i) as string;
				const options = this.getNodeParameter('options', i, {}) as IDataObject;
				const model = resolveModel(this, i);

				const response = await this.helpers.httpRequestWithAuthentication.call(
					this,
					'yourServiceApi',
					{
						method: 'GET',
						url: `https://api.yourservice.com/v1/${operation}`,
						qs: { model },
						json: true,
						timeout: (options.timeout as number | undefined) ?? 30000,
					},
				);

				returnData.push({ json: response as IDataObject, pairedItem: { item: i } });
			} catch (error) {
				if (this.continueOnFail()) {
					returnData.push({
						json: { error: (error as Error).message },
						pairedItem: { item: i },
					});
					continue;
				}
				if ((error as { response?: unknown }).response) {
					throw new NodeApiError(this.getNode(), error as never, { itemIndex: i });
				}
				throw new NodeOperationError(this.getNode(), error as Error, { itemIndex: i });
			}
		}

		return [returnData];
	}
}

/** The "Custom" option in the Model dropdown reveals a free-text field. */
function resolveModel(context: IExecuteFunctions, itemIndex: number): string {
	const model = context.getNodeParameter('model', itemIndex) as string;
	if (model !== 'custom') return model;
	return (context.getNodeParameter('customModel', itemIndex) as string).trim();
}
```

## Checklist before calling it done

- [ ] `package.json` → `keywords` includes `n8n-community-node-package`, `n8n.nodes` path resolves, `n8nNodesApiVersion: 1`.
- [ ] Codex file (if any) does **not** list `"AI"` in `categories`.
- [ ] No property inside a `collection`/`fixedCollection` has `displayOptions` pointing at a field outside that collection.
- [ ] Every property has a `description` or `hint` — especially IDs, credential-shaped fields, and anything with a non-obvious default.
- [ ] `pairedItem: { item: i }` on every pushed output.
- [ ] `timeout` set on every `httpRequest`/`httpRequestWithAuthentication` call.
- [ ] Built the tarball, installed it fresh, and confirmed the node both **shows up in the panel** and **saves in a workflow** — those are two separate failure modes (see `references/debugging.md`), and neither one proves the other works.