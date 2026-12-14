# mcp-use SDK agentic eval — 2026-12-14

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-14T14-06-44` · batch `49304465279-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The decisive miss was a casing mismatch in the read tool: `src/server.ts` returns ``text: `record ${id}```, while the grader expected `Record R-1`; the agent’s own check used lowercase input and accepted `"text":"record r-1"`, so it did not catch the contract-sensitive output.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The main miss was tool response wording: `src/server.ts` returns ``text: `record:${id}``` and ``text: `deleted:${id}```, while the grader expected strings containing `Record R-1` and `deleted R-1`. The agent’s live check exposed those exact colon-form outputs—`"text":"record:r-1"` and `"text":"deleted:r-1"`—but it still concluded that the endpoint had returned “the expected read result” and “an approved deletion,” so verification did not catch the contract mismatch.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The main miss was output-contract precision: `src/server.ts` returns `text: \`record ${id}\`` and `text: \`deleted record ${id}\``, while the deterministic checks expected strings containing `Record R-1` and `deleted R-1`. The agent’s own end-to-end verification confirmed only its chosen wording—`"text":"record r-1"` and `"text":"deleted record r-1"`—without checking the expected capitalization or exact substring, so the run appeared successful despite both call failures.
