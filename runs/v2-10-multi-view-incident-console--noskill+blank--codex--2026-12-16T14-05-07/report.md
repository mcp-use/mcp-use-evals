# mcp-use SDK agentic eval — 2026-12-16

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-16T14-05-07` · batch `49814760294-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 1 — [trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md): The decisive wrong turn was placing the entry at root `index.ts`; the grader only searched `src/server.ts` and `src/index.ts`, while the agent’s own build reported `[mcp-use] built index.ts + views ...`. The generated registration reinforced that choice with `mcp-env.d.ts: tools: typeof import("./index.js");`. Despite extensive local verification, this layout caused the recorded `contract.entry` failure.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was placing the server at repository-root `index.ts`; the grader reports `no entry file found (tried: src/server.ts, src/index.ts)`, while the produced source is `index.ts` and the generated declaration imports `typeof import("./index.js")`. This was encouraged by conflicting SDK guidance: the agent consulted `node_modules/mcp-use/README.md`, whose example explicitly labels ``index.ts` — Server entry file`, and the SDK build reinforced that choice with `[mcp-use] built index.ts + views`. The agent never created either expected `src/` entry despite claiming the workflow was verified.
