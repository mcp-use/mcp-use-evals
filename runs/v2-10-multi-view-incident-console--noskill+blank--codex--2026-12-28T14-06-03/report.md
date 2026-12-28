# mcp-use SDK agentic eval — 2026-12-28

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-28T14-06-03` · batch `52310995252-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 1 — [trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md): The decisive mistake was entry-file placement: the agent created root-level `index.ts` (`[tool] fileChange({"event":"create","path":"index.ts"})`), while the grader searched `src/server.ts` and `src/index.ts`, causing `entry: FAIL — no entry file found`. This was masked by the SDK CLI accepting the root file locally: `"[mcp-use] built index.ts + views ... → .mcp-use/build/index.js"`. The agent therefore concluded success—`"TypeScript and the inline MCP Apps build now pass"`—without checking the expected scaffold/entry convention.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 2 — [trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md): The decisive wrong turn was placing the entry at repository root: `index.ts` contains `export default server;`, while no `src/server.ts` or `src/index.ts` was produced. This aligned with the SDK README excerpt—`Replace its index.ts with a view-bound tool like this`—and the CLI successfully reported `[mcp-use] built index.ts + views`, but it did not match the grader’s entry-file convention.
