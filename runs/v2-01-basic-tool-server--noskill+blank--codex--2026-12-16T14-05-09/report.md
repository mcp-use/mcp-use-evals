# mcp-use SDK agentic eval — 2026-12-16

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-16T14-05-09` · batch `49814760294-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 0m57s
- Median turns: 16
- Median tool calls: 16
- Median tokens in/out: 411908 / 3798
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The main wrong turn was installing Zod 3: `npm ls` showed `zod@3.25.76`, after which typechecking failed because `Property 'jsonSchema' is missing` and made handler inputs unknown (`'a' is of type 'unknown'`). The agent correctly diagnosed that “`this SDK expects the JSON-schema-capable Zod 4 interface`,” upgraded dependencies, and also added Node typings after `Cannot find name 'process'`; the next `npx tsc --noEmit` passed.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): The agent spent discovery time querying package metadata and scaffold documentation before implementation, using `npm view mcp-use ... readme` and `npm view create-mcp-use-app version readme --json`. It then relied on installed declarations to determine the server API, explicitly searching `node_modules/mcp-use` for `"class MCPServer|serve\\(|listen\\(|streamable|Streamable"` and reading `node_modules/mcp-use/dist/server.d.ts`; no skill file or fetched docs URL appears in the transcript.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The agent had to discover the current API shape rather than relying on prior knowledge: it first queried npm with `npm view mcp-use readme --json`, then inspected installed declarations using `find node_modules/mcp-use` and `sed -n '1,240p' node_modules/mcp-use/dist/server.d.ts`. That investigation established that `listen(port?: number...)` returns `{ port: number; url: string; }` and that the default MCP route is documented as `@defaultValue \`"/mcp"\``; no mcp-use skill file or fetched docs URL appears in the transcript.
