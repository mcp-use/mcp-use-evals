# mcp-use SDK agentic eval — 2026-12-18

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-18T14-05-23` · batch `50311046624-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The main miss was grader-sensitive response wording. `src/server.ts` returns ``text: `Read record ${id}``` and ``text: `Deleted record ${id}```, while the deterministic checks required `Record R-1` and lowercase `deleted R-1`; the agent’s verification only concluded “`read_record succeeds`” and “`Approved deletion succeeds`” rather than checking exact expected text. Its manual test also used lowercase input—`"id":"r-1"`—so the observed outputs, `"Read record r-1"` and `"Deleted record r-1"`, did not expose the grader’s case-sensitive expectations.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The main miss was tool-output wording. The read handler returned `record: \`record:${id}\`` and JSON text (`src/server.ts`: `text: JSON.stringify(result)`), while the expected observable phrase was “Record R-1.” Likewise, deletion returned `{ id, deleted: true as const }` and JSON text rather than “deleted R-1.” The agent’s manual checks only confirmed protocol success, not task-level response semantics: the read response was `{"id":"r-1","record":"record:r-1"}`, and the approved delete response was `{"id":"r-1","deleted":true}`. Its final summary therefore overstated verification with `Approved deletion proceeds through middleware to the handler` without checking expected human-readable content.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The main miss was output-contract wording: `src/server.ts` returns ``text: `Read record ${id}` `` and ``text: `Deleted record ${id}` ``, while the grader expected strings containing `Record R-1` and lowercase `deleted R-1`. The agent’s live checks did not catch this because it only observed success, using `record-1` and accepting responses `"Read record record-1"` and `"Deleted record record-1"` without asserting exact expected substrings.
