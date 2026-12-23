# mcp-use SDK agentic eval — 2026-12-23

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-23T14-04-24` · batch `51350890307-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m25s
- Median turns: 11
- Median tool calls: 14
- Median tokens in/out: 364894 / 4591
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The main friction was dependency/API discovery: the first attempt to inspect SDK types failed because dependencies were absent—`rg: node_modules/mcp-use: IO error ... No such file or directory`—so the agent had to run `npm install` before proceeding. It then leaned on package-local resources rather than a skill file or fetched docs, grepping `node_modules/mcp-use` for `class MCPServer|listen\(` and reading `node_modules/mcp-use/README.md`, `dist/server.d.ts`, and `dist/config.d.ts` to confirm the listener API.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The agent initially tried to inspect SDK internals before dependencies existed, hitting `rg: node_modules/mcp-use: IO error ... No such file or directory`; it then ran `npm install` specifically to “`verify the actual mcp-use 2.0.4 server API rather than guessing`.” After installation, it leaned on package declarations in `node_modules/mcp-use/dist/config.d.ts`, finding that `listen()` uses `PORT` and has `@defaultValue 3000`; no skill file or external docs URL appears in the transcript.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The run was mostly direct, but initial repository inspection produced avoidable noise because it assumed Git metadata: `fatal: not a git repository (or any of the parent directories): .git`. The next inspection also exited with code 1 while checking dependencies, after which the agent had to run `npm install`; installation surfaced unrelated warnings including `5 vulnerabilities (1 moderate, 4 high)` and an unapproved `esbuild@0.28.2` install script.
