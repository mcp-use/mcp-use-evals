# mcp-use SDK agentic eval — 2026-12-23

Run `v2-11-middleware-protected-audit--noskill+blank--codex--2026-12-23T14-04-28` · batch `51350890307-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 0% (0/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-11-middleware-protected-audit | noskill+blank | 0/2 |

## pass^k

pass^2: 0% (0/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

No passing trials.

## Failure breakdown

- `contract.calls`: 1
- `contract.resources`: 1

Invalid trials: 1

- `infra.agent`: 1

## SDK path

- `mcp-use`: 2
- `unknown`: 1

## Memos

- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 2 — [trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t2/memo.md): The decisive miss was the read response’s capitalization: `src/server.ts` returns ``text: `record ${id}```, and the agent’s own verification only confirmed `"text":"record r-1"`. It therefore never caught the grader’s expected `"Record R-1"`; its final statement that “`read_record` allowed” checked authorization/success, not the exact response contract.
- `v2-11-middleware-protected-audit` · `noskill+blank` · trial 3 — [trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md](trials/v2-11-middleware-protected-audit--noskill+blank--t3/memo.md): The agent relied heavily on package internals for API discovery, grepping `node_modules/mcp-use` for `"server\\.use|mcp:tools/call"` and then reading `dist/server.d.ts`, `dist/config.d.ts`, and `dist/middleware/mcp-middleware.d.ts`; no external docs URL appears in the transcript.
