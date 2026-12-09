# mcp-use SDK agentic eval — 2026-12-09

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-09T14-06-18` · batch `48319503372-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m42s
- Median turns: 21
- Median tool calls: 24
- Median tokens in/out: 786063 / 8424
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The agent spent substantial discovery effort inspecting installed SDK internals rather than relying on a direct OpenAPI example, grepping `node_modules/mcp-use/dist` for `"fromOpenAPI|Streamable|streamable|MCPServer"` and then opening `node_modules/mcp-use/dist/openapi/types.d.ts`, `server.d.ts`, and the bundled implementation to determine that generated request bodies use a `body` argument: `"its generated OpenAPI adapter uses a \`body\` tool argument"`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The main friction was SDK API discovery: before writing code, the agent repeatedly inspected package internals with `rg -n "fromOpenAPI|streamable|Streamable" node_modules/mcp-use`, read `node_modules/mcp-use/dist/server.d.ts` and `openapi/types.d.ts`, and even searched bundled implementation code via `rg -n "function registerOpenAPITools|requestBody|body" node_modules/mcp-use/dist/chunk-Y26DNVWA.js`. This suggests the shipped declarations/README were usable but required substantial node_modules spelunking to determine `fromOpenAPI`, `listen`, tag filtering, and request-body argument shape; the eventual tool schema confirmed the non-obvious wrapper as `"required":["body"]`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The agent relied heavily on installed package internals rather than docs or a skill file: it ran `rg -n "fromOpenAPI|Streamable|streamable" node_modules/mcp-use`, opened `node_modules/mcp-use/dist/server.d.ts` and `openapi/types.d.ts`, inspected bundled implementation for `"requestBody|pathParams|query"`, and later read the official client SDK declarations for `StreamableHTTPClientTransport`. No docs URL or mcp-use skill file appears in the transcript.
