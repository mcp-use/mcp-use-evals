# mcp-use SDK agentic eval — 2026-12-02

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-02T14-06-30` · batch `46898514898-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (2/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 2/2 |

## pass^k

pass^2: 100% (1/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

- Median duration: 1m02s
- Median turns: 12.5
- Median tool calls: 16.5
- Median tokens in/out: 273071 / 3150
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 1

- `infra.agent`: 1

## SDK path

- `mcp-use`: 2
- `unknown`: 1

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The main time loss was TypeScript module/config setup rather than the SDK API. `npm init -y` created `"type": "commonjs"`, and the first `npx tsc --noEmit` failed with `Cannot find name 'process'` and `The current file is a CommonJS module and cannot use 'await' at the top level.` The agent then modified both `package.json` and `tsconfig.json`, after which `npx tsc --noEmit` returned successfully.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The agent spent substantial discovery effort inspecting npm artifacts before implementation: it ran `npm view mcp-use version description repository.url dist-tags`, listed the tarball with `tar -tzf`, extracted `package/README.md`, and inspected declarations via `package/dist/server.d.ts`, `package/dist/index.d.ts`, and `package/dist/node-http.d.ts`. It also fetched an apparently irrelevant resource, `curl -fsSL https://mcp-use.com/prompt.md`, whose response began `I'm new to Manufact. Help me connect it to this AI client`, suggesting a misleading documentation/discovery detour rather than server API guidance.
