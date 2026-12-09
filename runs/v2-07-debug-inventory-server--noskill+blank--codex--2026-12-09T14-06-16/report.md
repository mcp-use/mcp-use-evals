# mcp-use SDK agentic eval — 2026-12-09

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-09T14-06-16` · batch `48319503372-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m05s
- Median turns: 12
- Median tool calls: 18
- Median tokens in/out: 537888 / 4485
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The main wrong turn was verification via the bundled CLI: after `npx mcp-use client --help`, the agent tried `npx mcp-use client connect inventory-check http://127.0.0.1:3111/mcp`, which reported both `[mcp-use] installing @mcp-use/client…` and then `[mcp-use] @mcp-use/client is not installed.` This surprising auto-install/failure behavior forced a switch to hand-written `curl` JSON-RPC requests and later dependency cleanup; the transcript shows `fileChange({"event":"modify","path":"package.json"})` followed by a guard checking `if (pkg.dependencies['@mcp-use/client']) process.exit(1)`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The main discovery detour was checking SDK internals before dependencies existed: `ls: cannot access 'node_modules/mcp-use': No such file or directory`. After `npm install`, the agent leaned on grepping `node_modules` for API shape—`rg -n "class MCPServer|interface.*Listen|listen\\(" node_modules/mcp-use`—and inspected `node_modules/mcp-use/dist/server.d.ts`, whose example showed `await server.listen(3000);`. No skill file or fetched docs URL appears in the transcript.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main discovery detour was searching the SDK before dependencies existed: `rg: node_modules/mcp-use: IO error ... No such file or directory`, followed by `npm install`. After installation, the agent first ran a broad grep that dumped minified bundle content beginning `node_modules/mcp-use/dist/chunk-GX6PGIEO.js:1`, then narrowed to the useful declaration file, `node_modules/mcp-use/dist/server.d.ts`, where the example explicitly showed `await server.listen(3000);`. Thus, it leaned on grepping installed SDK types rather than a skill file or fetched documentation.
