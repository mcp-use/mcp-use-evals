# mcp-use SDK agentic eval — 2026-12-30

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-30T14-05-19` · batch `52765766565-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 2 — [trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md): The decisive wrong turn was placing the entry point at project root: the agent created `index.ts`, and generated typing also referenced `typeof import("./index.js")`, while the grader only searched `src/server.ts` and `src/index.ts` (`entry: FAIL — no entry file found`). Local tooling masked this mismatch because it reported `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`, leading the agent to conclude that production checks had passed.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was placing the entry at repository root (`index.ts`) rather than either discovered contract location; the grader reports `no entry file found (tried: src/server.ts, src/index.ts)`, while the transcript shows `[tool] fileChange({"event":"create","path":"index.ts"})`. This was avoidable because CLI discovery exposed an explicit override—`--entry <path> Server entry module`—but the agent built with only `npx mcp-use build --inline`, so its local success (`built index.ts + views`) did not test the grader’s expected entry convention.
