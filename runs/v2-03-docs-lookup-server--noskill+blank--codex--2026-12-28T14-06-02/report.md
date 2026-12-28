# mcp-use SDK agentic eval — 2026-12-28

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-28T14-06-02` · batch `52310995252-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m57s
- Median turns: 19
- Median tool calls: 28
- Median tokens in/out: 912386 / 6848
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The main discovery cost was learning the SDK locally: the agent first queried npm with `npm view mcp-use version description repository.url --json`, then inspected `node_modules/mcp-use/README.md`, and repeatedly grepped declarations such as `node_modules/mcp-use/dist/server.d.ts` and `node_modules/mcp-use/dist/resources.d.ts` for `streamable`, `resource(`, and `listen(`. This suggests the API shape—especially resource templates and HTTP startup—was not obvious without package internals.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The agent relied heavily on package-local discovery rather than a skill file: it read `node_modules/mcp-use/README.md`, searched declarations with `rg -n "listen\(|Streamable|resource\(|resourceTemplate|start\(|http"`, and inspected `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, `tools.d.ts`, and `config.d.ts`. This worked, but the repeated declaration-file inspection indicates API-shape discovery friction.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent spent substantial discovery effort inspecting the published package rather than using a skill or fetched docs: it ran `npm view mcp-use readme --json`, `npm pack mcp-use@2.14.0 --dry-run`, then read `node_modules/mcp-use/README.md` and declaration files including `dist/server.d.ts`, `dist/resources.d.ts`, and `dist/tools.d.ts`. It also grepped SDK internals for API shape with `rg -n "listen\\(|resourceTemplate\\(|basePath|port:"`, and later inspected the MCP client package to construct verification calls via `rg -n "StreamableHTTP|Client\\("`.
