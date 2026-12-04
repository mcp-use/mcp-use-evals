# mcp-use SDK agentic eval — 2026-12-04

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-04T14-05-16` · batch `47349912618-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m24s
- Median turns: 14
- Median tool calls: 18
- Median tokens in/out: 537058 / 5152
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The agent had SDK discovery friction and relied first on npm metadata/README (`npm view mcp-use readme --json`), then inspected installed declarations with `rg -n "resource\\(" node_modules/mcp-use...` and `sed -n '1,280p' node_modules/mcp-use/dist/server.d.ts`. This worked, but required multiple exploratory calls before implementation.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The agent had discovery friction around the SDK API: it first fetched the npm metadata/readme (`npm view mcp-use readme`) and then searched installed declarations with `rg -n "resource\\(|resources|Streamable|streamable|serve|listen" node_modules/mcp-use/dist node_modules/mcp-use`. It relied particularly on `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, and `tools.d.ts` to determine registration and listening shapes; no skill file or fetched docs URL appears in the transcript.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent had some API-discovery friction and leaned first on the npm package metadata/readme—`npm view mcp-use readme`—then grepped installed declarations with `rg -n "resource\\(" node_modules/mcp-use` and inspected `node_modules/mcp-use/dist/server.d.ts` plus `resources.d.ts` to determine registration shapes. No skill file or fetched docs URL appears in the transcript; the readme merely exposed `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`.
