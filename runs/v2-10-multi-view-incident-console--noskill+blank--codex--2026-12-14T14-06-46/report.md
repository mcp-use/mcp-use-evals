# mcp-use SDK agentic eval — 2026-12-14

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-14T14-06-46` · batch `49304465279-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 1 — [trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md): The decisive wrong turn was placing the server at repository-root `index.ts`; the produced source is `index.ts`, while the deterministic entry check reports `no entry file found (tried: src/server.ts, src/index.ts)`. The agent trusted the CLI’s successful auto-discovery—`[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`—and never created either conventional `src/` entry, so its local build success did not match the grader’s entry expectations.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was entry placement: the server was created as root `index.ts` (`index.ts`: `export default server;`), while the grader only searched `src/server.ts` and `src/index.ts` (`entry: FAIL — no entry file found (tried: src/server.ts, src/index.ts)`). This was encouraged by the installed CLI’s broader discovery contract, which the agent explicitly inspected and found as `["src/index.ts", ... ,"index.ts", ...]`; its own build then confirmed `[mcp-use] built index.ts + views`. The mismatch between CLI-supported root entries and the grading/runtime entry expectation caused all downstream checks to be blocked despite local success.
