# mcp-use SDK agentic eval — 2026-12-09

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-09T14-06-15` · batch `48319503372-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m27s
- Median turns: 15
- Median tool calls: 26
- Median tokens in/out: 739604 / 5279
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The main friction was API discovery: the agent first queried npm metadata/readme with `npm view mcp-use version description repository.url dist-tags --json` and `npm view mcp-use readme`, then grepped installed declarations with `rg -n "resource\\(" node_modules/mcp-use` and inspected `node_modules/mcp-use/dist/server.d.ts`. It did not visibly fetch the documentation URL; the URL only appeared inside the npm readme output as `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The agent had to discover the API shape from installed-package internals rather than a focused guide, first running `npm view mcp-use version description repository.url peerDependencies dependencies --json`, then grepping `node_modules/mcp-use/README.md` and declarations for `"MCPServer|resource|streamable|http"`, and finally inspecting `server.d.ts`, `resources.d.ts`, and `tools.d.ts`. The README quickstart it found primarily demonstrated a tool—`Replace its index.ts with a view-bound tool like this`—so resource and listener usage required declaration-file exploration.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent had SDK discovery friction and relied on npm/package internals rather than a skill file: it fetched `npm view mcp-use readme --json`, then grepped declarations with `rg -n "resourceTemplate|registerResource|listen" node_modules/mcp-use/dist/*.d.ts`. This did lead it to the relevant API documentation, including `ResourceDefinition` and `MCPServer.listen`.
