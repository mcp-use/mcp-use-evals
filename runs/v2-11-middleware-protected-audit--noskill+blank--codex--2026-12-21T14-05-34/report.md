# mcp-use SDK agentic eval — 2026-12-21

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-21T14-05-34` · batch `50817603309-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The main miss was deterministic response wording, not the SDK integration. `src/server.ts` returned ``text: `record ${id}` `` while the grader expected `Record R-1`, and returned ``text: `deleted record ${id}` `` while the grader expected `deleted R-1`. The agent’s own live verification reproduced both mismatches—`"text":"record r-1"` and `"text":"deleted record r-1"`—but it only checked that the calls succeeded, concluding, “`accepted the read`” and “`allowed the correctly approved deletion`,” without validating exact expected text.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The main miss was tool response wording: `index.ts` returns ``text: `record:${id}` `` and ``text: `deleted:${id}` ``, while the grader expected text containing `Record R-1` and `deleted R-1`. The agent’s own live checks reinforced the mistake because it tested lowercase `r-1` and accepted `record:r-1` / `deleted:r-1`, then concluded, `The live endpoint now returns the expected read result`; it did not compare responses against the grader’s expected human-readable format.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The main miss was exact response wording: `src/server.ts` returns `text: \`record ${id}\`` and `text: \`deleted record ${id}\``, while the deterministic checks expected strings containing `Record R-1` and `deleted R-1`. The agent’s own end-to-end output exposed both forms—`"text": "record first"` and `"text": "deleted record first"`—but it concluded only that “`The HTTP checks now show ... the approved path`,” without checking expected response text.
