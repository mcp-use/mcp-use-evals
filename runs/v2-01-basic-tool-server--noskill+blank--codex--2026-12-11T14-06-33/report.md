# mcp-use SDK agentic eval — 2026-12-11

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-11T14-06-33` · batch `48798500047-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 0m58s
- Median turns: 15
- Median tool calls: 20
- Median tokens in/out: 479082 / 4301
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The agent relied on package-local documentation and type declarations rather than a skill file or external docs, inspecting `node_modules/mcp-use/README.md`, grepping for `"streamable|listen\\(|nodeHttp|create.*Server|MCPServer"`, and reading `dist/config.d.ts`, `dist/server.d.ts`, and `dist/tools.d.ts`. This indicates some API-discovery friction before settling on `MCPServer.listen`.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): The agent had early documentation-discovery friction: fetching the npm README as JSON failed with `SyntaxError: /tmp/mcp-use-readme.json: Unexpected end of JSON input`, so it switched to inspecting the package via `npm pack mcp-use --dry-run`, then installed it and read `node_modules/mcp-use/README.md`. It also grepped installed declarations for API shape—`rg -n "listen\\(" node_modules/mcp-use/dist/server.d.ts`—and found `listen(port?: number | undefined, options?: ListenOptions)` plus the returned endpoint `url`.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The agent had SDK-discovery friction and relied on npm/package internals rather than a skill file or fetched docs URL: it queried `npm view mcp-use readme --json`, inspected `node_modules/mcp-use/README.md`, and grepped declarations with `rg -n "listen|streamable|node-http|createServer|serve"`. One declaration search also targeted a nonexistent path and emitted `rg: node_modules/mcp-use/dist/internal/*.d.ts: No such file or directory (os error 2)`, while a later search for `listen\(` returned only `Version 7.0.2`, so several probes produced little useful API-shape information before the agent concluded that `MCPServer.listen()` was available.
