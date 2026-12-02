# mcp-use SDK agentic eval — 2026-12-02

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-02T14-06-28` · batch `46898514898-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The main miss was deterministic response wording: `src/server.ts` returns ``text: `record ${id}``` and ``text: `deleted record ${id}```, while the grader expected substrings `Record R-1` and `deleted R-1`. The agent’s live verification reproduced these exact outputs—`"text":"record r1"` and `"text":"deleted record r1"`—but still concluded that “`The read and both delete paths are behaving correctly`,” so the verification checked protocol behavior rather than likely output-contract details.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The decisive miss was tool response wording: `src/server.ts` returns ``text: `record:${id}``` and ``text: `deleted:${id}```, while the grader expected strings containing `Record R-1` and `deleted R-1`. The agent’s own verification exposed the exact outputs—`"text":"record:record-1"` and `"text":"deleted:record-1"`—but it still concluded, `Verification passed`, so the checks validated only successful invocation rather than expected response content.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The decisive miss was output casing: `src/server.ts` returns ``text: `Deleted record ${id}```, while the grader expected a substring `deleted R-1`. The agent’s own verification used a different ID and only checked that deletion completed—`"text":"Deleted record record-1"` followed by “the approved delete completed successfully”—so it did not catch the case-sensitive contract mismatch.
