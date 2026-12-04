# mcp-use SDK agentic eval — 2026-12-04

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-04T14-05-12` · batch `47349912618-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m43s
- Median turns: 17
- Median tool calls: 24
- Median tokens in/out: 749211 / 6475
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The main wrong turn was the default npm scaffold’s CommonJS configuration: `npm init -y` produced `"type": "commonjs"`, and the first typecheck failed with `"The 'import.meta' meta-property is not allowed in files which will build into CommonJS output"` and `"the current file is a CommonJS module and cannot use 'await' at the top level."` The agent then changed the project to `"type": "module"` and adjusted `tsconfig.json`, after which `npx tsc --noEmit` succeeded.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The main wrong turn was a Zod compatibility mismatch: the first typecheck failed because the schema lacked the SDK-required JSON Schema facet, with `Property 'jsonSchema' is missing` and callback inputs consequently inferred as `unknown`. The agent recovered by modifying `package.json`, reinstalling, and rerunning `npx tsc --noEmit`, which then exited successfully, but the transcript does not show the exact dependency-version change.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The agent had to discover the SDK API by inspecting installed package files rather than using a skill or external docs: it ran `sed -n '1,220p' node_modules/mcp-use/README.md` and then examined `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, and `node-http.d.ts`, including the `listen(port?: number...)` signature.
