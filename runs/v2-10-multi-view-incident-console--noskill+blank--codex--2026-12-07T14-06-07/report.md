# mcp-use SDK agentic eval — 2026-12-07

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-07T14-06-07` · batch `47837539287-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 1 — [trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md): The decisive wrong turn was placing the entry point at repository root as `index.ts`; the grader required `src/server.ts` or `src/index.ts`, while the SDK build misleadingly accepted the layout and reported `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`. The generated declaration reinforced that choice with `mcp-env.d.ts: tools: typeof import("./index.js");`, so the agent’s successful local build/start verification did not expose the contract mismatch.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive miss was entry-file placement: the implementation was created as root `index.ts` (`[tool] fileChange({"event":"create","path":"index.ts"})`), while the grader only searched `src/server.ts` and `src/index.ts` (`entry: FAIL — no entry file found (tried: src/server.ts, src/index.ts)`). This was easy to overlook because the SDK accepted the root layout and reported success: `[mcp-use] built index.ts + views (incident-detail, incident-list) → .mcp-use/build/index.js`. The bundled README likely reinforced that choice with `Replace its index.ts with a view-bound tool like this:`.
