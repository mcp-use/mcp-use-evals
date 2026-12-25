# mcp-use SDK agentic eval — 2026-12-25

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-25T14-04-48` · batch `51796640328-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m09s
- Median turns: 12
- Median tool calls: 14
- Median tokens in/out: 430434 / 4681
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The run was mostly direct, but SDK discovery took a small detour: the agent first tried `rg -n "class MCPServer|interface MCPServer|listen\\(" node_modules/mcp-use node_modules/@mcp-use`, only to receive `ls: cannot access 'node_modules': No such file or directory`. It then ran `npm install` and leaned on installed package artifacts rather than a skill file or external docs, inspecting `node_modules/mcp-use/dist/server.d.ts` and the bundled README via `rg -n -C 3 "\\.listen|PORT|streamable" node_modules/mcp-use/README.md`. The declaration’s example, `await server.listen(3000);`, supplied the listener shape used in `src/server.ts`: `await server.listen(port);`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The main discovery friction was that dependencies were initially absent: the SDK search returned `find: ‘node_modules/mcp-use’: No such file or directory`, so the agent had to run `npm install` before inspecting API shape. It then leaned on installed declarations rather than a skill file or fetched docs, using `rg -n "class MCPServer|listen\\(" node_modules/mcp-use` and reading `node_modules/mcp-use/dist/server.d.ts`, where the example showed `await server.listen(3000);`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main discovery detour was checking SDK internals for HTTP/port behavior: the agent said, `I’ll also confirm the SDK’s HTTP/port configuration before changing startup behavior.` Its first grep failed because dependencies were absent: `node_modules/mcp-use: No such file or directory`; after `npm install`, it relied on `node_modules/mcp-use/dist/server.d.ts`, `config.d.ts`, `index.d.ts`, and the packaged README rather than a skill file or external docs URL. The declaration’s example, `await server.listen(3000);`, could plausibly create uncertainty around whether no-argument `listen()` honors `PORT`, although the agent ultimately retained `await server.listen();`.
