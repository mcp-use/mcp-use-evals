# mcp-use SDK agentic eval — 2026-12-18

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-18T14-05-07` · batch `50311046624-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 1 — [trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md): The decisive wrong turn was placing the entry at root `index.ts` rather than under `src/`; the final file listing showed `./index.ts` and no `src/server.ts` or `src/index.ts`: `find ... | sort` returned `./index.ts`, `./mcp-env.d.ts`, and the two view files. This choice was understandable because the installed README explicitly instructed, `Replace its index.ts with a view-bound tool like this`, and the local CLI reinforced it by reporting `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`. Thus local build/start verification passed while the trial’s expected entry convention was missed.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 2 — [trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md): The decisive wrong turn was placing the entry point at repository root (`index.ts`) even though the grader searched only `src/server.ts` and `src/index.ts`; the produced declaration reinforces that layout with `tools: typeof import("./index.js");` in `mcp-env.d.ts`. The SDK CLI made this easy to miss because it explicitly accepted and built that file: `[mcp-use] built index.ts + views (incident-detail, incident-list) → .mcp-use/build/index.js`, and runtime testing then reported `mcp-use server running at http://localhost:3100/mcp`. Thus the agent’s own build/start checks passed while the required entry convention remained unmet.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was placing the entry at repository root: the produced file is `index.ts`, while the grader reports `no entry file found (tried: src/server.ts, src/index.ts)`. This was reinforced by bundled documentation: `node_modules/mcp-use/README.md` explicitly said `Replace its index.ts`, and the build confirmed `[mcp-use] built index.ts + views`. The agent never created either expected `src/` entry, even though its final inventory showed only `./index.ts`.
