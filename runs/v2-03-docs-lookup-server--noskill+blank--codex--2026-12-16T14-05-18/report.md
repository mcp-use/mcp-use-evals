# mcp-use SDK agentic eval — 2026-12-16

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-16T14-05-18` · batch `49814760294-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m21s
- Median turns: 15
- Median tool calls: 22
- Median tokens in/out: 636389 / 5422
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The agent had API-discovery friction and relied first on npm metadata/README—`npm view mcp-use version description repository.url dist-tags --json` and `npm view mcp-use readme`—then inspected installed declarations with `rg -n "resource\\(|resources|start\\(|listen\\(|streamable|transport" node_modules/mcp-use/dist` and `sed -n '1,260p' node_modules/mcp-use/dist/server.d.ts`. One declaration-inspection command referenced a nonexistent file and exited 2: `sed: can't read node_modules/mcp-use/dist/resources.d.ts` is implied by the command’s `"exitCode":2`, although the truncated output obscures the exact diagnostic.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The agent relied on the npm README and then inspected installed declarations to discover the API shape, first running `npm view mcp-use readme --json` and later `sed -n '1,260p' node_modules/mcp-use/dist/resources.d.ts`; this suggests the package’s top-level README was not sufficient for resource/template callback details. It also grepped the SDK directly with `rg -n "resource\\(" node_modules/mcp-use` before implementing.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The main wrong turn was project module configuration: `npm init -y` created `"type": "commonjs"`, and the edited manifest temporarily contained both `"type": "module"` and `"type": "commonjs"`. That produced `TS1470: The 'import.meta' meta-property is not allowed in files which will build into CommonJS output`, `TS1309: ... cannot use 'await' at the top level`, and even `Cannot find name 'process'` despite the subsequent check showing `node-types-installed`. The agent then modified `package.json` and `tsconfig.json`, after which `npx tsc --noEmit` succeeded.
