# mcp-use SDK agentic eval — 2026-12-04

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-04T14-05-17` · batch `47349912618-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m39s
- Median turns: 13
- Median tool calls: 20
- Median tokens in/out: 738422 / 5904
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The main time sink was discovering and exercising the SDK rather than implementing the queue. The agent first queried npm metadata and the full README with `npm view mcp-use version description repository.url dist-tags --json && npm view mcp-use readme --json`, then inspected installed declarations using `rg -n "class MCPServer|listen\\(|streamable|HTTP" node_modules/mcp-use -g '*.d.ts'` and `sed -n '1,130p' node_modules/mcp-use/dist/server.d.ts`. This suggests the basic server/listen and tool API shape was not immediately available from a concise starting point.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The agent had to discover the SDK shape without a skill file, first querying npm via `npm view mcp-use ...` and then grepping installed declarations with `rg -n "listen\\(|serve\\(|streamable|MCPServer" node_modules/mcp-use/dist node_modules/mcp-use`. This worked, but indicates API-discovery friction rather than a clear, directly used example.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The agent had some SDK discovery friction: it first queried npm with `npm view mcp-use readme`, then inspected installed declarations using `rg -n "class MCPServer|listen\\(" node_modules/mcp-use/dist/*.d.ts` and `sed -n '1,130p' node_modules/mcp-use/dist/server.d.ts`. No mcp-use skill file was used; the visible external resource was the README’s documentation link, `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, while the actual API shape was derived from `node_modules`.
