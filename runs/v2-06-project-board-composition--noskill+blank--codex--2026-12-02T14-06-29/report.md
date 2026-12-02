# mcp-use SDK agentic eval — 2026-12-02

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-02T14-06-29` · batch `46898514898-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m37s
- Median turns: 13
- Median tool calls: 19
- Median tokens in/out: 480362 / 6756
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The agent relied heavily on package-local discovery rather than external docs, first querying npm with `npm view mcp-use version description repository.url`, then grepping `node_modules/mcp-use` for `"streamable|Streamable|resource|createServer|McpServer|tool\\("`, and finally reading `node_modules/mcp-use/README.md`, `dist/resources.d.ts`, and `dist/server.d.ts`. This worked, but indicates API-shape discovery friction around resources, templates, and HTTP startup.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The agent had some API-discovery friction because the initial package metadata/readme query yielded little beyond `"version": "2.12.10"` and the package description, so it inspected installed SDK internals directly: `sed -n '1,260p' node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, and `node-http.d.ts`, then grepped for `"listen\\(|resourceTemplate|resource\\("`. No mcp-use skill file or fetched docs URL appears in the transcript; the concrete resources used were `node_modules/mcp-use/README.md` and its declaration files.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The agent had some SDK discovery friction and relied on package internals rather than a focused guide: it ran `npm view mcp-use readme --json`, then searched `node_modules/mcp-use/README.md` and `node_modules/mcp-use/dist` for `"Streamable|streamable|resource|McpServer|create.*Server|http"`, followed by direct inspection of `server.d.ts`, `resources.d.ts`, and `node-http.d.ts`. Dependency setup also churned unnecessarily: it first installed `mcp-use@2.12.10 zod@3`, then shortly afterward replaced that with `npm install zod@4`, without a visible compiler error explaining the required version change.
