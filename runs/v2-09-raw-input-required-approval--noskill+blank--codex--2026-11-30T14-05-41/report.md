# mcp-use SDK agentic eval — 2026-11-30

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-11-30T14-05-41` · batch `46434849569-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The decisive miss was wording on the explicit decline path: `src/server.ts` returns `deploymentError("Deployment was not approved.")`, while the separate accepted-but-false path returns `deploymentError("Deployment was declined.")`. The live verification confirmed only the former—`"text":"Deployment was not approved."`—so the agent did not notice that the grader expected the decline result to contain `decline`.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The decisive miss was the decline error wording: `src/server.ts` returns `"Deployment was not approved."`, while the grader required the final result to contain `"decline"` (`final result "Deployment was not approved." did not match {"type":"contains","value":"decline"}`). The agent’s own verification only checked terminality—`"elicitationRequests":1` and `"isError":true`—so it did not validate the expected decline-specific message despite concluding that “the decline check already confirmed exactly one elicitation and a terminal tool error.”
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The decisive miss was the decline wording: `src/server.ts:64-65` returns `terminalError("Deployment was not approved.")`, while the grader expected the final result to contain `decline`. The agent’s own verification only checked terminal shape, concluding `a decline returns one completed isError result`, so it did not catch this semantic mismatch; notably, the separate `approve: false` branch did use `terminalError("Deployment was declined.")` at `src/server.ts:78-79`.
