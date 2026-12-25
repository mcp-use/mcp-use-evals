# mcp-use SDK agentic eval — 2026-12-25

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-25T14-04-44` · batch `51796640328-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 2 — [trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md): The decisive wrong turn was placing the entry point at repository root: the agent created `index.ts`, and the SDK README it consulted explicitly said, `Replace its index.ts with a view-bound tool like this`. That worked with the SDK CLI—`[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`—but did not match the grader’s required `src/server.ts` or `src/index.ts`, producing `entry: FAIL — no entry file found (tried: src/server.ts, src/index.ts)`. This is a significant convention mismatch: the SDK’s documented/scaffold convention and CLI accepted an entry location that the surrounding workflow rejected.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was placing the server at root `index.ts`; the grader only searched `src/server.ts` and `src/index.ts`, while the agent’s own build output reinforced the incompatible layout with `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`. The CLI documentation exposed `--entry <path>` but apparently did not make the expected conventional entry path obvious: `--entry <path> Server entry module`. This is especially unfortunate because the implementation itself did default-export correctly at `index.ts: export default server;`.
