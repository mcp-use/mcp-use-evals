# mcp-use SDK agentic eval — 2026-12-16

Run `v2-06-project-board-composition--noskill+blank--codex--2026-12-16T14-05-09` · batch `49814760294-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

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
- Median tokens in/out: 595075 / 6934
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-06-project-board-composition` · `noskill+blank` · trial 1 — [trials/v2-06-project-board-composition--noskill+blank--t1/memo.md](trials/v2-06-project-board-composition--noskill+blank--t1/memo.md): The main SDK papercut was schema-version compatibility: the first typecheck failed because root `zod@3.25.76` coexisted with SDK dependencies using `zod@4.6.7`, producing `Property 'jsonSchema' is missing` and cascading `unknown` callback parameters. The agent diagnosed this with `npm ls zod`, modified `package.json`, and only then got `npm install && npx tsc --noEmit` to pass.
- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The agent had API-discovery friction and relied on several external/package resources before implementing: npm metadata (`npm view mcp-use version description repository.url`), the package README (`npm view mcp-use readme`), and a docs-linked endpoint (`curl -fsSL https://mcp-use.com/prompt.md`). The latter was a wrong turn because its output concerned Manufact onboarding—`“Help me connect it to this AI client”`—rather than server APIs.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The main wrong turn was installing Zod 3 alongside `mcp-use@2.13.4`; `npm ls` showed `mcp-use@2.13.4` dependencies using `zod@4.6.7` while the project had `zod@3.25.76`. The first typecheck then failed repeatedly because `Property 'jsonSchema' is missing`, and callback inputs degraded to `unknown` (`Type 'unknown' is not assignable to type 'string'`). The agent diagnosed this as “`the current mcp-use release expects Zod’s newer Standard Schema JSON support`,” updated the dependency, and `npm install && npx tsc --noEmit` succeeded. This suggests a dependency/version-discovery papercut: `require('./node_modules/mcp-use/package.json').peerDependencies?.zod` returned `undefined`, so the compatible Zod requirement was not surfaced as a peer dependency.
