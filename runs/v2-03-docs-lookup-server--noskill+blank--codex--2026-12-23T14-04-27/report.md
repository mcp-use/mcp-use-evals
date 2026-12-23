# mcp-use SDK agentic eval — 2026-12-23

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-23T14-04-27` · batch `51350890307-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m47s
- Median turns: 15
- Median tool calls: 19
- Median tokens in/out: 566607 / 6360
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The agent had to discover the SDK API from installed-package artifacts rather than an immediately usable example: it ran `rg -n "streamable|resource\\(|tool\\(|McpServer|createMcp" node_modules/mcp-use` and then opened `node_modules/mcp-use/README.md`, `dist/server.d.ts`, `dist/resources.d.ts`, and `dist/config.d.ts`. It also consulted package metadata via `npm view mcp-use version description repository.url --json && npm view mcp-use readme --json`; the README pointed to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but the transcript shows no fetch of that URL.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The agent relied heavily on package internals rather than external docs, first grepping declarations with `rg -n "streamable|Streamable|create.*server|MCPServer|resource" node_modules/mcp-use` and then reading `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, `tools.d.ts`, `config.d.ts`, and `README.md`. This discovery work exposed the useful port behavior directly: `Port precedence is the argument, PORT, config.port, then 3000`.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent had discovery friction around API shape and leaned heavily on installed package internals: it ran `find node_modules/mcp-use`, inspected `node_modules/mcp-use/README.md`, and searched declarations with `rg -n "Streamable|streamable|resource\\(|tool\\(|MCPServer|create"`. The initial npm metadata offered little help because `npm view mcp-use version description readme --json` returned `"readme": ""`; no mcp-use skill file or fetched docs URL appears in the transcript.
