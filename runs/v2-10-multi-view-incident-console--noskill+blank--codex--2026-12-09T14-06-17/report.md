# mcp-use SDK agentic eval — 2026-12-09

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-09T14-06-17` · batch `48319503372-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 0% (0/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-10-multi-view-incident-console | noskill+blank | 0/2 |

## pass^k

pass^2: 0% (0/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

No passing trials.

## Failure breakdown

- `contract.entry`: 2

Invalid trials: 1

- `infra.agent`: 1

## SDK path

- `mcp-use`: 2
- `unknown`: 1

## Memos

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 1 — [trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md): The decisive wrong turn was placing the server at root `index.ts`; the SDK build accepted it — `[mcp-use] built index.ts + views ...` — but the required contract looked under `src/`, leaving no `src/index.ts` or `src/server.ts`. Discovery likely encouraged this choice because grepping the installed CLI exposed candidates including `"index.ts","index.tsx","server.ts","server.tsx"`.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 2 — [trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md): The decisive wrong turn was placing the entry at repository root as `index.ts`; the grader searched only `src/server.ts` and `src/index.ts`, while the agent followed the installed README’s instruction, `Replace its index.ts with a view-bound tool like this:`. This mismatch was easy to miss because the SDK itself accepted the layout and reported `[mcp-use] built index.ts + views (incident-detail, incident-list)`, so the agent’s local build/start verification passed despite the grader’s `contract.entry` failure.
