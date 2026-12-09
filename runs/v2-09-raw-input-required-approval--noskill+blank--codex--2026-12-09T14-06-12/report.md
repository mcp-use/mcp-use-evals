# mcp-use SDK agentic eval — 2026-12-09

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-09T14-06-12` · batch `48319503372-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The main miss was a mismatch between explicit decline handling and the generic non-accept branch: `src/server.ts` returns `terminalError("Deployment approval was not accepted.")` whenever `response.action !== "accept"`, while only accepted `{ approve: false }` reaches `terminalError("Deployment was declined.")`. The agent’s own decline test exposed this exact output — `"text":"Deployment approval was not accepted."` — but it still concluded, `Declined approval returned one terminal isError: true result`, without checking that the decline result was clearly identified as a decline.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The decisive miss was decline wording: the grader reports `final result "Deployment approval was not granted." did not match {"type":"contains","value":"decline"}`. The agent had already written a more specific message for `approve: false`—`src/server.ts: "Deployment approval was declined."`—but explicit `action: "decline"` took the earlier branch returning `src/server.ts: "Deployment approval was not granted."`. Its own verification showed that exact response—`"text":"Deployment approval was not granted."`—yet it concluded, `Declined approval yields one terminal error result`, without checking that the text identified a decline.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The main miss was the explicit-decline message: `src/server.ts` returns `errorResult("Deployment approval was not granted.")` when `response.action !== "accept"`, while the accepted `approve: false` branch returns `"Deployment approval was declined."`. The agent actually exercised explicit decline and saw `"text":"Deployment approval was not granted."`, but still concluded that “`approve: false` and an explicit `decline` both returned one terminal error result,” overlooking the grader-sensitive wording difference.
