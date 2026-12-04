# mcp-use SDK agentic eval — 2026-12-04

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-04T14-05-17` · batch `47349912618-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The decisive miss was a response-text casing mismatch: `src/server.ts` returns ``text: `record ${id}```, while the grader expected content containing `Record R-1`. The agent’s own verification reinforced the mistake because it only checked that the call succeeded—`"text":"record record-1"`—rather than validating the required grader-facing wording.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The decisive miss was response-text compatibility: `src/server.ts` returns ``text: `Read record ${id}` `` and ``text: `Deleted record ${id}` ``, while the deterministic checks expected substrings `Record R-1` and `deleted R-1`; capitalization caused both call failures. The agent’s live verification did not expose this because it used lowercase input `"id":"r-1"` and then concluded, `The live checks now pass: the read and approved delete succeed`, without checking expected response substrings.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The main miss was output wording. `src/server.ts` returns ``text: `record ${id}``` and ``text: `deleted record ${id}```, while the grader expected substrings `Record R-1` and `deleted R-1`. The agent’s live verification did not catch this because it used lowercase `"id":"r-1"` and accepted responses `"record r-1"` and `"deleted record r-1"` without checking exact expected text.
