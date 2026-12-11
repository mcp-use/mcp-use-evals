# mcp-use SDK agentic eval — 2026-12-11

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-11T14-06-35` · batch `48798500047-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The main miss was tool-result wording: `src/server.ts` returns ``text: `record:${id}` `` and ``text: `deleted:${id}` ``, while the deterministic checks expected text containing `Record R-1` and `deleted R-1`. The agent’s manual verification reinforced the wrong format rather than catching it: it called with lowercase `"id":"r-1"` and accepted responses `"record:r-1"` and `"deleted:r-1"` as “the intended behavior.”
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The main miss was response-text compatibility: `src/server.ts` returned ``Read record ${id}``, while the grader expected a substring `Record R-1`; it also returned ``Deleted record ${id}``, while the expected substring was lowercase `deleted R-1`. The agent’s manual verification only checked that calls succeeded—reporting “`read_record succeeds`” and “`Approved delete succeeds`”—so it did not validate exact response text or casing.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The main miss was response wording: `src/server.ts` returns `text: \`record:${id}\`` and `text: \`deleted:${id}\``, while the expected contract required different capitalization/separators. The agent’s live checks merely echoed those outputs—`"text": "record:r-1"` and `"text": "deleted:r-1"`—so verification confirmed implementation behavior without checking the required consumer-facing strings.
