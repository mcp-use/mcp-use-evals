# mcp-use SDK agentic eval — 2026-12-09

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-09T14-06-16` · batch `48319503372-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 0m55s
- Median turns: 15
- Median tool calls: 18
- Median tokens in/out: 473397 / 3519
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The main friction was API discovery: the agent first pulled the package README with `npm view mcp-use readme --json`, which pointed to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, then inspected installed declarations using `rg -n "class MCPServer|listen\\(|fetch\\(" node_modules/mcp-use/dist -g '*.d.ts'` and `sed -n '1,130p' node_modules/mcp-use/dist/server.d.ts`. No mcp-use skill file appears in the transcript.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): The agent had to discover the SDK shape from package metadata and installed declarations rather than using a skill file: it queried `npm view mcp-use readme --json`, then searched `node_modules` with `rg -n "class MCPServer|listen\(|streamable|serve"` and inspected `node_modules/mcp-use/dist/server.d.ts` plus `tools.d.ts`. This worked, but indicates API-discovery friction in a blank scaffold; the README output exposed a docs link (`https://docs.mcp-use.com/v2/typescript/getting-started/welcome`), but the transcript does not show that URL being fetched.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The agent had discovery friction around the SDK’s server API: it first fetched the npm README with `npm view mcp-use readme --json`, then searched installed sources using `rg -n "listen\\(|streamable|http|serve" node_modules/mcp-use/dist`, and finally inspected declarations including `node_modules/mcp-use/dist/server.d.ts`. The useful API shape was found in declarations showing `listen(port?: number | undefined, options?: ListenOptions)` rather than directly from the README.
