# mcp-use SDK agentic eval — 2026-12-09

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-09T14-06-15` · batch `48319503372-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m26s
- Median turns: 15
- Median tool calls: 19
- Median tokens in/out: 799228 / 6583
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The agent had some API-discovery friction before implementation: it queried npm with `npm view mcp-use version description repository.url && npm view mcp-use readme --json`, then inspected installed declarations and the README via `sed -n '1,260p' node_modules/mcp-use/dist/server.d.ts` and `sed -n '1,200p' node_modules/mcp-use/README.md`. It further searched specifically for startup shape using `rg -n "listen\\(" node_modules/mcp-use/dist/server.d.ts node_modules/mcp-use/dist/*.d.ts`, suggesting the package’s local type declarations were the main practical guide.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The agent needed API-shape discovery before implementation: it first queried npm with `npm view mcp-use version description repository.url dist-tags --json` and fetched the package readme, then searched installed declarations using `rg -n "listen\\(|serve\\(|streamable|MCPServer" node_modules/mcp-use`. It ultimately relied on `node_modules/mcp-use/dist/server.d.ts`, including the discovered signature `listen(port?: number | undefined, options?: ListenOptions)`; no fetched docs URL or skill-file use appears in the transcript.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The agent spent substantial discovery time inspecting package metadata and declarations rather than relying on a skill file: it fetched `npm view mcp-use readme --json`, then searched `node_modules/mcp-use/dist/server.d.ts` for `listen(` and inspected `@mcp-use/client` declarations for `MCPClient`, `callTool`, and connection methods. This did reveal useful API documentation, including `listen(port?: number...)` and the endpoint URL return type.
