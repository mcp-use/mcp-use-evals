# mcp-use SDK agentic eval — 2026-12-25

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-25T14-04-39` · batch `51796640328-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m04s
- Median turns: 13
- Median tool calls: 16
- Median tokens in/out: 334078 / 3565
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The agent spent several discovery calls inspecting the published package rather than using a skill or fetched documentation: it ran `npm view mcp-use version description repository.url --json`, then `npm pack mcp-use --silent`, extracted `package/README.md`, and searched declarations including `package/dist/server.d.ts` and `package/dist/tools.d.ts`. The declaration files ultimately supplied the needed API shape, including `await server.listen(3000);` and `listen(port?: number | undefined, options?: ListenOptions)`.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): The main time sink was API discovery through the installed package rather than a skill or fetched docs: the agent searched `node_modules/mcp-use` with `rg -n "streamable|Streamable|McpServer|create.*Server|tool\("` and inspected `node_modules/mcp-use/README.md`, `dist/server.d.ts`, and `dist/tools.d.ts`. The initial npm metadata/readme lookup yielded only package metadata—`"version": "2.14.0"` and `"repository.url": "git+https://github.com/mcp-use/mcp-use.git"`—so the local declarations became the practical reference. Discovery was somewhat scattered: it investigated security configuration via `rg -n "securitySchemes|noauth"` even though the tool required no authentication setup, and one source lookup hit `rg: node_modules/mcp-use/dist/server.js: No such file or directory`.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The main friction was API discovery: the agent first queried npm metadata and README with `npm view mcp-use readme --json`, then inspected the installed package via `node_modules/mcp-use/README.md` and grepped declarations for `"listen\\(|Streamable|streamable|serve\\(|node-http|MCPServer"`. It ultimately leaned on internal type files including `node_modules/mcp-use/dist/config.d.ts`, `tools.d.ts`, and `server.d.ts`, suggesting the package’s immediately available usage guidance was insufficient or less direct than its declarations.
