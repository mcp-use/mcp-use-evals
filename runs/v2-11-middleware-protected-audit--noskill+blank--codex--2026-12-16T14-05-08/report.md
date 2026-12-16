# mcp-use SDK agentic eval — 2026-12-16

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-16T14-05-08` · batch `49814760294-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The decisive miss was output casing: `src/server.ts` returns ``text: `record ${id}```, while the deterministic check reports `"record R-1" did not match ... "Record R-1"`. The agent’s live verification did not expose this because it called with lowercase `"id":"r-1"` and accepted the lowercase response `"text":"record r-1"` as success.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The main miss was deterministic tool-response wording: `src/server.ts` returns ``text: `read:${id}``` and ``text: `deleted:${id}```, while the grader expected text containing `Record R-1` and `deleted R-1`. The agent’s own verification exposed the exact outputs—`"text":"read:alpha"` and `"text":"deleted:alpha"`—but it treated “Read succeeds” and “Approved delete succeeds” as sufficient rather than checking the expected human-readable wording.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The main miss was tool response wording: `src/server.ts` returns ``text: `record:${id}` `` and ``text: `deleted:${id}` ``, while the deterministic checks required text containing `Record R-1` and `deleted R-1`. The agent’s live verification reinforced its own colon-formatted outputs rather than testing likely contract wording: it observed `"text":"record:read-1"` and `"text":"deleted:delete-2"` and then declared, `Verification passed over /mcp`.
