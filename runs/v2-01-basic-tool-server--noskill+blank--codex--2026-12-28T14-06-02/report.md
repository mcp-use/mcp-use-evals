# mcp-use SDK agentic eval — 2026-12-28

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-28T14-06-02` · batch `52310995252-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m23s
- Median turns: 14
- Median tool calls: 17
- Median tokens in/out: 435028 / 4963
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The agent had to discover the SDK shape from the installed package rather than a skill: it inspected `node_modules/mcp-use/README.md`, `dist/index.d.ts`, `dist/server.d.ts`, and searched for `"listen\\(|streamable|node:http|createServer"`. This revealed the useful `listen(port?: number...)` API and its documented precedence: `"the argument, PORT, config.port, then 3000"`.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): Discovery took several attempts because no skill/scaffold was available: the initial inventory returned only `"."`, after which the agent queried npm and tried to retrieve package documentation. The npm README route failed with `SyntaxError: /tmp/mcp-use-readme.json: Unexpected end of JSON input`, and the guessed GitHub raw path returned `curl: (22) The requested URL returned error: 404`.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The main wrong turn was a package configuration edit that left duplicate module declarations—`"type": "module"` and later `"type": "commonjs"`—which caused `TS1309: The current file is a CommonJS module and cannot use 'await' at the top level.` The agent inspected `package.json`, removed the conflicting setting, and the next `npx tsc --noEmit` completed successfully.
