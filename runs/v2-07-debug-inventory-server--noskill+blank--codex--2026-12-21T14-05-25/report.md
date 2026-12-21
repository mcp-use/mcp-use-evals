# mcp-use SDK agentic eval — 2026-12-21

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-21T14-05-25` · batch `50817603309-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m37s
- Median turns: 10
- Median tool calls: 16
- Median tokens in/out: 509834 / 4092
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The main friction was SDK API discovery around HTTP port handling. The agent first searched before dependencies existed and got `node_modules/mcp-use: No such file or directory`, then ran `npm install`, grepped the installed package, and finally found the relevant declaration in `node_modules/mcp-use/dist/config.d.ts`: `TCP port listen() binds when neither an explicit port nor PORT is set.` No skill file or external docs URL was used; the transcript shows reliance on `rg` against `node_modules/mcp-use`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The main discovery detour was probing the SDK before dependencies existed: `rg: node_modules/mcp-use: IO error for operation on node_modules/mcp-use: No such file or directory`, followed by `npm install`. After installation, the agent leaned on SDK declarations and bundled implementation rather than a skill file or external docs, inspecting `node_modules/mcp-use/dist/server.d.ts` and confirming the API from `listen(port?: number | undefined, options?: ListenOptions)` and `await server.listen(3000)`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main SDK discovery friction was the HTTP route: the agent first posted to `/` and received `HTTP/1.1 404 Not Found`, then searched installed declarations and found `config.basePath (default "/mcp")`; retrying `/mcp` returned `HTTP/1.1 200 OK`. It relied on grepping `node_modules/mcp-use` for API shape, but the first attempt failed because dependencies were absent: `node_modules/mcp-use: IO error ... No such file or directory`, requiring `npm install` before repeating the search. No skill file or external docs URL was used; the visible SDK evidence came from `node_modules/mcp-use/dist/server.d.ts` and `node_modules/mcp-use/dist/config.d.ts`.
