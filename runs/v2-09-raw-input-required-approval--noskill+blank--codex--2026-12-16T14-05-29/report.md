# mcp-use SDK agentic eval — 2026-12-16

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-16T14-05-29` · batch `49814760294-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 33% (1/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-09-raw-input-required-approval | noskill+blank | 1/3 |

## pass^k

pass^3: 0% (0/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m23s
- Median turns: 20
- Median tool calls: 30
- Median tokens in/out: 1480699 / 6952
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

- `contract.calls`: 2

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The main correctness miss was the decline message: `src/server.ts` returns `"Deployment was not approved."`, while the deterministic check required the final result to contain `"decline"`. The agent’s own verification displayed `ERROR Deployment was not approved.`, but it concluded the branch was correct because it only checked terminality: `"Declined approval returns one terminal isError: true complete result—no further input request."` A more contract-focused assertion on response text would have caught this.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The agent relied heavily on installed package internals rather than external docs or a skill file, first searching `node_modules/mcp-use` with `rg -n "inputRequired|inputResponse|acceptedContent|streamable"` and then reading `node_modules/mcp-use/dist/response-helpers.d.ts`, `server.d.ts`, `context.d.ts`, and the bundled README. It also inspected `@modelcontextprotocol/server` declarations and runtime bundles to discover the modern request envelope and constants, including `PROTOCOL_VERSION_META_KEY` and `CLIENT_CAPABILITIES_META_KEY`.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The decisive miss was the cancellation/decline wording: `src/server.ts` returns `"Deployment approval was not granted."` for any response where `response.action !== "accept"`, while only accepted `approve: false` reaches `"Deployment approval was declined."`. The grader specifically reported that `"Deployment approval was not granted." did not match {"type":"contains","value":"decline"}`. The agent’s own live decline check exposed this exact output—`"isError":true` with text `"Deployment approval was not granted."`—but it concluded only that the result was terminal: `"declined retry returns a terminal isError result"`. A more precise assertion on decline text would have caught the contract failure.
