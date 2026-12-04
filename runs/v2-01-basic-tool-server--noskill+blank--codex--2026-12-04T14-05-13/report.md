# mcp-use SDK agentic eval — 2026-12-04

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-04T14-05-13` · batch `47349912618-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m13s
- Median turns: 15
- Median tool calls: 20
- Median tokens in/out: 664661 / 3932
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The agent needed package/API discovery before implementation: it queried npm with `npm view mcp-use version description repository.url dist-tags --json` and fetched the README via `npm view mcp-use readme --json`, then inspected installed declarations using `rg -n "listen\(|streamable|Streamable|PORT|transport" node_modules/mcp-use` and `sed -n '1,260p' node_modules/mcp-use/dist/server.d.ts`. No mcp-use skill file or external docs fetch appears in the transcript; the visible resources were npm metadata/README and `node_modules` type declarations.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): The main wrong turn was accepting npm’s CommonJS scaffold—`npm init -y` created `"type": "commonjs"`—while using top-level await in `src/server.ts` (`const listener = await server.listen(port);`). This caused the first verification to fail with `TS1309: The current file is a CommonJS module and cannot use 'await' at the top level`, requiring a package.json edit before typechecking succeeded.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The agent relied on npm metadata/README discovery (`npm view mcp-use readme --json`) and then inspected installed declarations for API shape (`rg -n "class MCPServer|listen\\(|serve\\(|Streamable" node_modules/mcp-use` and `sed -n ... node_modules/mcp-use/dist/server.d.ts`). This suggests the basic server/listen API was not used confidently from package-level guidance alone.
