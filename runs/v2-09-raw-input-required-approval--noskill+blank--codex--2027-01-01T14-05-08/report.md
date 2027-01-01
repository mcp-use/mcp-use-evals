# mcp-use SDK agentic eval — 2027-01-01

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2027-01-01T14-05-08` · batch `53149020654-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-09-raw-input-required-approval | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m45s
- Median turns: 18
- Median tool calls: 37
- Median tokens in/out: 2166744 / 8625
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The main time sink was API/protocol discovery through installed package internals: the agent explicitly planned to “`verify the mcp-use helper APIs against the installed package`” and repeatedly searched `node_modules` with commands such as `rg -n "inputRequired|inputResponse|acceptedContent|streamable" node_modules/mcp-use` and inspected `node_modules/mcp-use/dist/index.d.ts`, `server.d.ts`, and `@modelcontextprotocol/server` declarations. The first search produced a large irrelevant bundled-code dump beginning at `node_modules/mcp-use/node_modules/@modelcontextprotocol/ext-apps/...`, suggesting poor discoverability from the initial grep.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The agent relied heavily on installed type declarations rather than docs or a skill file, explicitly searching `node_modules/mcp-use` for `"inputRequired|inputResponse|acceptedContent"` and reading `dist/index.d.ts`, `dist/server.d.ts`, and the upstream `@modelcontextprotocol/server` declarations.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The agent spent substantial discovery effort inspecting package internals rather than relying on straightforward documentation: it fetched the npm README containing `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, unpacked `mcp-use@2.0.4`, and grepped for `inputRequired|inputResponse|acceptedContent|inputResponses|streamable`. It then separately unpacked `@modelcontextprotocol/server@2.0.0` and searched its implementation for the same helpers, suggesting the raw multi-round API shape was not readily discoverable from the top-level package material.
