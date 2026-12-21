# mcp-use SDK agentic eval — 2026-12-21

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-21T14-05-23` · batch `50817603309-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 67% (2/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-09-raw-input-required-approval | noskill+blank | 2/3 |

## pass^k

pass^3: 0% (0/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 3m15s
- Median turns: 19.5
- Median tool calls: 33.5
- Median tokens in/out: 1440845 / 9130
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

- `contract.calls`: 1

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The decisive miss was the decline/cancellation error wording: `src/server.ts` returns `text: "Deployment was not approved."` for non-accepted responses, while the other rejection branch uses `text: "Deployment was declined or the approval response was invalid."`; the deterministic retry exercised the former, so the result lacked the expected word “decline.” The agent’s own verification reproduced this exact response—`"text":"Deployment was not approved."`—but it still concluded, `Declined approval returns one terminal isError: true result`, without checking the required semantic wording.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The agent relied heavily on grepping installed declarations and bundled SDK internals rather than a skill file or fetched docs, starting with `rg -n "inputRequired|inputResponse|acceptedContent..." node_modules/mcp-use` and later inspecting `node_modules/@modelcontextprotocol/server/dist/createMcpHandler-CLhGwQTn.d.mts`. Discovery was somewhat awkward: one declaration search failed with `exitCode":1`, and the useful helper signatures were buried in generated files such as `createMcpHandler-CLhGwQTn.d.mts`.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The agent had to discover the API shape by inspecting installed declarations rather than relying on task-local guidance, using `rg -n -i "inputRequired|inputResponse|acceptedContent|streamable|listen"` and reading `node_modules/mcp-use/dist/*.d.ts`; it also queried the npm README via `npm view mcp-use@2.0.4 readme --json`.
