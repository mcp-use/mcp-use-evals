# mcp-use SDK agentic eval — 2026-12-28

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-28T14-05-58` · batch `52310995252-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m01s
- Median turns: 9
- Median tool calls: 10
- Median tokens in/out: 287450 / 3545
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The main SDK-discovery friction was confirming startup and port behavior: the agent said it was “`checking the installed SDK’s HTTP startup contract`” and grepped `node_modules/mcp-use/dist`; the decisive declaration documented that `listen()` uses `PORT` and has “`@defaultValue \`3000\``.” No skill file or external docs URL was used; the initial file search showed only “`src/server.ts`,” “`tsconfig.json`,” and “`package.json`.”
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The main discovery detour was checking the SDK before dependencies existed: `rg ... node_modules/mcp-use` returned `No such file or directory`, after which the agent ran `npm install` and repeated the search. It then leaned on installed package declarations and docs—`node_modules/mcp-use/dist/server.d.ts`, `node_modules/mcp-use/dist/config.d.ts`, `node_modules/mcp-use/README.md`, and `node_modules/mcp-use/dist/tools.d.ts`—to confirm the HTTP API, including the declaration example `await server.listen(3000);`. No skill file or external docs URL appears in the transcript.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main discovery cost was confirming listener behavior: the agent said it was “`checking the installed SDK’s HTTP listener options so PORT is honored explicitly`,” then searched `node_modules/mcp-use` for “`class MCPServer|listen\(`” and inspected `node_modules/mcp-use/dist/server.d.ts`, `config.d.ts`, and `README.md`. The declarations clarified that `listen` accepts only “`host?: string`,” while the final source relied on the SDK behavior documented in its comment: `// mcp-use resolves PORT before falling back to 3000.` No skill file or external docs URL was used; the visible resources were installed declarations, implementation files, and `node_modules/mcp-use/README.md`.
