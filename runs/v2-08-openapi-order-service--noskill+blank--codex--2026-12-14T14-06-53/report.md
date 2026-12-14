# mcp-use SDK agentic eval — 2026-12-14

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-14T14-06-53` · batch `49304465279-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m52s
- Median turns: 26
- Median tool calls: 35
- Median tokens in/out: 1336703 / 9794
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The agent relied heavily on installed package internals rather than a skill file or fetched docs, first searching `node_modules/mcp-use` for `"fromOpenAPI|streamable|Streamable|MCPServer"` and then inspecting `dist/server.d.ts`, `dist/openapi/types.d.ts`, and `README.md`. Discovering the generated request shape required digging into minified implementation with `fold -w 240 node_modules/mcp-use/dist/chunk-Y26DNVWA.js`; one attempted inspection command also failed with `unexpected EOF while looking for matching \`''`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The agent spent noticeable discovery effort inspecting installed declarations and implementation shape rather than relying on documentation, first running `rg -n "fromOpenAPI|Streamable|streamable|createHTTP" node_modules/mcp-use node_modules/@mcp-use` and then reading `node_modules/mcp-use/dist/server.d.ts` and `node_modules/mcp-use/dist/openapi/types.d.ts`. It also queried package metadata up front with `npm view mcp-use@2.0.4 version dependencies peerDependencies --json`, which exposed the required peer dependency before installation.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The agent relied heavily on installed package internals rather than a skill file or fetched documentation, first running `rg -n "fromOpenAPI|streamable|Streamable" node_modules/mcp-use` and then inspecting `node_modules/mcp-use/dist/server.d.ts`, `openapi/types.d.ts`, and `README.md`. It also searched the transitive MCP client declarations for `StreamableHTTPClientTransport`, suggesting some discovery friction around how to verify streamable HTTP.
