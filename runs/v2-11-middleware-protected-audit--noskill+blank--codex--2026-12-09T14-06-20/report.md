# mcp-use SDK agentic eval — 2026-12-09

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-09T14-06-20` · batch `48319503372-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The main miss was tool-result wording: `src/server.ts` returns ``text: `record:${id}``` and ``text: `deleted:${id}```, while the checks required `Record R-1` and `deleted R-1`. The agent’s own end-to-end verification reproduced `"text":"record:alpha"` and `"text":"deleted:alpha"` but only checked that calls completed, so it did not catch the externally expected formatting.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The main failure was tool-result wording rather than MCP behavior: `src/server.ts` returns ``text: `Read record ${id}``` while the grader expected a substring `Record R-1`, and returns ``text: `Deleted record ${id}``` while the grader expected lowercase `deleted R-1`. The agent’s own verification reproduced both problematic strings—`"Read record r-1"` and `"Deleted record r-1"`—but concluded that “`The end-to-end protocol check is working`,” so it did not test or notice case-sensitive output expectations.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The main miss was deterministic response wording: `src/server.ts` returns ``text: `record ${id} read` `` and ``text: `record ${id} deleted` ``, while the grader expected substrings `Record R-1` and `deleted R-1`. The agent’s live verification only confirmed its own wording—`"text":"record r-1 read"` and `"text":"record r-1 deleted"`—then declared `Verified successfully`, so it did not test expected capitalization or word order.
