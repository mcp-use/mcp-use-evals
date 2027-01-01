# mcp-use SDK agentic eval — 2027-01-01

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2027-01-01T14-05-13` · batch `53149020654-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The decisive miss was the read tool’s response casing: `src/server.ts` returns ``text: `record ${id}```, while the grader expected text containing `Record R-1`. The agent’s manual check did not catch this because it used a different fixture—`"id":"record-1"`—and only confirmed the self-consistent output `"text":"record record-1"` rather than testing the expected `R-1`/`Record R-1` form.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The main miss was exact response wording: `src/server.ts` returns ``text: `record ${id}``` and ``text: `deleted record ${id}```, while the grader expected `Record R-1` and `deleted R-1`; this caused both `call:read_record:1: FAIL` and approved `call:delete_record:2: FAIL`. The prompt did not explicitly prescribe these strings, so stronger compatibility-oriented verification was needed.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The main miss was tool-result wording: `src/server.ts` returns ``text: `record:${id}` `` and ``text: `deleted:${id}` ``, while the grader required outputs containing `Record R-1` and `deleted R-1`. The agent’s own verification showed `"text":"record:r-1"` and `"text":"deleted:r-1"`, but it still concluded, `the approved delete succeeded`; checking only protocol success rather than expected user-facing text let both call-contract failures slip through.
