# mcp-use SDK agentic eval — 2027-01-01

Run `v2-06-project-board-composition--noskill+blank--codex--2027-01-01T14-05-12` · batch `53149020654-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (2/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-06-project-board-composition | noskill+blank | 2/2 |

## pass^k

pass^2: 100% (1/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

- Median duration: 1m29s
- Median turns: 15.5
- Median tool calls: 23.5
- Median tokens in/out: 765409 / 5913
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

- `v2-06-project-board-composition` · `noskill+blank` · trial 2 — [trials/v2-06-project-board-composition--noskill+blank--t2/memo.md](trials/v2-06-project-board-composition--noskill+blank--t2/memo.md): The main SDK papercut was schema-version compatibility: the first typecheck failed because Zod lacked the expected JSON-schema interface—`Property 'jsonSchema' is missing` and `Type 'ZodObject<...>' is not assignable to type 'StandardSchemaWithJSON'`. The agent diagnosed this as “`current mcp-use expects the newer schema interface supplied by Zod 4`,” checked package metadata with `npm view mcp-use peerDependencies dependencies --json && npm view zod version`, changed the dependency, and only then got `npx tsc --noEmit` to pass.
- `v2-06-project-board-composition` · `noskill+blank` · trial 3 — [trials/v2-06-project-board-composition--noskill+blank--t3/memo.md](trials/v2-06-project-board-composition--noskill+blank--t3/memo.md): The agent had to discover the API shape from package metadata and installed declarations rather than immediately coding: it fetched `npm view mcp-use readme` and then searched `node_modules` with `rg -n "resource\\(|class MCPServer|listen\\("`, followed by opening `node_modules/mcp-use/dist/server.d.ts`, `resources.d.ts`, and `tools.d.ts`. One inspection command lost a turn to shell quoting—`syntax error near unexpected token '('`—before being corrected.
