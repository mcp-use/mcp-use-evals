# mcp-use SDK agentic eval — 2026-12-11

Run `v2-10-multi-view-incident-console--noskill+blank--codex--2026-12-11T14-06-39` · batch `48798500047-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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

- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 1 — [trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t1/memo.md): The decisive wrong turn was placing the entry at repository root: the agent followed the SDK README wording, `Replace its index.ts`, and created `index.ts`, while the grader only searched `src/server.ts, src/index.ts` and reported `entry: FAIL — no entry file found`. This is a convention mismatch worth documenting because the SDK itself successfully said `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`, giving the agent confidence that the layout was valid.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 2 — [trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t2/memo.md): The decisive wrong turn was placing the server at repository-root `index.ts`; the grader reports `entry: FAIL — no entry file found (tried: src/server.ts, src/index.ts)`, even though the SDK README example the agent followed said `Replace its index.ts`. The agent leaned heavily on installed-package discovery rather than a skill file or fetched docs: it ran `find node_modules/mcp-use`, inspected `node_modules/mcp-use/README.md`, grepped for `registerView|registerTool|MCP Apps|views/|outputSchema`, and read several `dist/*.d.ts` files.
- `v2-10-multi-view-incident-console` · `noskill+blank` · trial 3 — [trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md](trials/v2-10-multi-view-incident-console--noskill+blank--t3/memo.md): The decisive wrong turn was entry placement: the agent created root-level `index.ts` (`[tool] fileChange({"event":"create","path":"index.ts"})`), while the grader only searched `src/server.ts` and `src/index.ts`, producing `entry: FAIL — no entry file found`. This was likely encouraged by the installed SDK README, which explicitly said `Replace its index.ts` and labeled it `index.ts — Server entry file for tool definition and metadata`; the local CLI also successfully accepted it, reporting `[mcp-use] built index.ts + views ... → .mcp-use/build/index.js`, masking the grader incompatibility.
