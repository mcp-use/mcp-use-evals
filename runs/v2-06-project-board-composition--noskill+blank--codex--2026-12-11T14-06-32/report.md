# mcp-use SDK agentic eval — 2026-12-11

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-11T14-06-32` · batch `48798500047-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m22s
- Median turns: 14
- Median tool calls: 23
- Median tokens in/out: 615871 / 6149
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The main friction was API discovery: the agent first tried npm metadata with `npm view mcp-use readme --json`, which failed with `Unexpected end of JSON input`, and a plain `npm view mcp-use readme` then returned no content (`"output":""`). It recovered by unpacking the package—`npm pack mcp-use --pack-destination /tmp`—and inspecting bundled documentation and declarations including `/tmp/mcp-use-inspect-2132/package/README.md`, `dist/server.d.ts`, `dist/config.d.ts`, and `dist/tools.d.ts`. No skill file or fetched docs URL appears; the README only exposed the link `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The agent had some SDK discovery friction in the blank workspace. It first queried npm metadata with `npm view mcp-use version description repository.url dist-tags --json`, then inspected the installed package using `rg ... node_modules/mcp-use -g '*.d.ts' -g '*.md'` and read `node_modules/mcp-use/README.md`, `dist/server.d.ts`, `dist/tools.d.ts`, and `dist/resources.d.ts`. This indicates the package README and declaration files, rather than a skill file or fetched docs URL, supplied the needed API shape.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The agent relied heavily on installed-package inspection to discover the SDK API, first reading `node_modules/mcp-use/README.md` and then grepping declarations with `rg -n "resource\\(|resources|streamable|listen\\(|http" node_modules/mcp-use/README.md node_modules/mcp-use/dist/*.d.ts`. It further inspected `resources.d.ts`, `server.d.ts`, `tools.d.ts`, and `index.d.ts`; no skill file or external docs URL appears in the transcript.
