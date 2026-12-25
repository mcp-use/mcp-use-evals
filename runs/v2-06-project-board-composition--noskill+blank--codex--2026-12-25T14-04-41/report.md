# mcp-use SDK agentic eval — 2026-12-25

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-25T14-04-41` · batch `51796640328-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m32s
- Median turns: 18
- Median tool calls: 23
- Median tokens in/out: 849053 / 6850
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The main wrong turn was a package configuration edit that left duplicate module declarations: `package.json` showed both `"type": "module"` and `"type": "commonjs"`, which caused `error TS1309: The current file is a CommonJS module and cannot use 'await' at the top level.` The agent corrected `package.json` and reran `npx tsc --noEmit` successfully.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The main wrong turn was module configuration: `npm init -y` generated `"type": "commonjs"`, after which typechecking failed with `TS1309: The current file is a CommonJS module and cannot use 'await' at the top level.` The agent then modified `package.json` and reran `npx tsc --noEmit` successfully, so the scaffold default caused one avoidable edit/test cycle.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The main friction was API discovery: the agent inspected the installed package rather than relying on documentation, running `sed -n '1,240p' node_modules/mcp-use/README.md`, then reading `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, and `tools.d.ts`. It likewise had to grep the MCP client package for transport/client shapes with `rg -n "StreamableHTTP|streamable"` and `rg -n "declare class Client|class Client"` before writing lifecycle tests.
