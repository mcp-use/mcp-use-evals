# mcp-use SDK agentic eval — 2026-12-02

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-02T14-06-30` · batch `46898514898-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m15s
- Median turns: 11
- Median tool calls: 19
- Median tokens in/out: 549323 / 4275
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The agent first tried to inspect the SDK before dependencies existed, producing `rg: node_modules/mcp-use: IO error ... No such file or directory`; it then ran `npm install` and leaned on SDK declarations and the bundled README via `sed -n '1,150p' node_modules/mcp-use/dist/config.d.ts`, `sed -n '320,355p' node_modules/mcp-use/dist/server.d.ts`, and `sed -n '1,180p' node_modules/mcp-use/README.md`. No mcp-use skill file or external docs URL appears in the transcript.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The main wrong turn was guessing a configuration-object listener API before inspecting the installed SDK: typechecking failed with `Argument of type '{ transportType: string; httpStream: { port: number; }; }' is not assignable to parameter of type 'number'.` The agent first tried to grep the SDK before installing dependencies, hitting `node_modules/mcp-use: No such file or directory`, then ran `npm install` and leaned on `node_modules/mcp-use/dist/server.d.ts`, whose example showed `await server.listen(3000);`; it subsequently corrected the source to `await server.listen(Number(process.env.PORT ?? 3000));`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main discovery friction was that the agent tried to inspect SDK internals before dependencies existed, receiving `node_modules/mcp-use: No such file or directory`; it then had to run `npm install` before continuing. It explicitly paused editing to “`validate the actual mcp-use 2.0.4 API before editing`,” despite the scaffold already demonstrating `MCPServer`, `server.tool`, and `server.listen`.
