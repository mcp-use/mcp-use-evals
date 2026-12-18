# mcp-use SDK agentic eval — 2026-12-18

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-18T14-05-23` · batch `50311046624-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m22s
- Median turns: 10
- Median tool calls: 14
- Median tokens in/out: 348054 / 3727
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The agent lost a little time to environment assumptions. Its first compound inspection command stopped at `fatal: not a git repository`, so it had to rerun file inspection separately. It also tried `ls node_modules/mcp-use` before installing dependencies and received `No such file or directory`, then recovered with `npm install`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The first inspection command was needlessly marked failed because it appended Git status in a non-Git workspace: `fatal: not a git repository (or any of the parent directories): .git`. Dependency setup also added overhead before SDK investigation, with `npm ls` reporting `UNMET DEPENDENCY mcp-use@2.0.4` and the agent then running `npm install`; installation surfaced ecosystem noise including `5 vulnerabilities (1 moderate, 4 high)` and an unapproved `esbuild@0.28.2` install script warning.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main discovery detour was assuming repository metadata existed: `git status --short && find ...` stopped at `fatal: not a git repository`, so the agent needed a second file-discovery command, `rg --files`, to locate the three project files. Dependency/API inspection also took several steps because `find node_modules` initially returned `No such file or directory`; the agent then ran `npm install`, which reported `added 58 packages` plus `5 vulnerabilities (1 moderate, 4 high)` and an `esbuild` install-script warning.
