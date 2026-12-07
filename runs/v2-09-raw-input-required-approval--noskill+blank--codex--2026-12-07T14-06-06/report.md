# mcp-use SDK agentic eval — 2026-12-07

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-07T14-06-06` · batch `47837539287-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The decisive miss was wording, not flow control: the generic non-accept branch returns `deploymentError("Deployment was not approved.")` at `src/server.ts`, while only accepted content with `approve: false` returns `deploymentError("Deployment was declined.")`. The agent’s own decline verification showed `"text":"Deployment was not approved."`, but it concluded, `Both HTTP retries behave correctly`, overlooking the contract/grader’s expected decline wording.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The decisive miss was inconsistent decline wording. The explicit `approve: false` branch returned `Deployment approval was declined.` (`src/server.ts`, `if (!approval?.approve)`), but an elicitation action of decline took the earlier branch and returned `Deployment approval was not granted.` (`src/server.ts`, `previousResponse.action !== "accept"`). The deterministic check expected the latter outcome to contain “decline,” so this distinction caused the failure.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The decisive miss was a wording mismatch in the decline branch: `src/server.ts` returns `text: "Deployment was not approved."` for `response.action === "decline" || response.action === "cancel"`, while the deterministic check reports that `"Deployment was not approved." did not match {"type":"contains","value":"decline"}`. The agent’s own manual verification accepted only terminality and therefore missed this semantic expectation: it observed `"isError":true` with `"Deployment was not approved."` and concluded, `Declined approval returns a single terminal isError: true result`.
