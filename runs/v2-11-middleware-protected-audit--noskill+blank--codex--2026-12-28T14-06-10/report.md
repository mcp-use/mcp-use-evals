# mcp-use SDK agentic eval — 2026-12-28

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-28T14-06-10` · batch `52310995252-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The main miss was response-text compatibility: `src/server.ts` returns ``text: `Read record ${id}``` and ``text: `Deleted record ${id}```, while the deterministic checks expected case-sensitive substrings `Record R-1` and `deleted R-1`. The agent’s live verification did not expose this because it used `"id":"record-1"` and only observed `"Read record record-1"` / `"Deleted record record-1"` without asserting expected substrings.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The substantive miss was the read-tool response casing: `src/server.ts` returns ``text: `record ${id}```, while the deterministic check expected `Record R-1`; the agent’s own verification used `"id":"record-1"` and observed `"text":"record record-1"`, so it validated behavior without checking the grader-sensitive output form.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The decisive miss was output casing: `src/server.ts` returns ``text: `Deleted record ${id}```, while the expected substring was lowercase `deleted R-1`; the agent’s live check only observed and accepted `"Deleted record record-1"` without testing the grader-style ID or case-sensitive wording. Its conclusion therefore overclaimed that “`The live protocol checks passed`” and the resource text was “`exactly as specified`” while not asserting the approved-delete response text.
