# mcp-use SDK agentic eval — 2026-11-30

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-11-30T14-05-37` · batch `46434849569-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (2/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 2/2 |

## pass^k

pass^2: 100% (1/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

- Median duration: 1m47s
- Median turns: 16.5
- Median tool calls: 19.5
- Median tokens in/out: 670876 / 6936
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 1

- `infra.agent`: 1

## SDK path

- `mcp-use`: 2
- `unknown`: 1

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The agent relied heavily on installed package internals rather than external docs, first grepping `node_modules/mcp-use` with `rg -n "fromOpenAPI|streamable|Streamable"` and then reading `node_modules/mcp-use/dist/server.d.ts` and `node_modules/mcp-use/dist/openapi/types.d.ts` to discover `fromOpenAPI`, `/mcp`, and `listen()` behavior.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The agent relied heavily on installed-package inspection to discover the API shape, first running `rg -n "fromOpenAPI|Streamable|streamable|MCPServer" node_modules/mcp-use` and then reading `node_modules/mcp-use/dist/server.d.ts` and `node_modules/mcp-use/dist/openapi/types.d.ts`. One discovery attempt assumed an unbundled runtime file and failed with `rg: node_modules/mcp-use/dist/server.js: No such file or directory`; the agent recovered by listing `node_modules/mcp-use/dist` and searching the bundled JavaScript files.
