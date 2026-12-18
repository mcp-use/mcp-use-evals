# mcp-use SDK agentic eval — 2026-12-18

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-18T14-05-07` · batch `50311046624-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The decisive miss was the decline wording: `src/server.ts` returns `text: "Deployment was not approved."`, while the deterministic check reports `did not match {"type":"contains","value":"decline"}`. The agent’s own live decline verification exposed that exact payload — `"text":"Deployment was not approved."` — but it concluded only that it was a terminal error and did not check the expected wording.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The decisive miss was in the decline response wording: `src/server.ts:59` returns `"Deployment approval was not accepted."`, while the grader required the final result to contain `decline`. The agent’s own live test exposed that exact text—`"text":"Deployment approval was not accepted."`—but it concluded only that the response was a terminal error: `The live server returned ... a terminal \`isError\` result for a decline.` By contrast, the accepted `approve: false` branch used the clearer `src/server.ts:77` text `"Deployment was declined."`; using consistent decline wording would likely have avoided the contract-call failure.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The decisive miss was decline wording: `src/server.ts` returns `errorResult("Deployment was not approved.")` for `response.action === "decline"`, while the grader required the final result to contain `decline`. The agent had already used clearer wording for the boolean-false branch—`return errorResult("Deployment was declined.");`—but did not use it for the explicit decline action.
