# mcp-use SDK agentic eval — 2026-12-02

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-02T14-06-30` · batch `46898514898-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 0% (0/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-10-multi-view-incident-console | noskill+blank | 0/3 |

## pass^k

pass^3: 0% (0/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

No passing trials.

## Failure breakdown

- `contract.entry`: 3

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 1 — [trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md): The decisive wrong turn was placing the server at repository-root `index.ts`; the grader required `src/server.ts` or `src/index.ts` and reported `entry: FAIL — no entry file found (tried: src/server.ts, src/index.ts)`. This was plausibly encouraged by the installed SDK README, which said `Replace its \`index.ts\` with a view-bound tool like this`, and the SDK itself accepted it: `[mcp-use] built index.ts + views (incident-detail, incident-list)`. The agent never reconciled that successful SDK build convention with the expected source layout, so all downstream contract checks were blocked despite live manual verification.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 2 — [trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md): The decisive wrong turn was placing the server at repository-root `index.ts` (`[tool] fileChange({"event":"create","path":"index.ts"})`) rather than a conventional `src/index.ts` or `src/server.ts`; the local CLI accepted it—`[mcp-use] built index.ts + views ...`—but the external entry discovery could not. This is especially notable because CLI help exposed an override, ``--entry <path> Server entry module``, yet the agent neither used it nor created a `src/` entry. The generated declaration reinforced the root layout with `tools: typeof import("./index.js");` in `mcp-env.d.ts`, making the locally successful workflow misleading.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was placing the server at repository-root `index.ts`; the produced tree shows `./index.ts` and no `src/server.ts` or `src/index.ts` in the final `find` output. This choice was encouraged by the SDK README the agent inspected, which says `Replace its index.ts` and labels it `index.ts — Server entry file`, while the agent’s own build confirmed `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`; this exposed an entry-layout mismatch with the external workflow.
