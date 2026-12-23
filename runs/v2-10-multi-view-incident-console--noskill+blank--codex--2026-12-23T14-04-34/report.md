# mcp-use SDK agentic eval — 2026-12-23

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-23T14-04-34` · batch `51350890307-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 1 — [trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md): The decisive wrong turn was placing the entry at root as `server.ts` (`[tool] fileChange({"event":"create","path":"server.ts"})`), while the grader reports `no entry file found (tried: src/server.ts, src/index.ts)`. This happened despite substantial entry-point investigation: the agent read the package README saying `Replace its index.ts`, inspected CLI help showing `--entry <path>`, and grepped installed CLI code for `"index\\.ts|server\\.ts|resolve.*entry"`. The local build then reinforced the mistaken layout by succeeding with `[mcp-use] built server.ts + views ... → .mcp-use/build/index.js`, so the agent never created a `src/` entry.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 2 — [trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md): The decisive wrong turn was placing the entry at repository root as `server.ts`, while the grader only tried `src/server.ts` and `src/index.ts`; the produced declaration also confirms the root layout with `tools: typeof import("./server.js");` in `mcp-env.d.ts`. This was reinforced by local SDK behavior: the agent inspected the CLI and found candidates including `"index.ts","index.tsx","server.ts","server.tsx"`, then saw a successful local build: ``[mcp-use] built server.ts + views ... → .mcp-use/build/index.js``. The mismatch between the CLI’s accepted root entry and the grader’s entry convention is the main compatibility papercut.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was placing the server at repository-root `index.ts` (`index.ts`: `export default server;`) rather than at either expected entry path, `src/server.ts` or `src/index.ts`; this left the otherwise implemented server undiscoverable to the grader. The SDK’s own guidance likely encouraged that choice: the agent read `node_modules/mcp-use/README.md`, which said `Replace its \`index.ts\` with a view-bound tool like this`, and the local CLI reinforced it with `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`. Thus, local build/start verification passed while the required entry convention remained untested: the transcript reports `mcp-use server running at http://localhost:4317/mcp` and successful calls to `tools/list`, `resources/list`, both tools, and both resources.
