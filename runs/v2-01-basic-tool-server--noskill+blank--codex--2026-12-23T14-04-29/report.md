# mcp-use SDK agentic eval — 2026-12-23

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-23T14-04-29` · batch `51350890307-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m08s
- Median turns: 12
- Median tool calls: 17
- Median tokens in/out: 467553 / 3445
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The agent had to discover the API from the installed package rather than an external guide: it searched `node_modules/mcp-use` with `rg -n "streamable|Streamable|create.*server|MCPServer|McpServer|tool\\("` and then inspected `node_modules/mcp-use/README.md`, `dist/server.d.ts`, and `dist/tools.d.ts`. The typings were useful enough to establish transport and port behavior, explicitly documenting `listen(port?: number...)` and that port precedence is “`the argument, PORT, config.port, then 3000`.”
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): API discovery required inspecting the installed package rather than npm metadata: `npm view mcp-use version description readme --json` returned `"readme": ""`, after which the agent searched `node_modules/mcp-use` for `"Streamable|streamable|createMCPServer|MCPServer|tool\\("` and read `node_modules/mcp-use/README.md` plus `dist/server.d.ts`. The type declarations were especially useful for transport behavior, documenting `listen(port?: number...)` and that port precedence is “`the argument, PORT, config.port, then 3000`.”
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The agent relied on npm metadata first (`npm view mcp-use version description repository.url dist-tags`) and then inspected the installed package directly with `rg ... node_modules/mcp-use` plus `node_modules/mcp-use/README.md`, `dist/server.d.ts`, and `dist/tools.d.ts` to discover `MCPServer.tool()` and `listen()` usage. The local README’s quickstart provided the core pattern: `import { MCPServer } from "mcp-use";` and `inputSchema: weatherInput`.
