# mcp-use SDK agentic eval — 2026-12-28

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-28T14-06-02` · batch `52310995252-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (2/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 2/2 |

## pass^k

pass^2: 100% (1/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

- Median duration: 2m10s
- Median turns: 17
- Median tool calls: 25.5
- Median tokens in/out: 875947.5 / 8298.5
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

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The main wrong turn was a package configuration conflict: `package.json` contained both `"type": "module"` and a later `"type": "commonjs"`, causing `TS1309: The current file is a CommonJS module and cannot use 'await' at the top level.` The agent inspected the file, removed the duplicate CommonJS setting, and the next `npx tsc --noEmit` succeeded.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The agent relied heavily on installed-package inspection rather than a skill or fetched docs, running `sed -n '1,480p' node_modules/mcp-use/dist/server.d.ts`, `sed -n '1,360p' node_modules/mcp-use/dist/resources.d.ts`, and grepping for `"resource\\(|Streamable|streamable|node-http|listen"` to discover the API shape.
