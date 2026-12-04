# mcp-use SDK agentic eval — 2026-12-04

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-04T14-05-09` · batch `47349912618-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m01s
- Median turns: 14
- Median tool calls: 17
- Median tokens in/out: 563472 / 4667
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The main discovery friction was attempting SDK inspection before dependencies existed: `ls node_modules/mcp-use` failed with `No such file or directory`, after which the agent ran `npm install`. It then leaned heavily on grepping installed package internals—`rg -n "class MCPServer|listen\\(|streamable|transport|http" node_modules/mcp-use`—and inspected `node_modules/mcp-use/dist/server.d.ts`, `config.d.ts`, and the package README rather than using a skill file or fetching external docs.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The main avoidable detour was running TypeScript before installing dependencies: `npx tsc --noEmit` caused npm to fetch the unrelated deprecated `tsc@2.0.4`, producing `This is not the tsc command you are looking for`; only afterward did the agent recognize `Dependencies are not installed in this workspace yet` and run `npm install`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main discovery detour was probing SDK internals before dependencies existed: `rg ... node_modules/mcp-use` failed with `No such file or directory`, after which the agent ran `npm install`. It then leaned on grepping installed `node_modules`, first with a broad search that surfaced a large minified bundle, and later narrowed to `node_modules/mcp-use/dist/server.d.ts`, where it found `listen(port?: number | undefined, options?: ListenOptions)` and the example `await server.listen(3000);`. No mcp-use skill file or external docs URL was used in the visible transcript.
