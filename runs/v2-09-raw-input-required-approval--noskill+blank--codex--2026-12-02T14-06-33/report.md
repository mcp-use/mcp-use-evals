# mcp-use SDK agentic eval — 2026-12-02

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-02T14-06-33` · batch `46898514898-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The contract miss was a small but decisive wording mismatch: both decline paths in `src/server.ts` return `text: "Deployment was not approved."`, while the grader expected the result to contain `decline`. The agent’s own verification confirmed only terminality—`"Declined approval returns one isError: true, terminal complete result"`—and did not check the required decline wording.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The decisive miss was inconsistent decline wording. In `src/server.ts`, an explicit decline/cancel returns `errorResult("Deployment was not approved.")`, while only accepted `{ approve: false }` returns `errorResult("Deployment was declined.")`. The deterministic retry expected text containing `decline`, so the explicit decline path failed despite being terminal. The agent’s verification only reported `approval and decline flows verified`, and its final summary claimed `Declined approval returns one terminal isError result`, but it did not validate the required/expected decline wording.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The substantive miss was the decline error wording: `src/server.ts` returns `approvalError("Deployment was not approved.")`, while the deterministic check required the final result to contain `decline`. The agent verified only terminality—`"Declined approval returns one terminal isError: true result with no further input request"`—and did not check the response text against that expectation.
