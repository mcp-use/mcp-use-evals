# mcp-use SDK agentic eval — 2026-12-25

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-25T14-04-59` · batch `51796640328-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 2m13s
- Median turns: 25
- Median tool calls: 32
- Median tokens in/out: 1267322 / 8843
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The agent spent substantial discovery effort reverse-engineering installed packages rather than using documentation: it searched `node_modules/mcp-use` for `"fromOpenAPI|StreamableHTTP|streamable"`, opened `dist/openapi/types.d.ts`, `dist/server.d.ts`, `README.md`, and inspected the minified implementation around `"registerOpenAPITools"`. It similarly searched the MCP client declarations for `"StreamableHTTPClientTransport"` and `"listTools\\(|callTool\\("`; no skill file or fetched docs URL appears in the transcript.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The agent spent substantial discovery time inspecting installed declarations and implementation rather than using a skill or fetched docs, running `rg -n "fromOpenAPI|Streamable|streamable|HTTP" node_modules/mcp-use` and later searching generated client declarations for `"StreamableHTTPClientTransport|class Client"`. It even inspected bundled SDK implementation with `rg -n "function fromOpenAPI|fromOpenAPI" node_modules/mcp-use/dist/*.js`, suggesting the public README/types did not immediately answer the needed API-shape questions.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The main friction was API discovery: the agent repeatedly inspected installed declarations and implementation internals, starting with `rg -n "fromOpenAPI|streamable|Streamable|http" node_modules/mcp-use` and later opening `node_modules/mcp-use/dist/chunk-Y26DNVWA.js` to understand generated request-body and parameter bindings. It also searched the MCP client package for transport and call APIs via `rg -n "Streamable.*HTTP|HTTP.*Transport|Client.*Transport"` and `rg -n "listTools\\(|callTool\\("`, suggesting the SDK’s intended verification-client import path was not immediately obvious.
