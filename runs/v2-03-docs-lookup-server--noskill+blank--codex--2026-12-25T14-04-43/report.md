# mcp-use SDK agentic eval — 2026-12-25

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-25T14-04-43` · batch `51796640328-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m47s
- Median turns: 19
- Median tool calls: 25
- Median tokens in/out: 689835 / 6074
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The agent had to discover the SDK API from the installed package rather than a skill or external docs: it inspected `node_modules/mcp-use/README.md`, `dist/index.d.ts`, `dist/server.d.ts`, `dist/resources.d.ts`, and `dist/tools.d.ts` via commands such as `sed -n '1,300p' node_modules/mcp-use/dist/server.d.ts` and `rg -n "resource\\(|listen|streamable|http"`. It also queried npm first with `npm view mcp-use version description repository.url` and `npm view mcp-use readme --json`, but the shown output contained only package metadata, so the local declarations appear to have provided the useful API shape.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The main time sink was API discovery: the npm README attempt failed with `SyntaxError: /tmp/mcp-use-readme.json: Unexpected end of JSON input`, so the agent inspected installed declarations such as `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, and `tools.d.ts`. It also grepped package internals for signatures including `resource(` and `StreamableHTTPClientTransport`, rather than using a skill file or fetched docs URL.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The main time sink was dependency compatibility. Installing `@types/node@22.10.2` failed because Vite required `@types/node@"^20.19.0 || >=22.12.0"`, so the agent retried with `@types/node@22.12.0`. Schema compatibility then required two more iterations: Zod 3 produced `Property 'jsonSchema' is missing`, and upgrading to `zod@4.1.12` produced the same error before `zod@4.6.7` finally typechecked. The package’s dependency/API expectations were therefore not obvious from the initial install or typings.
