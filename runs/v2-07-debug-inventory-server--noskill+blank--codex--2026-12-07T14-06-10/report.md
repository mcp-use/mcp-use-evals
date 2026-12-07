# mcp-use SDK agentic eval — 2026-12-07

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-07T14-06-10` · batch `47837539287-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m02s
- Median turns: 13
- Median tool calls: 14
- Median tokens in/out: 364709 / 3936
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The agent initially tried to inspect SDK internals before dependencies existed; `rg ... node_modules/mcp-use` failed with `No such file or directory`, after which it ran `npm install`. It then guessed the listener API incorrectly as an options object, and typechecking exposed the actual signature: `Argument of type '{ port: number; }' is not assignable to parameter of type 'number'.` The corrected source uses `await server.listen(Number.isNaN(port) ? 3000 : port);` (`src/server.ts`).
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The main friction was API discovery before dependencies were installed: the first SDK grep, `ls node_modules/mcp-use 2>/dev/null && rg ...`, failed with `exitCode:2`, requiring `npm install` before inspection could continue. The agent then leaned on installed package declarations rather than a skill file or fetched docs, reading `node_modules/mcp-use/dist/server.d.ts` and finding “`Options accepted by MCPServer.listen`” plus the example “`await server.listen(3000);`”. It concluded that bare `await server.listen()` handled the environment behavior: “`The SDK’s listen() already supplies the required PORT-then-3000 behavior and serves streamable HTTP at /mcp.`”
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main discovery detour was probing SDK internals before dependencies existed: `rg: node_modules/mcp-use: IO error ... No such file or directory`, followed by `npm install` and another search for `class MCPServer|listen\(|streamable|transport|tool\(`. The agent then relied on installed declaration files rather than a skill file or fetched docs, inspecting `node_modules/mcp-use/dist/server.d.ts` and its `ListenOptions`/`MCPServer.listen` documentation to confirm HTTP behavior.
