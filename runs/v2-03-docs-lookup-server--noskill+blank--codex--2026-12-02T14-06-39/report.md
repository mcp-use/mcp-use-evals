# mcp-use SDK agentic eval — 2026-12-02

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-02T14-06-39` · batch `46898514898-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m26s
- Median turns: 14
- Median tool calls: 22
- Median tokens in/out: 652910 / 5768
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The main time sink was SDK API discovery. The agent first queried npm metadata (`npm view mcp-use version description --json`), then tried to load the npm README, which failed with `SyntaxError: /tmp/mcp-use-readme.json: Unexpected end of JSON input`. It recovered by packing the package (`npm pack mcp-use@2.12.10 --json`) and inspecting the bundled `README.md` plus declaration files such as `dist/server.d.ts`, `dist/resources.d.ts`, and `dist/tools.d.ts`. This local package inspection revealed the needed listener shape: `listen(port?: number | undefined, options?: ListenOptions): Promise<{ ... url: string; }>`. No skill file or fetched documentation URL appears in the transcript; the README merely exposed `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The agent first tried npm metadata for documentation, but `npm view mcp-use readme --json` produced an unusable file and the follow-up failed with `Unexpected end of JSON input`; plain `npm view mcp-use readme` then returned `output":""`. It recovered by inspecting the installed package directly, grepping `node_modules/mcp-use/README.md` and `node_modules/mcp-use/dist` for `"streamable|resource|MCPServer|createMCP|server"`, then reading the README example beginning `import { MCPServer } from "mcp-use";` plus SDK declaration files.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent relied heavily on installed package internals rather than a skill file or fetched docs, first reading `node_modules/mcp-use/README.md`, then grepping declarations with `rg -n "resource\\(|Streamable|streamable|listen\\(|serve\\(" node_modules/mcp-use/README.md node_modules/mcp-use/dist/*.d.ts`, and later inspecting `resources.d.ts`, `server.d.ts`, `config.d.ts`, and `tools.d.ts`. It also had to inspect the bundled MCP client API for verification via searches for `"StreamableHTTPClientTransport"`, `"listResources()"`, `"readResource()"`, and `"callTool()"`, indicating some API-shape discovery friction.
