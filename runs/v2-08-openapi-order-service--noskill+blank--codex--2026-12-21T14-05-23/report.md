# mcp-use SDK agentic eval — 2026-12-21

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-21T14-05-23` · batch `50817603309-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 2m14s
- Median turns: 16
- Median tool calls: 20
- Median tokens in/out: 521111 / 6379
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The agent relied heavily on inspecting installed SDK internals rather than external documentation, first grepping declarations with `rg -n "fromOpenAPI|Streamable|streamable|Http" node_modules/mcp-use/dist` and then reading `node_modules/mcp-use/dist/server.d.ts`, `openapi/types.d.ts`, and the minified `chunk-Y26DNVWA.js` implementation for `registerOpenAPITools`. This discovery work established the `listen` return shape and OpenAPI behavior, but added several exploratory calls before implementation.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The main SDK friction was API-shape discovery through installed package internals: the agent ran `rg -n "fromOpenAPI|streamable|Streamable|MCPServer" node_modules/mcp-use` and inspected `node_modules/mcp-use/dist/server.d.ts`, `node_modules/mcp-use/dist/openapi/types.d.ts`, bundled JavaScript, and `node_modules/mcp-use/README.md`. No external docs or skill file appears in the transcript; the visible resources were node_modules declarations, implementation files, and the packaged README.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The agent relied primarily on grepping installed SDK declarations rather than external docs or a skill file, using `rg -n "fromOpenAPI|streamable|Streamable" node_modules/mcp-use` and inspecting `node_modules/mcp-use/dist/server.d.ts` plus `dist/openapi/types.d.ts`. This discovery step established the API shape, but the bundled OpenAPI document then required two typing fixes: the first typecheck rejected readonly structures with `Type ... is not assignable to type 'OpenAPIDocument'`, and the second still reported that the widened document `is not assignable to type 'OpenAPIDocument'`, especially around path operations and parameters.
