# mcp-use SDK agentic eval — 2026-11-30

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-11-30T14-05-30` · batch `46434849569-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m14s
- Median turns: 12
- Median tool calls: 19
- Median tokens in/out: 438322 / 5002
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The agent had to discover the SDK API from the installed package rather than a skill or fetched documentation: it read `node_modules/mcp-use/README.md`, `node_modules/mcp-use/dist/resources.d.ts`, and `node_modules/mcp-use/dist/server.d.ts`, specifically finding the built-in HTTP signature `listen(port?: number | undefined, options?: ListenOptions)`.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The agent had to discover the SDK API from package metadata and installed declarations rather than a skill file: it fetched `npm view mcp-use readme --json`, then searched `node_modules/mcp-use` with `rg -n "resource\\("` and inspected `node_modules/mcp-use/dist/server.d.ts` and `resources.d.ts`. This suggests API-shape discovery friction, although the declarations provided useful examples such as `contents: [{ uri: uri.href, mimeType: "text/plain", text: "hello" }]`.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent had to discover the SDK shape directly from the installed package, first reading `node_modules/mcp-use/README.md` and then grepping declarations with `rg -n "listen\\(|streamable|resource\\(" node_modules/mcp-use/README.md node_modules/mcp-use/dist/*.d.ts`. This led it to confirm that “`The installed SDK provides native static and templated resource registration plus a streamable-HTTP listener`”; no skill file or external docs URL was used.
