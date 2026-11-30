# mcp-use SDK agentic eval — 2026-11-30

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-11-30T14-05-31` · batch `46434849569-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 1 — [trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md): The decisive mistake was placing the entry at repository root (`./index.ts`) rather than a grader-discoverable path; the final file listing shows `./index.ts` and no `src/server.ts` or `src/index.ts`. This is especially notable because the agent relied on the package README’s root-entry example, quoting `Replace its index.ts with a view-bound tool`, and the SDK itself reported `[mcp-use] built index.ts + views`, so the local workflow did not expose the grader’s entry-path expectation.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was placing the entry at repository root: the produced file is `index.ts`, while the deterministic check reported `no entry file found (tried: src/server.ts, src/index.ts)`. This was especially easy to miss because the SDK CLI accepted the layout and reported `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`, so the agent’s local build/start verification passed despite the grader-incompatible location. The generated declaration reinforced that choice with `tools: typeof import("./index.js");` in `mcp-env.d.ts`.
