# mcp-use SDK agentic eval — 2026-12-21

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-21T14-05-29` · batch `50817603309-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 2 — [trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md): The decisive mistake was entry placement: the server was created at root `index.ts`, while the deterministic check reports `entry: FAIL — no entry file found (tried: src/server.ts, src/index.ts)`. This was reinforced by SDK guidance that said `Replace its index.ts`, and the SDK CLI itself accepted it: `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`. Thus local build/start verification passed while the grader could not discover the project entry.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was placing the server at repository root as `index.ts`; the produced declaration confirms `tools: typeof import("./index.js")`, while the deterministic entry check only searched `src/server.ts` and `src/index.ts`. This was easy to miss because the SDK CLI accepted the layout and reported `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`, so the agent’s own build/start verification gave false confidence about the grader-compatible entry convention.
