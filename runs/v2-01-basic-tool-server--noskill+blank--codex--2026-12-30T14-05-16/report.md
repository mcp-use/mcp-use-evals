# mcp-use SDK agentic eval — 2026-12-30

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-30T14-05-16` · batch `52765766565-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (2/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 2/2 |

## pass^k

pass^2: 100% (1/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

- Median duration: 1m01s
- Median turns: 11.5
- Median tool calls: 17.5
- Median tokens in/out: 515502 / 3586
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 1

- `infra.agent`: 1

## SDK path

- `mcp-use`: 2
- `unknown`: 1

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The main friction was API discovery: the agent first queried npm metadata and the full README with `npm view mcp-use readme --json`, then inspected installed declarations using `rg -n "class MCPServer|serve\\(|listen\\(|start\\(|http" node_modules/mcp-use/dist`. One declaration probe took a wrong turn and exited 2 because it requested nonexistent files: `sed -n '1,240p' node_modules/mcp-use/dist/index-node.d.ts` and `node_modules/mcp-use/dist/node-bridge.d.ts`; the result was `"exitCode":2`. It recovered by narrowing the search to `rg -n -A45 -B10 "listen" node_modules/mcp-use/dist/server.d.ts`, eventually using `server.listen(getPort())` in `src/server.ts`.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The agent had to discover the SDK API from package artifacts rather than an available skill: it first fetched the npm metadata/readme with `npm view mcp-use readme`, then inspected declarations via `rg -n "serve\\(|listen\\(|run\\(|MCPServer" node_modules/mcp-use/...` and `sed` on `node_modules/mcp-use/dist/server.d.ts` and `tools.d.ts`.
