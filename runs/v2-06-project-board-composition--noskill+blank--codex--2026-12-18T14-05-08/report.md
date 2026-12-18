# mcp-use SDK agentic eval — 2026-12-18

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-18T14-05-08` · batch `50311046624-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 2m32s
- Median turns: 13
- Median tool calls: 21
- Median tokens in/out: 755596 / 7817
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The main time sink was SDK/API discovery rather than implementation. The agent first queried npm metadata, which returned an empty README (`"readme": ""`), then inspected the installed package directly with `sed -n '1,260p' node_modules/mcp-use/README.md`, `dist/server.d.ts`, and `dist/resources.d.ts`. It relied on the packaged README’s documentation link—`https://docs.mcp-use.com/v2/typescript/getting-started/welcome`—but did not visibly fetch that URL.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The agent had discovery friction around the SDK API and verification client shape. It first queried npm metadata with `npm view mcp-use version description repository.url dist-tags --json`, then relied heavily on installed-package inspection: `rg -n "streamable|resource\\(|tool\\(|MCPServer|create" node_modules/mcp-use/README.md node_modules/mcp-use/dist` and direct reads of `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, and `tools.d.ts`. It also searched the MCP client package for transport APIs—`rg -n "StreamableHTTP|StreamableHttp|ClientTransport"`—which returned no results, then inspected `@modelcontextprotocol/client` files and README instead. No mcp-use skill file or fetched external docs appear; the usable guidance came from the package README and declaration files, including the discovered `listen(port?: number | undefined...)` signature.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The main friction was SDK API discovery: the agent inspected the installed package’s README and declaration files with `sed -n '1,240p' node_modules/mcp-use/README.md`, then separately opened `server.d.ts`, `resources.d.ts`, `node-http.d.ts`, `config.d.ts`, and `tools.d.ts`, and grepped for `listen(` and `resourceTemplate(`. This worked, but required several exploratory calls before implementation; no external docs URL or skill file appears in the transcript.
