# mcp-use SDK agentic eval — 2027-01-01

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2027-01-01T14-05-11` · batch `53149020654-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 1 — [trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md): The decisive wrong turn was placing the entry at repository root as `index.ts`, while the deterministic check searched `src/server.ts` and `src/index.ts`; the produced source is `index.ts`, and the reported failure says `entry: FAIL — no entry file found (tried: src/server.ts, src/index.ts)`. This was an SDK/workflow mismatch: the agent followed the installed README’s explicit guidance, `Replace its index.ts with a view-bound tool like this`, and the SDK itself accepted that layout with `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 2 — [trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md): The decisive wrong turn was placing the server at root `index.ts`; the grader searched only `src/server.ts` and `src/index.ts` (`entry: FAIL — no entry file found (tried: src/server.ts, src/index.ts)`). This was masked by the SDK CLI accepting the root entry: `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`, so the agent’s local build/start checks did not expose the contract mismatch.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was placing the entry at repository root as `server.ts` (`export default server;`) rather than under the expected `src/` entry convention; the generated bridge reinforced that choice with `mcp-env.d.ts: tools: typeof import("./server.js");`. The agent’s local workflow masked the incompatibility because the CLI reported, `[mcp-use] built server.ts + views ... → .mcp-use/build/index.js`, and the agent concluded, `The production build and typecheck are clean.`
