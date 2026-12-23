# mcp-use SDK agentic eval — 2026-12-23

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-23T14-04-24` · batch `51350890307-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 67% (2/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 2/3 |

## pass^k

pass^3: 0% (0/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m51s
- Median turns: 12.5
- Median tool calls: 24
- Median tokens in/out: 549571 / 6001
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

- `contract.calls`: 1

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The main discovery cost was learning the SDK API from the installed package rather than from a concise example: the agent first queried npm with `npm view mcp-use version description repository.url dist.tarball --json && npm view mcp-use readme --json`, then inspected `node_modules/mcp-use/README.md`, grepped declarations with `rg -n "listen|streamable|http|serve|Node"`, and opened `dist/server.d.ts`, `dist/node-http.d.ts`, and `dist/config.d.ts`. Those declarations supplied the important transport defaults, including `@defaultValue "3000"` and the note that `listen()` uses `PORT`.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The decisive contract miss was over-validating IDs: `src/server.ts` defines `.regex(/^\d+$/, "id must be a positive integer string")`, so `"ghost"` never reaches the handler’s `Ticket ${id} not found.` branch. The agent verified unknown IDs only with numeric `"999"`—the lifecycle output showed `"Ticket 999 not found."`—which failed to expose the grader’s `"ghost"` case and its `"Input validation error: ... id must be a positive integer string"` response.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The main discovery cost was determining the SDK shape from the installed package rather than an external guide. The agent first queried npm with `npm view mcp-use version description repository.url peerDependencies dependencies --json`, then searched internals using `rg -n "streamable|MCPServer|createMcp|tool\\(" node_modules/mcp-use/README.md node_modules/mcp-use/dist`. It specifically relied on the bundled README quickstart (`import { MCPServer } from "mcp-use";`) and declaration files, including the `listen(port?: number | undefined, options?: ListenOptions)` signature. No skill file or fetched docs URL appears in the transcript; the only docs link shown came from the local README: `https://mcp-use.com/docs/typescript/server/tools`.
