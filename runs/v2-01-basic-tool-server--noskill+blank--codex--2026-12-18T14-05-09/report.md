# mcp-use SDK agentic eval — 2026-12-18

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-18T14-05-09` · batch `50311046624-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m22s
- Median turns: 15
- Median tool calls: 20
- Median tokens in/out: 506146 / 3557
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The agent spent time discovering the API from the installed package rather than concise top-level guidance: it queried npm, then grepped `node_modules/mcp-use/README.md` and declaration files with `rg -n "streamable|http|...|MCPServer..."`. Its first README extraction attempt failed with `SyntaxError: /tmp/mcp-use-readme.json: Unexpected end of JSON input`, after which it relied on `node_modules/mcp-use/README.md`, `dist/server.d.ts`, and `dist/config.d.ts`; the declarations provided the useful transport detail, including `Serve over HTTP on Node` and port precedence.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): The agent relied on the installed package rather than a skill file or fetched docs, inspecting `node_modules/mcp-use/README.md`, `dist/server.d.ts`, and `dist/tools.d.ts` via `rg -n "streamable|http|tool\\("` and `sed`. The README quickstart provided the key pattern: `import { MCPServer } from "mcp-use"` and `export const getWeather = server.tool(`.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The main wrong turn was a runtime/module-format mismatch: `npm init -y` created `"type": "commonjs"`, while the first implementation ended with `await server.listen(port);`. Although `npx tsc --noEmit` passed, `npx tsx src/server.ts` failed with `ERROR: Top-level await is currently not supported with the "cjs" output format`. The agent then wrapped startup in `async function main()` and `void main();` (`src/server.ts`), after which execution worked. This is a notable papercut because typechecking did not expose the `tsx` runtime failure.
