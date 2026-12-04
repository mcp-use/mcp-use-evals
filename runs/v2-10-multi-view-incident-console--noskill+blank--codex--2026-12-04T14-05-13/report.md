# mcp-use SDK agentic eval — 2026-12-04

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-04T14-05-13` · batch `47349912618-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 2 — [trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md): The decisive wrong turn was placing the entry at repository root: the produced server is `index.ts`, while the deterministic runner searched only `src/server.ts` and `src/index.ts` (`entry: FAIL — no entry file found (tried: src/server.ts, src/index.ts)`). This is a workflow mismatch/papercut because local SDK discovery reinforced the root layout: the README said `Replace its index.ts`, and the local build reported `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`; consequently, the agent believed the project was complete despite the grader being unable to enter it.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was placing the server at root `index.ts`; the grader searched only `src/server.ts` and `src/index.ts`, while the CLI’s permissive discovery masked this because it reported ``[mcp-use] built index.ts + views ... → .mcp-use/build/index.js``. The generated declaration reinforced that layout with `mcp-env.d.ts: interface Register { tools: typeof import("./index.js"); }`, so local typecheck/build/start verification did not expose the contract-entry mismatch.
