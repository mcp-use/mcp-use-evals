# mcp-use SDK agentic eval — 2026-12-21

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-21T14-05-32` · batch `50817603309-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 2m10s
- Median turns: 14
- Median tool calls: 18
- Median tokens in/out: 493737 / 5374
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The main wrong turn was project-module configuration: the first typecheck failed with `TS1309: The current file is a CommonJS module and cannot use 'await' at the top level.` Inspection showed `package.json` contained both `"type": "module"` and a later `"type": "commonjs"`, apparently from fighting the `npm init` scaffold; after editing that file, `npx tsc --noEmit` passed.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The agent had to discover the SDK API from package metadata and installed declarations rather than an existing scaffold: it ran `npm view mcp-use version description homepage repository.url && npm view mcp-use readme --json`, then searched `rg -n "class MCPServer|run\(|listen\(|streamable" node_modules/mcp-use`. It further inspected `node_modules/mcp-use/dist/server.d.ts`, `tools.d.ts`, and `config.d.ts` to determine `MCPServer.listen`, tool registration, callback typing, and transport behavior.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The agent spent several calls discovering the SDK API rather than relying on a skill: it fetched npm metadata/readme with `npm view mcp-use readme`, then inspected installed declarations via `sed -n '1,360p' node_modules/mcp-use/dist/server.d.ts` and searched for `listen(`. This successfully exposed the transport behavior, including `listen(port?: number | undefined, options?: ListenOptions)`.
