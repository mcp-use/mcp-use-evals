# mcp-use SDK agentic eval — 2026-12-25

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-25T14-04-37` · batch `51796640328-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The decisive miss was the read result’s capitalization: `src/server.ts:56` returns ``text: `record ${id}```, and the live check confirmed `"text":"record alpha"`. The grader expected `"Record R-1"` and reported that `"record R-1" did not match ... "Record R-1"`. The agent therefore validated that the call worked but did not catch the contract-sensitive output mismatch before declaring, `The live MCP checks now pass`.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The main miss was semantic output wording: `src/server.ts` returns ``text: `record:${id}` `` and ``text: `deleted:${id}` ``, while the grader expected text containing `Record R-1` and `deleted R-1`. The agent’s own verification never asserted either payload; `tests/verify.ts` merely does `await client.callTool(...)`, so its claim that “Verification is clean” did not cover the contract that failed.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The main miss was a case-sensitive response mismatch: `src/server.ts` returns ``text: `record ${id}```, while the deterministic check expected `Record R-1`. The agent’s own verification reinforced the wrong casing because it called with lowercase `"id":"r-1"` and accepted the response `"text":"record r-1"` without testing the prompt/grader-style `R-1`.
