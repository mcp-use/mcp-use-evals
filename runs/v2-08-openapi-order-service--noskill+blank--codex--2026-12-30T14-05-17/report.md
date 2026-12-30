# mcp-use SDK agentic eval — 2026-12-30

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-30T14-05-17` · batch `52765766565-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m43s
- Median turns: 19
- Median tool calls: 23
- Median tokens in/out: 779062 / 8284
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The main friction was SDK/API discovery: the agent repeatedly inspected package internals, including `rg -n "fromOpenAPI|streamable|Streamable|MCPServer" node_modules/mcp-use`, opened `node_modules/mcp-use/dist/openapi/types.d.ts` and `server.d.ts`, and even searched minified implementation code with `rg -n "function registerOpenAPITools|registerOpenAPITools|requestBody|response\\.text" node_modules/mcp-use/dist/chunk-Y26DNVWA.js`. It similarly explored the MCP client package via `rg -n "StreamableHTTP.*Transport|listTools\\(|callTool\\("`, suggesting the required server and verification APIs were not immediately obvious from top-level documentation.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The main friction was API discovery through installed package internals rather than documentation: the agent searched `rg -n "fromOpenAPI|streamable|Streamable" node_modules/mcp-use` and then read `node_modules/mcp-use/dist/server.d.ts` plus `dist/openapi/types.d.ts` to determine `fromOpenAPI` and `listen` shapes. Client-side verification required several additional probes because the first search returned nothing: `find node_modules/@modelcontextprotocol/client ...` produced an empty result, followed by repeated searches for `StreamableHTTPClientTransport`, `listTools`, `callTool`, and `close()` across `.d.mts` files. No skill file or fetched docs URL appears; the resources used were npm metadata (`npm view mcp-use@2.0.4 ...`) and declarations under `node_modules`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The main friction was API discovery: the agent inspected installed declarations and implementation with `rg -n "fromOpenAPI|streamable|Streamable" node_modules/mcp-use` and then read `node_modules/mcp-use/dist/server.d.ts`, `openapi/index.d.ts`, and `openapi/types.d.ts`. It went deeper into generated internals via `rg -n "function registerOpenAPITools|registerOpenAPITools|requestBody|baseUrl" node_modules/mcp-use/dist/chunk-*.js`, suggesting the public surface did not immediately answer request-body/tool-shape questions.
