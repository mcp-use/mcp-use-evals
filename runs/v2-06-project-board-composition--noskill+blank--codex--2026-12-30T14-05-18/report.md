# mcp-use SDK agentic eval — 2026-12-30

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-30T14-05-18` · batch `52765766565-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m36s
- Median turns: 19
- Median tool calls: 29
- Median tokens in/out: 838673 / 8196
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The agent had discovery friction around the SDK’s resource API: it first fetched the npm metadata/readme (`npm view mcp-use readme --json`), then searched installed declarations with `rg -n "resource\\(" node_modules/mcp-use/dist`, and finally inspected `node_modules/mcp-use/dist/resources.d.ts` for callback shapes. This worked, but indicates the package readme alone did not provide enough immediately usable detail for static resources and templates.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The agent had notable API-discovery friction and relied heavily on installed package internals rather than a concise SDK guide: it inspected `node_modules/mcp-use/README.md`, `dist/index.d.ts`, `dist/server.d.ts`, `dist/resources.d.ts`, and searched for `"resource\\(|Streamable|streamable|listen\\(|start\\("`. This did lead it to the crucial port-precedence documentation: `"Port precedence is the argument, PORT, config.port, then 3000"`.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The agent had notable API-discovery friction: it first fetched the npm README via `npm view mcp-use readme`, then inspected installed declarations with `rg -n "resource\\(" node_modules/mcp-use` and `sed -n '1,180p' node_modules/mcp-use/dist/resources.d.ts` to determine resource, template, and listen shapes.
