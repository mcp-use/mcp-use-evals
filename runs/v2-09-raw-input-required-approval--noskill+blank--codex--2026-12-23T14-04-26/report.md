# mcp-use SDK agentic eval — 2026-12-23

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-23T14-04-26` · batch `51350890307-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 0% (0/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-09-raw-input-required-approval | noskill+blank | 0/3 |

## pass^k

pass^3: 0% (0/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

No passing trials.

## Failure breakdown

- `contract.calls`: 3

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The decisive miss was the decline error wording: `src/deployment-flow.ts` returns `approvalError("Deployment approval was not granted.")` for `response.action === "decline"`, while its separate `approve: false` branch says `"Deployment approval was declined or invalid."`; this inconsistency let the explicit decline path omit the expected “decline” signal.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The decisive miss was the decline error wording: `src/server.ts` returns `text: "Deployment was not approved."`, while the deterministic check required the final result to contain `decline`. The agent’s verification was too weak to catch this because `scripts/verify-flow.ts` checked only `assert.equal(declined.isError, true);` and `assert.equal("inputRequests" in declined, false);`, not the returned message.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The main miss was the decline message: the grader required text containing `decline`, but `src/server.ts` returns `terminalError("Deployment was not approved.")`; the reported failure was `final result "Deployment was not approved." did not match {"type":"contains","value":"decline"}`. The agent’s own verification only checked terminal shape, not wording: the response was `"text":"Deployment was not approved."` with `"isError":true`, followed by the conclusion `Declined approval returns one terminal isError: true complete result`.
