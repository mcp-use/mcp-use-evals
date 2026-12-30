# mcp-use SDK agentic eval — 2026-12-30

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-30T14-05-18` · batch `52765766565-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 0m58s
- Median turns: 11
- Median tool calls: 12
- Median tokens in/out: 344589 / 3812
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The main avoidable detour was probing SDK internals before dependencies existed: the first search returned `node_modules/mcp-use: No such file or directory`, after which the agent ran `npm install` and repeated the same `rg` search. It then relied on installed declaration files rather than a skill or fetched docs, specifically reading `node_modules/mcp-use/dist/server.d.ts`, where the API example showed `await server.listen(3000)` and described `MCPServer.listen`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The main lost time was SDK discovery before dependencies were installed: the agent first grepped `node_modules/mcp-use` and received `No such file or directory`, then ran `npm install` and repeated the grep. It ultimately relied on SDK declarations in `node_modules/mcp-use/dist/server.d.ts`, where `listen(port?: number...)` documents port precedence as “the argument, `PORT`, `config.port`, then `3000`.” An initial repository check also produced avoidable noise because `git status --short` failed with `fatal: not a git repository`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The first inspection command was marked failed because it bundled `git status --short` into a directory without Git metadata, yielding `fatal: not a git repository (or any of the parent directories): .git`; this was harmless but avoidable.
