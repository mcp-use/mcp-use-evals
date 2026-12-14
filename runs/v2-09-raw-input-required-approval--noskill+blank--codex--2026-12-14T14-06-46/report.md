# mcp-use SDK agentic eval — 2026-12-14

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-14T14-06-46` · batch `49304465279-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 33% (1/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-09-raw-input-required-approval | noskill+blank | 1/3 |

## pass^k

pass^3: 0% (0/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 2m06s
- Median turns: 18
- Median tool calls: 31
- Median tokens in/out: 1540162 / 8299
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

- `contract.calls`: 2

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The main miss was decline-specific error wording: the explicit `approve: false` branch returned `"Deployment was declined."`, but an elicitation response with `action: "decline"` fell into the earlier generic branch returning `"Deployment approval was not granted."` (`src/server.ts`: `if (response.kind !== "elicit" || response.action !== "accept" || !approval)`). The grader consequently reported `final result "Deployment approval was not granted." did not match {"type":"contains","value":"decline"}`.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The decisive miss was in the explicit decline-action branch: `src/server.ts` returns `"Deployment approval was not accepted."` whenever `response.action !== "accept"`, while only accepted `{ approve: false }` reaches `"Deployment approval was declined."`. The agent observed the problematic result during verification—`"text":"Deployment approval was not accepted."`—but still concluded, `"Declined and approve: false retries return terminal isError: true results"`, overlooking that the deterministic contract expected decline-specific text.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The main time sink was API and protocol discovery through installed package internals: the agent ran `rg -n "inputRequired|inputResponse|acceptedContent|createMCP|streamable|Streamable" node_modules/mcp-use node_modules/@mcp-use` and repeatedly inspected files such as `node_modules/mcp-use/dist/server.d.ts` and `node_modules/@modelcontextprotocol/server/dist/createMcpHandler-CLhGwQTn.d.mts`. No skill file or fetched docs URL appears; the resource used was `node_modules/mcp-use/README.md` plus declaration files.
