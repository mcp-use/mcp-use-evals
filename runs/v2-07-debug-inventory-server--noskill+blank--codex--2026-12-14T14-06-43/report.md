# mcp-use SDK agentic eval — 2026-12-14

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-14T14-06-43` · batch `49304465279-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m08s
- Median turns: 11
- Median tool calls: 13
- Median tokens in/out: 364264 / 3957
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The run was mostly direct, but the first inspection command was unnecessarily marked failed because it included Git status in a non-Git scaffold: `fatal: not a git repository (or any of the parent directories): .git`. SDK discovery required installing dependencies (`npm install` reported `added 58 packages`) and then grepping package internals for `class MCPServer|listen\(`; that search surfaced a large generated/minified bundle before the agent narrowed inspection to `node_modules/mcp-use/dist/config.d.ts` and `node_modules/mcp-use/dist/server.d.ts`. The agent explicitly needed this lookup to confirm listener behavior—`I’m checking the installed SDK interface so the HTTP listener explicitly honors PORT`—although the resulting source simply retained `await server.listen();`, so `PORT` behavior was implicit rather than obvious from the call site.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The first inspection command unnecessarily failed because it chained repository checks in a non-git workspace: `fatal: not a git repository (or any of the parent directories): .git`. SDK discovery also took an avoidable failed pass before dependencies were installed: `rg: node_modules/mcp-use: IO error ... No such file or directory`; the agent then ran `npm install --ignore-scripts` and repeated the search.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main discovery detour was checking SDK internals before dependencies existed: `rg ... node_modules/mcp-use` failed with `No such file or directory`, after which the agent ran `npm install` and then grepped `node_modules/mcp-use` for `listen(`, `class MCPServer`, and `streamable`. It ultimately relied on declaration files including `node_modules/mcp-use/dist/config.d.ts` and `node_modules/mcp-use/dist/server.d.ts` to confirm the listener configuration, then added `port: Number(process.env.PORT ?? 3000)` in `src/server.ts`.
