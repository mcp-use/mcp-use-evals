# mcp-use SDK agentic eval — 2026-12-14

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-14T14-06-46` · batch `49304465279-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m37s
- Median turns: 13
- Median tool calls: 22
- Median tokens in/out: 750518 / 6987
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The main friction was API discovery: the agent searched installed package internals with `rg -n "Streamable|streamable|resource\\(|\\.tool\\(" node_modules/mcp-use/README.md node_modules/mcp-use/dist` and inspected `node_modules/mcp-use/dist/resources.d.ts`, `tools.d.ts`, and `server.d.ts` rather than using a skill file or fetching the linked docs. The README exposed `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but the transcript shows no fetch of that URL.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The agent spent substantial discovery time inspecting the installed package rather than using external docs: it read `node_modules/mcp-use/README.md`, `dist/server.d.ts`, `dist/resources.d.ts`, and grepped for `"resourceTemplate|securitySchemes|server.listen"`. It also found and used the SDK’s bundled skill reference at `node_modules/mcp-use/node_modules/@mcp-use/cli/dist/agent-skills/mcp-builder/references/server.md`, including guidance that `"Call server.listen() only in an explicitly standalone program."`
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The agent spent notable time discovering API shape from installed package internals rather than a skill or fetched docs: it inspected `node_modules/mcp-use/README.md`, `dist/server.d.ts`, `dist/resources.d.ts`, and grepped for `"listen\\("` and `"resourceTemplate\\("`. It similarly explored the transitive MCP client package to build its verifier, searching for `"StreamableHTTPClientTransport|class Client"` and `"listTools\\(|callTool\\(|readResource\\("`.
