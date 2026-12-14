# mcp-use SDK agentic eval — 2026-12-14

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-14T14-06-45` · batch `49304465279-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m15s
- Median turns: 16
- Median tool calls: 21
- Median tokens in/out: 599078 / 5658
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The agent had to discover the SDK API from the installed package rather than an external docs page, first searching with `rg -n "Streamable|HTTP|resource\\(|tool\\(|MCPServer|McpServer" node_modules/mcp-use` and then reading `node_modules/mcp-use/README.md`, `dist/resources.d.ts`, and `dist/server.d.ts`. The initial TypeScript setup was mismatched with Node execution: `npx tsc --noEmit` reported `Cannot find name 'process'` and `The current file is a CommonJS module and cannot use 'await' at the top level`, requiring edits to both `package.json` and `tsconfig.json`.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The main friction was API discovery: the agent first queried npm metadata and attempted to parse the package README, but that failed with `SyntaxError: /tmp/mcp-use-readme.json: Unexpected end of JSON input`. It then downloaded and unpacked the package via `npm pack mcp-use@2.13.3 --silent`, inspected `package/README.md`, and grepped bundled declarations with `rg -n "serve|listen|streamable|resource|registerResource|transport|http" ...`. This worked, but required several exploratory calls before implementation; the README itself pointed to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, though the transcript does not show that URL being fetched.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The main time sink was SDK/API discovery. The npm README lookup produced an empty file (`wc -c /tmp/mcp-use-readme.json` → `0`), so the agent inspected installed declarations and package internals instead, including `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, `tools.d.ts`, and `node_modules/@modelcontextprotocol/client/dist`. It explicitly concluded from this investigation that “`The installed SDK supports static resources and URI templates directly`.” No mcp-use skill file or docs URL was used; the available evidence is npm metadata plus grepping `node_modules`.
