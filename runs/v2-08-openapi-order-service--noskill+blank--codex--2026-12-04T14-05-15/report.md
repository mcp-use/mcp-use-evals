# mcp-use SDK agentic eval — 2026-12-04

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-04T14-05-15` · batch `47349912618-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m55s
- Median turns: 22
- Median tool calls: 25
- Median tokens in/out: 791596 / 8726
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The agent relied heavily on installed SDK internals rather than external docs, explicitly searching `node_modules/mcp-use` with `rg -n "fromOpenAPI|StreamableHTTP|streamable"` and reading `dist/server.d.ts`, `dist/openapi/types.d.ts`, and `README.md`. This clarified that `listen()` “defaults to `/mcp`” and exposed the `fromOpenAPI` and `listen` signatures.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The agent relied heavily on installed package declarations rather than a skill file or fetched docs, first searching `rg -n "fromOpenAPI|streamable|Streamable" node_modules/mcp-use` and then inspecting `node_modules/mcp-use/dist/server.d.ts`, `openapi/types.d.ts`, and the MCP client declarations. This discovery took several probes before implementation and verification, including separate searches for `listen(`, `StreamableHTTPClientTransport`, `listTools(`, and `callTool(`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The main time sink was API discovery through installed package internals rather than documentation. The agent first queried npm metadata with `npm view mcp-use@2.0.4 version description repository.url`, then repeatedly grepped declarations and bundled output using `rg -n "fromOpenAPI|streamable|Streamable" node_modules/mcp-use`, `sed -n '1,220p' node_modules/mcp-use/dist/server.d.ts`, and `rg -n "StreamableHTTP.*Transport|ClientTransport|class Client" node_modules/@modelcontextprotocol/client/dist/index.d.mts`. The client package layout added friction: `find node_modules/@modelcontextprotocol -maxdepth 3 -type f -name '*.d.ts'` returned no files, after which the agent inspected `.d.mts` files directly. No skill file or fetched docs URL appears in the transcript.
