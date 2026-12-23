# mcp-use SDK agentic eval — 2026-12-23

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-23T14-04-23` · batch `51350890307-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m55s
- Median turns: 16
- Median tool calls: 26
- Median tokens in/out: 619185 / 6750
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The agent had discovery friction because the registry README fetch produced no usable content: after `npm view mcp-use readme --json`, the result was empty, so it installed the package and inspected local SDK files via `find node_modules/mcp-use...`, `sed ... node_modules/mcp-use/README.md`, and declarations including `dist/server.d.ts`, `dist/resources.d.ts`, and `dist/tools.d.ts`. No skill file or external docs URL was used; the transcript begins with `find .. -name AGENTS.md -print` returning nothing.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): Discovery was somewhat costly: the npm README lookup failed with `SyntaxError: /tmp/mcp-use-readme.json: Unexpected end of JSON input`, and `npm view mcp-use readme` returned no content. The agent therefore leaned heavily on installed package internals, inspecting `node_modules/mcp-use/README.md`, `dist/server.d.ts`, `dist/resources.d.ts`, and later grepping implementation code with `rg -n -C 3 'Invalid JSON' node_modules/mcp-use node_modules/@modelcontextprotocol`.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The main discovery friction was documentation access: the initial npm README attempt failed with `SyntaxError: /tmp/mcp-use-readme.json: Unexpected end of JSON input`. The agent recovered by inspecting the installed package directly, including `node_modules/mcp-use/README.md`, `node_modules/mcp-use/dist/index.d.ts`, `node_modules/mcp-use/dist/server.d.ts`, and searches for `"resource\\(|resources|listen\\("`, so node_modules declarations were the primary API-shape resource.
