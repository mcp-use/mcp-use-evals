# mcp-use SDK agentic eval — 2026-12-28

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-28T14-06-03` · batch `52310995252-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 0% (0/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-09-raw-input-required-approval | noskill+blank | 0/2 |

## pass^k

pass^2: 0% (0/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

No passing trials.

## Failure breakdown

- `contract.calls`: 2

Invalid trials: 1

- `infra.agent`: 1

## SDK path

- `mcp-use`: 2
- `unknown`: 1

## Memos

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The main correctness miss was decline wording: `src/server.ts` returns `terminalError("Deployment was not approved.")` for an explicit `"decline"` action, while the grader required the final result to contain `decline`; the separate `approve: false` branch used `"Deployment was declined."`. The agent’s own verification only asserted shape—`assert.equal("isError" in declined && declined.isError, true)` and `assert.equal("resultType" in declined, false)` in `src/verify.ts`—so it never checked the decline message and reported `Verified approved-with-note and declined terminal flows.` despite the contract-call failure.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The decisive miss was the decline/cancellation branch’s wording. In `src/server.ts`, any response where `response.action !== "accept"` returns `"Deployment approval was not accepted."`, while only an accepted response with `approve: false` returns `"Deployment was declined."`. The agent’s live decline test actually exposed this distinction—its response was `"Deployment approval was not accepted."`—but it still concluded that “`a decline returned a terminal isError result`,” overlooking the expected decline text.
