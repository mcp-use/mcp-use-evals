# mcp-use SDK agentic eval — 2026-12-30

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-30T14-05-19` · batch `52765766565-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 0% (0/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-11-middleware-protected-audit | noskill+blank | 0/3 |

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The main miss was an output-contract detail in `src/server.ts`: the read handler returns `text: \`record ${id}\`` (lowercase), while the deterministic check expected `Record R-1`; the reported failure was `did not match {"type":"contains","value":"Record R-1"}`. The agent’s own verification did not catch this because it only observed `"text":"record alpha"` and then concluded, `The live checks passed`.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The decisive miss was a response-format mismatch in `src/server.ts`: the read handler returns ``text: `record ${id}``` while the grader expected text containing `Record R-1`. The agent’s end-to-end check reproduced `"text":"record alpha"` but accepted it without checking capitalization against a concrete expected response, so verification did not catch the contract failure.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The decisive miss was a case-sensitive tool result: `src/server.ts` returns ``text: `Deleted record ${id}```, while the deterministic check required a substring `deleted R-1`. The agent’s own live verification showed `"text":"Deleted record alpha"`, but it accepted that result and concluded “Verified,” so the mismatch survived.
