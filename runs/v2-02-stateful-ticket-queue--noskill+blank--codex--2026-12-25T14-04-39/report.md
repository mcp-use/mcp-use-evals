# mcp-use SDK agentic eval — 2026-12-25

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-25T14-04-39` · batch `51796640328-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m29s
- Median turns: 13
- Median tool calls: 18
- Median tokens in/out: 426385 / 5643
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The main time sink was SDK API discovery in the blank directory: the agent first queried npm metadata with `npm view mcp-use version description dist-tags --json && npm view mcp-use readme --json`, then ran `npm pack mcp-use --dry-run --json`, and finally inspected installed package internals via `node_modules/mcp-use/README.md`, `node_modules/mcp-use/dist/server.d.ts`, `node_modules/mcp-use/dist/tools.d.ts`, and `node_modules/mcp-use/dist/config.d.ts`. This suggests the npm metadata/readme query did not provide enough immediately usable API shape, requiring direct examination of declarations. The README itself pointed to external documentation—`https://docs.mcp-use.com/v2/typescript/getting-started/welcome`—but the transcript does not show that URL being fetched.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The main wrong turn was a TypeScript configuration miss: despite installing `@types/node`, the first `npx tsc --noEmit` failed with `Cannot find name 'process'` and explicitly advised adding `'node' to the types field in your tsconfig`; the agent then modified both `src/server.ts` and `tsconfig.json` before typechecking successfully.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The agent had API-discovery friction and relied heavily on the installed package rather than a skill or external docs: it ran `npm view mcp-use version description repository.url`, then inspected `node_modules/mcp-use/README.md`, `node_modules/mcp-use/dist/server.d.ts`, and grepped for `"Streamable|streamable|http"`. This worked, but consumed several exploratory calls before implementation.
