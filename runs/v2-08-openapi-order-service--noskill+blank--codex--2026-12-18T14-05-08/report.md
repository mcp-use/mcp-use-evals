# mcp-use SDK agentic eval — 2026-12-18

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-18T14-05-08` · batch `50311046624-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 3m21s
- Median turns: 24
- Median tool calls: 26
- Median tokens in/out: 1102722 / 10339
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The main discovery friction was SDK API shape: the agent searched installed declarations and implementation with `rg -n "fromOpenAPI|Streamable|streamable|httpStream|listen\\(" node_modules/mcp-use` and then inspected `node_modules/mcp-use/dist/server.d.ts`, `openapi/types.d.ts`, and `index.d.ts`. No skill file or external docs URL was used; the run relied on grepping `node_modules`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The agent had notable discovery friction and relied heavily on installed package internals rather than a skill file or fetched documentation. It first queried npm metadata with `npm view mcp-use@2.0.4`, then repeatedly grepped declarations and bundled implementation: `rg -n "fromOpenAPI|streamable|Streamable|MCPServer" node_modules/mcp-use`, inspected `node_modules/mcp-use/dist/openapi/types.d.ts`, and read the minified generator in `node_modules/mcp-use/dist/chunk-Y26DNVWA.js`. It similarly searched `@modelcontextprotocol/client` declarations for `StreamableHTTPClientTransport`, `listTools`, and `callTool`. This investigation surfaced the non-obvious generated request shape: `"The SDK’s OpenAPI generator uses a body argument for JSON request bodies"`, reflected in `src/verify.ts` as `arguments: { body: { sku: "green-tea", quantity: 2 } }`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The run passed, but SDK discovery consumed substantial effort through direct package inspection: the agent searched `node_modules/mcp-use` for `"fromOpenAPI|streamable|StreamableHTTP|MCPServer"`, opened `dist/server.d.ts`, `dist/openapi/types.d.ts`, and even inspected the minified `chunk-Y26DNVWA.js` implementation. This was needed to discover the generated request-body shape: `"Its OpenAPI adapter generates a single \`body\` tool argument for JSON request bodies"`.
