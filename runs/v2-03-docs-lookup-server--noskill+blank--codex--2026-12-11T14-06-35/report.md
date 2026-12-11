# mcp-use SDK agentic eval — 2026-12-11

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-11T14-06-35` · batch `48798500047-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m48s
- Median turns: 19
- Median tool calls: 30
- Median tokens in/out: 894614 / 7053
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The agent relied heavily on installed-package inspection after `npm view mcp-use readme --json` returned an empty `"output":""`; it then read `node_modules/mcp-use/README.md`, `dist/server.d.ts`, `dist/resources.d.ts`, and `dist/tools.d.ts`, and grepped for `"listen\\(|resourceTemplate\\("` to discover the API shape.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The main time sink was SDK discovery. The agent first queried npm metadata with `npm view mcp-use version description repository.url --json`, then tried to retrieve the README via `npm view mcp-use readme --json`; that failed with `SyntaxError: /tmp/mcp-use-readme.json: Unexpected end of JSON input`. It recovered by downloading and unpacking the package—`npm pack mcp-use@2.13.2`—then inspecting the bundled `README.md` and declaration files, including `/tmp/mcp-use-inspect-213/package/dist/server.d.ts`, `config.d.ts`, `tools.d.ts`, and `resources.d.ts`. This suggests the package’s readily accessible API guidance was not discoverable through the initial npm route, requiring tarball and type-definition inspection. No skill file or fetched documentation URL appears in the transcript; the only docs lead surfaced inside the unpacked README as `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent relied heavily on package introspection rather than a skill file or fetched docs: it ran `npm view mcp-use version description repository.url`, opened `node_modules/mcp-use/README.md`, and inspected declarations including `dist/server.d.ts`, `dist/resources.d.ts`, and `dist/tools.d.ts`. This discovery work helped establish that “`The SDK supports stateless streamable HTTP directly`,” but consumed several calls before implementation.
