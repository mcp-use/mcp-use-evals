# mcp-use SDK agentic eval — 2026-12-11

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-11T14-06-42` · batch `48798500047-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m48s
- Median turns: 22
- Median tool calls: 34
- Median tokens in/out: 897905 / 9422
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The main discovery friction was documentation access: `npm view mcp-use readme --json` produced an empty file (`0 /tmp/mcp-use-readme.json`), and parsing it failed with `Unexpected end of JSON input`. The agent recovered by inspecting the installed package directly, using `rg -n "streamable|Streamable|http" node_modules/mcp-use/README.md node_modules/mcp-use/dist` and reading `node_modules/mcp-use/dist/server.d.ts`; the README itself pointed to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but no fetched docs page or skill file appears in the transcript.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The agent had to discover the SDK shape by grepping installed package material rather than relying on a skill or fetched web docs: `rg -n "streamable|Streamable|createMCPServer|MCPServer|tool\(" node_modules/mcp-use` followed by reads of `node_modules/mcp-use/README.md`, `dist/server.d.ts`, `dist/config.d.ts`, and `dist/tools.d.ts`. The local README pointed to `https://mcp-use.com/docs/typescript/server/tools`, but the transcript does not show that URL being fetched.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The agent had to discover the SDK shape locally rather than from a skill or fetched docs: it inspected `node_modules/mcp-use/README.md`, `dist/index.d.ts`, `dist/server.d.ts`, and searched for `"listen\\("` and `"MCPServer\\("`. The initial `npm view mcp-use readme --json` produced no README content beyond package metadata, despite exposing the docs link `"https://docs.mcp-use.com/v2/typescript/getting-started/welcome"` later in the installed README.
