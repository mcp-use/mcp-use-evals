# mcp-use SDK agentic eval — 2026-12-07

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-07T14-06-09` · batch `47837539287-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m04s
- Median turns: 14
- Median tool calls: 20
- Median tokens in/out: 554806 / 4094
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The agent relied on the installed package rather than a skill or fetched docs, inspecting `node_modules/mcp-use/README.md` and grepping declarations with `rg -n "streamable|http|MCPServer|tool\\(" node_modules/mcp-use`, then checking `node_modules/mcp-use/dist/server.d.ts` for `listen(port?: number | undefined...)` and `tools.d.ts` for the registration API.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): The main friction was API discovery: the agent first queried the npm README, but searching it produced `No server.start mention`, then fetched `https://mcp-use.com/prompt.md`, which returned unrelated Manufact onboarding text beginning `I'm new to Manufact.` It ultimately found the needed API by grepping installed package declarations—`rg -n "listen\\(|serve\\(|start\\(|streamable|Streamable" node_modules/mcp-use`—and confirmed `node_modules/mcp-use/dist/server.d.ts:411: listen(port?: number...)`. No mcp-use skill file was used; the visible resources were npm metadata/README, the website prompt URL, and `node_modules` type declarations.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The agent had discovery friction around the SDK API: it first fetched npm metadata and the package README with `npm view mcp-use readme --json`, then searched installed files using `rg -n "listen\\(|serve\\(|Streamable|http" node_modules/mcp-use/dist node_modules/mcp-use/README.md`, and finally inspected `node_modules/mcp-use/dist/server.d.ts`, where the useful example showed `await server.listen(3000);`. No skill file or external docs fetch appears in the transcript; the resources visibly used were npm metadata/README and installed declaration files.
