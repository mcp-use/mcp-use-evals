# mcp-use SDK agentic eval — 2026-12-07

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-07T14-06-12` · batch `47837539287-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m28s
- Median turns: 14
- Median tool calls: 21
- Median tokens in/out: 692021 / 5732
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The agent had to discover the SDK API from package artifacts rather than relying on a skill: it fetched the npm metadata/readme with `npm view mcp-use readme --json`, then grepped declarations using `rg -n "resource\\(" node_modules/mcp-use/dist` and inspected `node_modules/mcp-use/dist/resources.d.ts` plus `server.d.ts` for resource callbacks and `listen()` behavior.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The run passed, but API discovery required several detours. The agent first queried npm metadata and the package README (`npm view mcp-use version description repository.url dist-tags --json`, `npm view mcp-use readme --json`), then relied heavily on installed declarations by grepping `node_modules`: `rg -n "resourceTemplate|resource\\(|listen\\(" node_modules/mcp-use/dist/*.d.ts` and reading `resources.d.ts`, `server.d.ts`, and `tools.d.ts`. This suggests the README alone did not provide enough concrete API shape for resources, templates, and HTTP startup.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The agent had to discover the SDK API rather than relying on a skill: it first queried npm with `npm view mcp-use readme`, then inspected installed declarations using `rg -n "resource\\(" node_modules/mcp-use` and `sed -n '1,280p' node_modules/mcp-use/dist/server.d.ts`. This suggests the resource/template and listen APIs were not immediately obvious from the package entry point.
