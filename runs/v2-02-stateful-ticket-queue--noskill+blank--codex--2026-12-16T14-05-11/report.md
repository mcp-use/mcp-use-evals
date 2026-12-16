# mcp-use SDK agentic eval — 2026-12-16

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-16T14-05-11` · batch `49814760294-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m30s
- Median turns: 14
- Median tool calls: 23
- Median tokens in/out: 465620 / 5632
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The agent had some SDK discovery friction: it first fetched npm metadata and the package README with `npm view mcp-use readme`, then inspected installed declarations using `rg -n "class MCPServer|listen\(|serve\(|Streamable" node_modules/mcp-use`, followed by `sed` on `node_modules/mcp-use/dist/server.d.ts` and `config.d.ts`. No mcp-use skill file or fetched docs page appears; the README merely surfaced the URL `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The agent had some SDK discovery friction and relied on installed-package inspection rather than a skill or fetched docs: it ran `rg -n "streamable|Streamable|http|McpServer|createMCP" node_modules/mcp-use` and inspected `node_modules/mcp-use/dist/server.d.ts`, including the `listen(port?: number...)` signature. The bundled README pointed to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but the transcript does not show that URL being fetched.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The agent spent discovery time querying npm and inspecting installed declarations rather than using a skill file: `npm view mcp-use version description repository.url`, followed by `sed -n '1,260p' node_modules/mcp-use/dist/server.d.ts` and `rg -n "listen\\(" node_modules/mcp-use/dist/...`. The npm README did at least expose the official docs URL, `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but the transcript does not show that URL being fetched.
