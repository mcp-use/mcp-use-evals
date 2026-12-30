# mcp-use SDK agentic eval — 2026-12-30

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-30T14-05-14` · batch `52765766565-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m19s
- Median turns: 17
- Median tool calls: 21
- Median tokens in/out: 747311 / 6514
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The agent had SDK discovery friction and relied on installed-package internals rather than a skill file or fetched docs: it read `node_modules/mcp-use/README.md`, then inspected `node_modules/mcp-use/dist/index.d.ts`, `node-http.d.ts`, `server.d.ts`, `tools.d.ts`, and `config.d.ts`, including an `rg -n "listen\\(|serve\\(|streamable|http"` search before concluding that “`The SDK’s HTTP listener provides a streamable MCP endpoint at /mcp by default.`”
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The agent had SDK discovery friction: it first queried npm with `npm view mcp-use readme`, then inspected installed declarations using `rg -n "serve|listen|Streamable|HTTP|MCPServer" node_modules/mcp-use/dist` and `sed` on `node_modules/mcp-use/dist/server.d.ts` to determine the `MCPServer.listen()` API. No skill file or fetched docs URL was used; the concrete API shape came from `node_modules`.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The main friction was API discovery: the agent first queried npm metadata and the package README (`npm view mcp-use readme --json`), but its transport search produced one large escaped line rather than focused guidance (`rg -n -i 'listen|streamable|serve|http|transport'`). It then relied on installed-package internals, grepping declarations for `"class MCPServer|listen\\(|serve\\(|streamable"` and reading `node_modules/mcp-use/dist/server.d.ts` plus `config.d.ts` to establish the listener and streamable HTTP API.
