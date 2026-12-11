# mcp-use SDK agentic eval — 2026-12-11

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-11T14-06-32` · batch `48798500047-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 0m54s
- Median turns: 10
- Median tool calls: 14
- Median tokens in/out: 376299 / 3677
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The first inspection command was marked failed because it assumed Git metadata that was absent: `fatal: not a git repository (or any of the parent directories): .git`. The agent then spent several calls discovering SDK shape by grepping installed declarations and README—`rg -n "class MCPServer|listen\\(|streamable|Streamable|PORT|transport" node_modules/mcp-use` and `sed -n '1,260p' node_modules/mcp-use/dist/server.d.ts`—rather than using a skill file or fetched docs URL. This did confirm the relevant API directly, including `listen(port?: number | undefined, options?: ListenOptions)` and the documented precedence `the argument, PORT, config.port, then 3000`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The agent first tried to inspect the SDK before dependencies were available, receiving `dependencies not installed`, then spent about nine seconds on `npm install` (`added 58 packages... in 9s`). Its initial broad grep for `"listen|streamable|http|transport"` hit a large minified bundle (`node_modules/mcp-use/dist/chunk-GX6PGIEO.js:1`), so it narrowed the search to declarations and ultimately relied on `node_modules/mcp-use/dist/server.d.ts`, where the example explicitly showed `await server.listen(3000);`. No skill file or external docs URL appears in the transcript; the useful API discovery came from grepping `node_modules/mcp-use/dist`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main discovery friction was confirming the SDK’s listen behavior: the agent searched installed internals with `rg -n "listen\\(|streamable|PORT|transport|MCPServer" node_modules/mcp-use` and then opened `node_modules/mcp-use/dist/server.d.ts`, rather than using a skill file or fetched documentation. That search initially dumped a large minified bundle beginning `node_modules/mcp-use/dist/chunk-GX6PGIEO.js:1`, creating noisy output before the declaration file exposed the useful `MCPServer.listen` API.
