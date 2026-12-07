# mcp-use SDK agentic eval — 2026-12-07

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-07T14-06-07` · batch `47837539287-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m13s
- Median turns: 12
- Median tool calls: 17
- Median tokens in/out: 401554 / 4329
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The main friction was API discovery: the agent first queried npm metadata and the package README with `npm view mcp-use version description repository.url dist-tags --json` and `npm view mcp-use readme`, then inspected installed declarations using `rg -n "resource\\(" node_modules/mcp-use` and `sed -n '1,280p' node_modules/mcp-use/dist/server.d.ts`. It needed additional declaration searches for startup behavior—`rg -n "listen\\(" node_modules/mcp-use/dist/server.d.ts`—rather than relying on a concise known example.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The run was successful but somewhat discovery-heavy: the agent first queried npm with `npm view mcp-use version description repository.url dist.tarball`, then searched installed package docs and declarations using `rg -n "Streamable|resource\(|tool\(|MCPServer|McpServer|http" node_modules/mcp-use/README.md node_modules/mcp-use/dist`. It specifically consulted the bundled quickstart and type definitions via `sed -n '100,180p' node_modules/mcp-use/README.md` and `sed -n '1,260p' node_modules/mcp-use/dist/server.d.ts`; no skill file or fetched docs URL appears in the transcript.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent had some API-discovery friction in the blank workspace: it first queried npm with `npm view mcp-use version description repository.url dist.tarball --json` and fetched the package README, then installed the SDK and inspected declarations via `sed -n '1,260p' node_modules/mcp-use/dist/resources.d.ts` and `node_modules/mcp-use/dist/server.d.ts` before concluding, `The SDK provides native static resources and URI templates`. This suggests the package’s shipped type declarations, rather than a skill file or directly fetched docs page, were the decisive resource.
