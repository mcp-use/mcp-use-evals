# mcp-use SDK agentic eval — 2026-12-18

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-18T14-05-03` · batch `50311046624-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m58s
- Median turns: 14
- Median tool calls: 20
- Median tokens in/out: 542370 / 5381
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The main wrong turn was module configuration. `npm init -y` created `"type": "commonjs"`, and the edited `package.json` temporarily contained both `"type": "module"` and a later `"type": "commonjs"`. That produced `TS1470: The 'import.meta' meta-property is not allowed in files which will build into CommonJS output` and `TS1309: The current file is a CommonJS module and cannot use 'await' at the top level`, requiring another package edit before typechecking passed.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The agent had some API-discovery friction: the npm metadata/readme query produced only package metadata such as `"version": "2.13.4"`, so it then inspected installed SDK files with `find node_modules/mcp-use` and grepped declarations using `rg -n "resource\\(|listen\\(|streamable|node-http|MCPServer"`. It relied specifically on `node_modules/mcp-use/README.md` and declaration files including `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, and `tools.d.ts`; no skill file or fetched docs URL appears in the transcript.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent had notable API-discovery friction, inspecting the installed package repeatedly rather than relying on a concise guide: `sed -n '1,240p' node_modules/mcp-use/README.md`, then `sed -n '1,300p' node_modules/mcp-use/dist/server.d.ts`, followed by searches for `resource(`, `listen(`, and `StreamableHTTP`. It also queried npm metadata first with `npm view mcp-use version description dist-tags --json`, indicating package/version discovery was part of the setup.
