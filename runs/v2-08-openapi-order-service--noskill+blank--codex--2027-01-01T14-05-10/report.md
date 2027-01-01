# mcp-use SDK agentic eval — 2027-01-01

Run `v2-08-openapi-order-service--noskill+blank--codex--2027-01-01T14-05-10` · batch `53149020654-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m42s
- Median turns: 16
- Median tool calls: 25
- Median tokens in/out: 723278 / 8428
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The agent relied on package metadata and installed SDK internals rather than a skill file or fetched docs: it ran `npm view mcp-use@2.0.4 version dependencies peerDependencies --json`, searched `node_modules/mcp-use` for `"fromOpenAPI|Streamable|streamable|MCPServer"`, and inspected `node_modules/mcp-use/dist/openapi/types.d.ts` plus `server.d.ts`. API discovery had one wrong turn when it assumed `node_modules/mcp-use/dist/server.js` existed; the command failed with `IO error ... No such file or directory`, after which it listed the dist directory and found implementation code in `chunk-Y26DNVWA.js`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The agent relied heavily on installed package internals rather than docs, first searching `node_modules/mcp-use` with `rg -n "fromOpenAPI|streamable|StreamableHTTP|MCPServer"` and then reading `node_modules/mcp-use/dist/openapi/types.d.ts` and `server.d.ts`. This discovery had minor command friction: one lookup failed with `node_modules/mcp-use/dist/server.js: No such file or directory`, and two searches produced `regex parse error` / `unclosed group`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The main discovery cost was learning the SDK API directly from the installed package: the agent inspected `node_modules/mcp-use/dist/server.d.ts`, `node_modules/mcp-use/dist/openapi/types.d.ts`, and `node_modules/mcp-use/README.md`, then searched implementation chunks with `rg -n "requestBody|pathParams|query|parameters" node_modules/mcp-use/dist/chunk-*.js`. No skill file or external docs URL was used; package metadata and contents were instead explored via `npm view mcp-use@2.0.4` and `npm pack mcp-use@2.0.4 --dry-run`.
