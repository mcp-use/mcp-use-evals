# mcp-use SDK agentic eval — 2026-11-30

Run `v2-06-project-board-composition--noskill+blank--codex--2026-11-30T14-05-33` · batch `46434849569-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m55s
- Median turns: 18
- Median tool calls: 28
- Median tokens in/out: 984188 / 7474
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The agent relied heavily on installed-package inspection rather than a skill file or fetched docs: it searched `node_modules/mcp-use` with `rg -n "Streamable|streamable|resource\(|tool\("` and opened `node_modules/mcp-use/README.md`, `dist/server.d.ts`, `dist/resources.d.ts`, and `dist/config.d.ts`. It also inspected the underlying MCP package using `find node_modules/@modelcontextprotocol/server`, suggesting some discovery friction around client/transport APIs.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The main discovery cost was learning the SDK API directly from the installed package: the agent inspected `node_modules/mcp-use/README.md`, then opened `dist/server.d.ts`, `dist/resources.d.ts`, and `dist/tools.d.ts`, and grepped for `"resource\\(|listen\\(|streamable|http"`. It did not use a skill file or fetch external docs; verification likewise came from the bundled README excerpt describing `http://localhost:3000/mcp` and `npx mcp-use client`.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The agent had to discover the SDK API from package metadata and installed declarations rather than an available skill: it fetched `npm view mcp-use readme`, which pointed to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, then searched `node_modules/mcp-use` with `rg -n "resource\\(|listen\\(|Streamable|streamable|http"` and inspected `dist/server.d.ts`, `dist/resources.d.ts`, and `dist/node-http.d.ts`.
