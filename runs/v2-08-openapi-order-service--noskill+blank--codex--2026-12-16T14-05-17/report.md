# mcp-use SDK agentic eval — 2026-12-16

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-16T14-05-17` · batch `49814760294-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m53s
- Median turns: 23
- Median tool calls: 29
- Median tokens in/out: 1117169 / 9631
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The main time sink was SDK/API discovery from package artifacts rather than documentation: the agent ran `npm pack mcp-use@2.0.4`, inspected `/tmp/mcp-use-pkg-204/package/dist/server.d.ts`, `/tmp/mcp-use-pkg-204/package/dist/openapi/types.d.ts`, and later queried `node_modules/mcp-use/dist/index-node.js` with `rg`. Two discovery commands exited unsuccessfully (`"exitCode":1`) while searching for `fromOpenAPI`, `baseUrl`, and `tags`, suggesting the README did not make the needed API shape immediately discoverable. No mcp-use skill file or fetched docs URL appears; the resources used were npm metadata, the packed declaration files, README, and installed `node_modules`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The main friction was API discovery: the agent repeatedly inspected installed package internals rather than relying on documentation, including `rg -n "fromOpenAPI|streamable" node_modules/mcp-use`, reading `node_modules/mcp-use/dist/server.d.ts` and `openapi/types.d.ts`, and even extracting minified implementation around `function createInputBindings`. It similarly searched the MCP client package for `StreamableHTTPClientTransport`, `listTools`, and `callTool`. This investigation did uncover the non-obvious generated request-body shape: `bodyInputName=getJsonRequestBodySchema(operation.requestBody)===void 0?void 0:"body"`, which the verifier then used at `src/verify.ts`: `arguments: { body: { sku: "green-tea", quantity: 2 } }`. No skill file or fetched docs URL appears in the transcript; the resources used were npm metadata and `node_modules` declarations/implementation.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The agent relied heavily on installed-package inspection rather than external docs, searching `node_modules/mcp-use` with `rg -n "fromOpenAPI|Streamable|streamable|MCPServer"` and then reading `dist/openapi/types.d.ts`, `dist/server.d.ts`, the README, and even minified implementation code via `rg -n "function registerOpenAPITools|registerOpenAPITools" node_modules/mcp-use/dist/chunk-Y26DNVWA.js`. It also inspected the MCP client’s declarations to discover transport usage, but first guessed obsolete paths and hit `sed: can't read node_modules/@modelcontextprotocol/client/dist/esm/client/index.d.ts: No such file or directory`, then recovered by reading the package exports and `dist/index.d.mts`.
