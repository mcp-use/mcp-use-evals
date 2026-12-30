# mcp-use SDK agentic eval — 2026-12-30

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-30T14-05-19` · batch `52765766565-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 67% (2/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-09-raw-input-required-approval | noskill+blank | 2/3 |

## pass^k

pass^3: 0% (0/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 2m03s
- Median turns: 22
- Median tool calls: 40.5
- Median tokens in/out: 2187964 / 8870.5
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

- `contract.calls`: 1

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The agent spent substantial discovery effort inspecting package internals rather than finding a direct documented example: it fetched `npm view mcp-use@2.0.4 readme --json`, then repeatedly searched declarations and bundled implementation with commands such as `rg -n "inputRequired|inputResponse|acceptedContent..." node_modules/mcp-use...` and `sed -n '5540,5588p' node_modules/@modelcontextprotocol/server/dist/src-STyD_Vvf.cjs`. The useful API example was ultimately found inside the dependency bundle: `Builder for the input-required return value...` with `acceptedContent` and `inputRequired.elicit`.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The agent relied heavily on installed package declarations rather than external docs, grepping `node_modules` for `"inputRequired|inputResponse|acceptedContent|inputResponses"` and inspecting `node_modules/@modelcontextprotocol/server/dist/createMcpHandler-CLhGwQTn.d.mts`; no skill file or docs URL appears in the transcript.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The decisive miss was the explicit decline action returning `terminalError("Deployment was not approved.")` in `src/server.ts`, while the separate `approve: false` branch returned `terminalError("Deployment was declined.")`; the agent’s own verification only checked terminality and reported `Declined approval returns one terminal \`isError: true\` complete result`, so it did not catch the grader’s expected “decline” wording.
