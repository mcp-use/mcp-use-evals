# mcp-use SDK agentic eval — 2026-12-21

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-21T14-05-22` · batch `50817603309-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 2m37s
- Median turns: 15
- Median tool calls: 28
- Median tokens in/out: 782472 / 6313
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The main SDK papercut was schema-version compatibility: the first typecheck rejected Zod schemas because ``Property 'jsonSchema' is missing``, with callback parameters consequently inferred as ``unknown``. The agent recovered by running ``npm install zod@'^4.1.12 && npx tsc --noEmit'`` and explicitly concluded that ``this SDK release requires Zod 4’s JSON Schema support``; clearer peer-dependency guidance could have avoided this iteration.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): API discovery required external/package inspection rather than proceeding directly: the agent fetched `npm view mcp-use readme --json`, then grepped declarations with `rg -n "resource\\(|streamable|listen\\(|serve\\(" node_modules/mcp-use` and opened `node_modules/mcp-use/dist/resources.d.ts` to determine resource and transport shapes.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The main time cost was SDK API discovery: the agent first fetched the npm metadata/readme (`npm view mcp-use readme`) and then inspected installed declarations with searches such as `rg -n "resource\\(" node_modules/mcp-use` and `sed -n '1,280p' node_modules/mcp-use/dist/server.d.ts`. It relied on the package readme’s documentation link, `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but did not fetch that URL; the concrete API shape came from `node_modules/mcp-use/dist/server.d.ts` and `node_modules/mcp-use/dist/resources.d.ts`.
