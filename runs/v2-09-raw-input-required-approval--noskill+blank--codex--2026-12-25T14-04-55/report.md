# mcp-use SDK agentic eval — 2026-12-25

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-25T14-04-55` · batch `51796640328-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The decisive miss was the decline error wording: `src/server.ts` returns `deploymentError("Deployment approval was not accepted.")`, while the deterministic check expected the terminal result to contain `decline`. The agent manually verified only terminality—`"Declined approval returns one terminal isError: true result with no inputRequests."`—but did not validate the exact message substring, despite the observed response being `"Deployment approval was not accepted."`.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The agent spent substantial discovery effort unpacking package tarballs and grepping declarations/runtime internals rather than using SDK documentation: `npm pack mcp-use@2.0.4`, `tar -xOf ... package/dist/index.d.ts`, and searches for `'inputRequired|inputResponse|acceptedContent'`. This did uncover the relevant helper behavior, including `if (view.kind !== "elicit" || view.action !== "accept" ...)`, but no mcp-use skill file or docs URL appears in the transcript.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The decisive miss was inconsistent terminal wording: `src/server.ts` returns `Deployment was not approved.` for `response.action !== "accept"`, while only accepted `approve: false` returns `Deployment was declined.` The grader specifically reported that `"Deployment was not approved." did not match {"type":"contains","value":"decline"}`, so cancellation/decline handling should have used decline-identifying text consistently.
