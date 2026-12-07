# mcp-use SDK agentic eval — 2026-12-07

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-07T14-06-20` · batch `47837539287-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (2/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 2/2 |

## pass^k

pass^2: 100% (1/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

- Median duration: 1m55s
- Median turns: 24
- Median tool calls: 28.5
- Median tokens in/out: 1240986.5 / 9929.5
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

- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The main discovery cost was reconstructing API shape from installed declarations rather than a skill file or fetched docs: the agent ran `rg -n "fromOpenAPI|streamable|Streamable" node_modules/mcp-use` and inspected `node_modules/mcp-use/dist/server.d.ts`, `openapi/types.d.ts`, and the MCP client declarations. One inspection command took a wrong turn and exited 2 because it requested a nonexistent file: `sed -n '1,160p' node_modules/mcp-use/dist/index-node.d.ts`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The main SDK papercut was export discovery: the first typecheck failed with `Cannot find module 'mcp-use/openapi'`, so the agent inspected `node_modules/mcp-use/package.json` exports and `node_modules/mcp-use/dist/index.d.ts`; the package exposed only `"."`, `"./react"`, `"./node"`, etc., before the source was corrected to `import type { OpenAPIDocument } from "mcp-use"`.
