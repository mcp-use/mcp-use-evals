# mcp-use SDK agentic eval — 2026-12-07

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-07T14-06-11` · batch `47837539287-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 67% (2/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 2/3 |

## pass^k

pass^3: 0% (0/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m23s
- Median turns: 12
- Median tool calls: 17.5
- Median tokens in/out: 449675.5 / 5050
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

- `contract.calls`: 1

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The main wrong turn was over-validating IDs: `src/server.ts` defines `id: z.string().regex(/^\d+$/, "Ticket id must be a plain integer string")`. This prevents nonnumeric unknown IDs from reaching the handlers’ intended `Ticket ${id} not found.` response, as shown by the grader result: `claim_ticket({"id":"ghost"}) -> "Input validation error: ... Ticket id must be a plain integer string"`.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The agent had SDK discovery friction and relied first on npm metadata/readme (`npm view mcp-use readme --json`), then grepped installed package sources for API shape (`rg -n "listen\\(|serve\\(|streamable|MCPServer" node_modules/mcp-use`) and inspected declarations such as `node_modules/mcp-use/dist/server.d.ts`; no skill file or fetched docs URL appears in the transcript.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The agent spent early effort discovering the SDK surface rather than using a known scaffold: it queried npm with `npm view mcp-use version description repository.url dist-tags --json && npm view mcp-use readme --json`, then inspected installed declarations with `rg -n "listen\\(|serve\\(|streamable|MCPServer" node_modules/mcp-use` and `sed -n '1,145p' node_modules/mcp-use/dist/server.d.ts`. The npm README pointed to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but the transcript shows no direct fetch of that docs URL; instead, the implementation leaned on `node_modules/mcp-use/dist/server.d.ts`, `node_modules/mcp-use/dist/tools.d.ts`, and `node_modules/mcp-use/dist/node-http.d.ts`.
