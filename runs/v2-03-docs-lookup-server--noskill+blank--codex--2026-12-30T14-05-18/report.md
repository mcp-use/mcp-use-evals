# mcp-use SDK agentic eval — 2026-12-30

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-30T14-05-18` · batch `52765766565-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m07s
- Median turns: 14
- Median tool calls: 21
- Median tokens in/out: 749746 / 5131
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The agent had substantial API-discovery overhead in the blank workspace: it queried npm with `npm view mcp-use version description repository.url peerDependencies dependencies --json`, then searched package internals using `rg -n "Streamable|resource\\(|tool\\(|MCPServer|McpServer|http" node_modules/mcp-use/README.md node_modules/mcp-use/dist`. It relied on the installed README quickstart and declaration files, including `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, and `tools.d.ts`; no skill file or fetched docs URL appears in the transcript.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The agent had notable API-discovery overhead: it first fetched package metadata and the full npm README with `npm view mcp-use readme --json`, then searched installed declarations using `rg -n "resource\\(" node_modules/mcp-use` and inspected `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, and `tools.d.ts`. No mcp-use skill file or documentation URL was fetched; the only visible docs reference came from npm README output: `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent had some API-discovery friction before implementation: it first fetched the package README via `npm view mcp-use readme`, then followed `https://mcp-use.com/prompt.md`, whose content began `I'm new to Manufact` and was unrelated to the server API. It ultimately relied on installed declarations, searching `node_modules/mcp-use` for `resource`, `Streamable`, and `listen(`, then inspecting `node_modules/mcp-use/dist/resources.d.ts` and `server.d.ts`; the useful declaration included the concrete callback example `contents: [{ uri: uri.href, mimeType: "text/plain", text: "hello" }]`. No mcp-use skill file was used in the visible transcript.
