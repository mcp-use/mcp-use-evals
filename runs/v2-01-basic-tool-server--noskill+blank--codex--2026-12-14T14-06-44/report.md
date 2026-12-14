# mcp-use SDK agentic eval — 2026-12-14

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-14T14-06-44` · batch `49304465279-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m01s
- Median turns: 17
- Median tool calls: 22
- Median tokens in/out: 534957 / 4461
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The agent spent notable discovery time determining the SDK surface from the installed package: it first queried npm with `npm view mcp-use version description repository.url --json`, then inspected exports and declarations via `Object.keys(m).sort()`, `sed -n '1,260p' node_modules/mcp-use/dist/index.d.ts`, and `rg -n "listen\\(|streamable|http" ...`. This suggests the package’s local README/API discoverability was insufficiently direct for quickly finding `MCPServer`, `tool`, `listen`, and the `/mcp` transport behavior.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): The main time loss was dependency setup: installing pinned tooling failed with `ERESOLVE could not resolve` because Vite required `@types/node@"^20.19.0 || >=22.12.0"` while the agent requested `@types/node@22.10.2`. The agent recovered by explicitly aligning versions—`npm install -D ... @types/node@22.12.0`—but this exposes a papercut from `mcp-use` bringing in a substantial CLI/frontend dependency chain, including `@mcp-use/cli`, `vite`, `@vitejs/plugin-react`, and `@tailwindcss/vite`.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The main wrong turn was project module configuration. The first typecheck failed with `Cannot find name 'process'` and `The current file is a CommonJS module and cannot use 'await' at the top level.` Inspection showed `package.json` contained conflicting duplicate declarations—`"type": "module"` and later `"type": "commonjs"`—while `tsconfig.json` omitted Node types. The agent then corrected both files and confirmed `module { dev: 'tsx src/server.ts', typecheck: 'tsc --noEmit' }`.
