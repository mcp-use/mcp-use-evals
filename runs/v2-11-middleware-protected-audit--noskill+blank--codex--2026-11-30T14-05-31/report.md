# mcp-use SDK agentic eval — 2026-11-30

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-11-30T14-05-31` · batch `46434849569-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `contract.calls`: 2
- `contract.resources`: 1

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 1 — [trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t1/memo.md): The decisive miss was output casing: `src/server.ts` returns ``text: `record ${id}```, while the grader expected `"Record R-1"` and reported `"record R-1" did not match ... "Record R-1"`. The agent’s own verification exposed the lowercase response—`"text":"record r-1"`—but it treated the run as successful, saying `The server is implemented and typechecks` and later `Verified with live MCP requests`, so the manual check lacked an assertion against the expected response text.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The main miss was exact response wording: `src/server.ts` returns ``text: `Read record ${id}``` and ``text: `Deleted record ${id}```, while the deterministic checks expected case-sensitive substrings `Record R-1` and `deleted R-1`. The agent’s live verification only confirmed that calls completed—showing `"Read record one"` and `"Deleted record three"`—so it did not test the expected output text closely enough before declaring that it had “confirm[ed] middleware enforcement and the exact audit ordering.”
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The agent relied heavily on installed SDK artifacts rather than a skill file or fetched docs, inspecting `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, `tools.d.ts`, and `node_modules/mcp-use/README.md` after grepping for `"use\\(|streamable|resource\\(|tool\\("`. This discovery work was effective but relatively broad, spanning several commands over generated declarations.
