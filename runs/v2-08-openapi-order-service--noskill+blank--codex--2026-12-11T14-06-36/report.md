# mcp-use SDK agentic eval — 2026-12-11

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-11T14-06-36` · batch `48798500047-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m43s
- Median turns: 21
- Median tool calls: 26
- Median tokens in/out: 828423 / 7930
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The main wrong turn was relying on unexported/obsolete import paths, causing the first typecheck to fail with `Cannot find module 'mcp-use/dist/openapi/types.js'` and `Cannot find module '@modelcontextprotocol/client/streamableHttp.js'`. The agent recovered by inspecting installed declarations and package exports, using commands such as `sed -n '1,180p' node_modules/mcp-use/dist/server.d.ts`, `sed -n '1,220p' node_modules/mcp-use/dist/openapi/types.d.ts`, and `rg -n "Streamable|HTTP.*Transport|class Client"`; the produced files ultimately use public imports (`import type { OpenAPIDocument } from "mcp-use";` in `src/server.ts` and `import { Client, StreamableHTTPClientTransport } from "@modelcontextprotocol/client";` in `src/verify.ts`). This suggests package export/import discovery was the principal SDK papercut.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The agent had to discover the SDK API by inspecting installed declarations rather than using a skill or docs: `rg -n "fromOpenAPI|streamable" node_modules/mcp-use` followed by `sed -n '1,220p' node_modules/mcp-use/dist/server.d.ts` and `openapi/types.d.ts`. This successfully revealed `listen(port?: number...)` and the OpenAPI option types, but added setup/discovery work.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The main friction was API discovery through installed package internals rather than docs: the agent ran `rg -n "fromOpenAPI|streamable" node_modules/mcp-use` and inspected `node_modules/mcp-use/dist/server.d.ts` plus OpenAPI type declarations. One lookup assumed a nonexistent declaration file and failed with `node_modules/mcp-use/dist/index-node.d.ts: No such file or directory`, requiring a corrected follow-up inspection. No mcp-use skill file or fetched documentation URL appears in the transcript; the relied-on resources were npm metadata (`npm view mcp-use@2.0.4`) and `node_modules` declarations/source.
