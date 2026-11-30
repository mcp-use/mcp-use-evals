# mcp-use SDK agentic eval — 2026-11-30

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-11-30T14-05-38` · batch `46434849569-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m07s
- Median turns: 13
- Median tool calls: 17
- Median tokens in/out: 449454 / 3369
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The main friction was API discovery: the agent first pulled the npm README with `npm view mcp-use readme`, then inspected installed declarations using `rg -n "listen\\(|Streamable|streamable|serve\\(" node_modules/mcp-use` and `sed -n '1,140p' node_modules/mcp-use/dist/server.d.ts`. This suggests the package README alone did not provide enough immediately usable detail for `MCPServer.listen()` and tool registration, although the declarations ultimately led to the correct implementation.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): The agent had API-discovery friction and first queried npm metadata/readme with `npm view mcp-use version description dist-tags --json && npm view mcp-use readme --json`, then inspected installed declarations using `rg -n "listen\\(|serve\\(|Streamable|http" node_modules/mcp-use` and `sed -n '1,470p' node_modules/mcp-use/dist/server.d.ts`. This worked, but indicates the package readme alone was not enough to confidently determine the current server/listen API.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The agent first relied on npm metadata/README discovery—`npm view mcp-use version description repository.url --json && npm view mcp-use readme --json`—then inspected installed declarations for API shape with `rg -n "class MCPServer|listen\(|start\(|streamable" node_modules/mcp-use/dist`, finding `listen(port?: number ...): Promise`. No skill file or fetched docs URL appears in the transcript, although the README exposed `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`.
