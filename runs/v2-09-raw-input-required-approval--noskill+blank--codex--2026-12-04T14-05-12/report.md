# mcp-use SDK agentic eval — 2026-12-04

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-04T14-05-12` · batch `47349912618-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 50% (1/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-09-raw-input-required-approval | noskill+blank | 1/2 |

## pass^k

pass^2: 0% (0/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

- Median duration: 1m44s
- Median turns: 22
- Median tool calls: 31
- Median tokens in/out: 1256177 / 8677
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

- `contract.calls`: 1

Invalid trials: 1

- `infra.agent`: 1

## SDK path

- `mcp-use`: 2
- `unknown`: 1

## Memos

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The agent spent substantial time discovering API shape directly in installed packages, first running `rg -n "inputRequired|inputResponse|acceptedContent|streamable|http" node_modules/mcp-use/dist` and then inspecting implementation around `function acceptedContent(responses, key, schema)`. It also searched client declarations for verification mechanics with `rg -n "InputRequiredOptions|VersionNegotiationOptions"`, suggesting the raw-helper and multi-round client workflow was not readily obvious from the public entry types alone.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The decisive papercut was generic decline wording in `src/server.ts`: both terminal branches return `"Deployment was not approved."`, rather than text explicitly containing “decline.” The agent’s verification checked only terminal behavior—`{"prompts":1,"isError":true,"content":[{"type":"text","text":"Deployment was not approved."}]}`—then concluded, `Verification passed`, so it did not assert the grader-sensitive error text.
