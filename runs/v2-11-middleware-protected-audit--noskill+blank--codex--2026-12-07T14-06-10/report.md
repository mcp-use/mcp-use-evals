# mcp-use SDK agentic eval — 2026-12-07

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-07T14-06-10` · batch `47837539287-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The main miss was an output-capitalization mismatch in `src/server.ts`: the handler returns ``text: `record ${id}```, while the deterministic check expected `Record R-1`. The agent’s protocol test did not catch this because it called with lowercase `"id":"r-1"` and accepted the response `"text":"record r-1"` without checking the expected capitalization.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The decisive miss was tool response wording: `index.ts` returns ``text: `record:${id}``` and ``text: `deleted:${id}```, while the deterministic checks required text containing `Record R-1` and `deleted R-1`. The agent’s own verification reinforced the wrong format because it accepted outputs `"record:r-1"` and `"deleted:r-1"` without checking the grader-compatible phrasing.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The main miss was tool output wording: `src/server.ts` returns ``text: `record:${id}``` and ``text: `deleted:${id}```, while the deterministic checks expected text containing `Record R-1` and `deleted R-1`. The agent’s live verification reinforced the mistake rather than catching it because it used lowercase `"id":"r-1"` and accepted responses `"record:r-1"` and `"deleted:r-1"` without checking expected wording.
