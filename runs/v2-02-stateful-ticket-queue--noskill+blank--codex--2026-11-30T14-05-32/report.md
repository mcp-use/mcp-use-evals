# mcp-use SDK agentic eval — 2026-11-30

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-11-30T14-05-32` · batch `46434849569-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m25s
- Median turns: 16
- Median tool calls: 20
- Median tokens in/out: 602601 / 6010
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The agent had some API-discovery friction and inspected package-local materials rather than using a skill or fetched documentation: it ran `sed -n '1,240p' node_modules/mcp-use/README.md` and then grepped declarations with `rg -n "listen\(|streamable|HTTP|serve" ...` before inspecting `node_modules/mcp-use/dist/server.d.ts`. This worked without an implementation retry, but indicates the basic server/listen API shape was not immediately known.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The agent relied on npm metadata/readme discovery first (`npm view mcp-use version description repository.url dist.tarball --json && npm view mcp-use readme --json`), then inspected installed declarations to determine the API shape (`rg -n "class MCPServer|listen\\(|streamable|serve" node_modules/mcp-use/dist`) and specifically confirmed `listen(port?: number...)` in `node_modules/mcp-use/dist/server.d.ts`.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The agent had API-discovery friction on the blank scaffold: it first queried npm with `npm view mcp-use version description repository.url dist-tags --json` and fetched the package README, which pointed to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`. It then inspected installed declarations via `rg -n "listen\\(|serve\\(|Streamable|streamable|MCPServer" node_modules/mcp-use/dist` and `sed -n '1,115p' node_modules/mcp-use/dist/server.d.ts`, indicating the README alone was insufficient to settle the current `MCPServer`/`listen` API shape.
