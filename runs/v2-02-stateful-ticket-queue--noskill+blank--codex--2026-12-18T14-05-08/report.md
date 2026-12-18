# mcp-use SDK agentic eval — 2026-12-18

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-18T14-05-08` · batch `50311046624-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 2m07s
- Median turns: 15
- Median tool calls: 22
- Median tokens in/out: 570163 / 6253
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The agent had to discover the SDK API from the installed package rather than prior guidance: it queried npm with `npm view mcp-use version description dist-tags --json`, then searched `node_modules/mcp-use` for `"streamable|create.*server|McpServer|tool\\("` and read `node_modules/mcp-use/README.md`, `dist/server.d.ts`, and `dist/config.d.ts`. The README quickstart supplied the eventual `MCPServer`, `server.tool`, Zod schema, and response shape.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The main wrong turn was installing `zod@3` (`npm install mcp-use@2.13.4 zod@3`), which failed typechecking because the SDK expected JSON-schema-capable Standard Schema support: `Property 'jsonSchema' is missing`. The agent diagnosed this and switched to `npm install zod@4`, after which the final `npx tsc --noEmit` completed successfully.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The main wrong turn was module configuration: `npm init -y` created `"type": "commonjs"`, and the first package edit left both `"type": "module"` and `"type": "commonjs"` in `package.json`. This caused the initial typecheck failure: `TS1309: The current file is a CommonJS module and cannot use 'await' at the top level.` A second package/source edit was needed before `npx tsc --noEmit` passed.
