# mcp-use SDK agentic eval — 2026-11-30

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-11-30T14-05-33` · batch `46434849569-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m11s
- Median turns: 10
- Median tool calls: 16
- Median tokens in/out: 415525 / 4194
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The main discovery detour was checking SDK internals before dependencies existed: `rg: node_modules/mcp-use: IO error for operation on node_modules/mcp-use: No such file or directory`, followed by `npm install`. After installation, the agent leaned on grepping `node_modules` rather than a skill file or external docs, first hitting a noisy bundled file (`node_modules/mcp-use/dist/chunk-GX6PGIEO.js:1:...`) and then finding the useful declaration example in `node_modules/mcp-use/dist/server.d.ts`: `await server.listen(3000);`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The main discovery detour was checking SDK internals before dependencies existed: `rg ... node_modules/mcp-use` failed with `No such file or directory`, after which the agent ran `npm install` and repeated the search. It then leaned on local package resources rather than a skill file or fetched docs, specifically `node_modules/mcp-use/README.md` and `node_modules/mcp-use/dist/server.d.ts`; the declaration clarified the API with `Options accepted by {@link MCPServer.listen}` and the example `await server.listen(3000);`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main SDK papercut was the `listen` signature. The agent first passed an options object and hit `TS2345: Argument of type '{ port: number; }' is not assignable to parameter of type 'number'.` It then corrected the call to `await server.listen(Number.isFinite(port) ? port : 3000);`. To confirm the API shape and endpoint behavior, it leaned on installed package declarations by running `rg ... 'listen\\(|basePath|class MCPServer' node_modules/mcp-use/dist` rather than a skill file or fetched documentation.
