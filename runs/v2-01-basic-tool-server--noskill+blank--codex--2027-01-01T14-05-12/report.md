# mcp-use SDK agentic eval — 2027-01-01

Run `v2-01-basic-tool-server--noskill+blank--codex--2027-01-01T14-05-12` · batch `53149020654-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m01s
- Median turns: 14
- Median tool calls: 19
- Median tokens in/out: 596138 / 3892
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The agent had discovery friction around the SDK API: it first fetched the npm metadata/readme with `npm view mcp-use readme`, then inspected installed declarations via `sed -n '1,240p' node_modules/mcp-use/dist/server.d.ts` and searched implementation details with `rg -n "listen\\(" node_modules/mcp-use/dist/server.d.ts node_modules/mcp-use/dist/*.js`. The npm readme did at least point to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but the transcript does not show that documentation URL being fetched.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): The agent had some API-discovery friction in the blank workspace: it first queried npm with `npm view mcp-use readme --json`, then inspected installed declarations using `rg -n "listen\\(|streamable|serve\\(|MCPServer" node_modules/mcp-use/dist` and `sed -n '1,120p' node_modules/mcp-use/dist/server.d.ts`; no skill file or fetched docs URL was used.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The agent relied first on npm metadata and the package README—`npm view mcp-use version description --json` and `npm view mcp-use readme --json`—then inspected installed declarations with `sed -n '1,240p' node_modules/mcp-use/dist/server.d.ts` and searched the listener API via `rg -n "listen\\(" node_modules/mcp-use/dist/server.d.ts`. This indicates the README alone did not provide enough immediately usable API shape, requiring several node_modules inspection calls, including `node_modules/mcp-use/dist/tools.d.ts`.
