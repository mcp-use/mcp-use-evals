# mcp-use SDK agentic eval — 2026-12-09

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-09T14-06-20` · batch `48319503372-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m22s
- Median turns: 14
- Median tool calls: 20
- Median tokens in/out: 606406 / 5326
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The main friction was SDK API discovery: the agent inspected the installed package rather than relying on a skill or external docs, first running `find node_modules/mcp-use ... && sed -n '1,220p' node_modules/mcp-use/README.md`, then reading `dist/server.d.ts`, `dist/resources.d.ts`, `dist/config.d.ts`, and `dist/tools.d.ts`. It also searched implementation/type files with `rg -n "resourceTemplate" node_modules/mcp-use/README.md node_modules/mcp-use/dist`, suggesting resource templates and HTTP startup shape required direct package exploration.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The agent had notable API-discovery friction: it first fetched the npm metadata/readme via `npm view mcp-use readme`, then searched installed declarations with `rg -n "resource\\(|resourceTemplate|listen\\(" node_modules/mcp-use/dist/*.d.ts` and inspected `node_modules/mcp-use/dist/server.d.ts` plus `resources.d.ts` to determine the resource and transport APIs. It did not use a skill file; the transcript instead shows the docs link only through the README: `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The main wrong turn was installing Zod 3, which caused the first typecheck to fail because mcp-use expected a schema exposing `jsonSchema`: `Property 'jsonSchema' is missing` and `Type 'ZodObject<...>' is not assignable to type 'StandardSchemaWithJSON<unknown, unknown>'`. The agent diagnosed this by inspecting installed versions—`mcp-use@2.13.2 ... zod@4.6.7` versus project-level `zod@3.25.76`—then updated the dependency; the next run reported `removed 4 packages, changed 1 package` and typechecked successfully. This dependency compatibility requirement was not apparent from `mcp-use`’s displayed peer dependencies, which listed only `@mcp-use/client`, `react`, `react-dom`, and `vite`.
