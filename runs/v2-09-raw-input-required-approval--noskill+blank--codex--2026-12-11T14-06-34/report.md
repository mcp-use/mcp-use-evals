# mcp-use SDK agentic eval — 2026-12-11

Run `v2-09-raw-input-required-approval--noskill+blank--codex--2026-12-11T14-06-34` · batch `48798500047-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 0% (0/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-09-raw-input-required-approval | noskill+blank | 0/3 |

## pass^k

pass^3: 0% (0/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

No passing trials.

## Failure breakdown

- `contract.calls`: 2
- `contract.handshake`: 1

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 1 — [trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t1/memo.md): The decisive miss was inconsistent decline wording. The explicit decline/cancel branch in `src/server.ts` returns `"Deployment was not approved."`, while the accepted response with `approve: false` returns `"Deployment was declined."`; the deterministic check expected decline-identifying text and reported `"Deployment was not approved." did not match {"type":"contains","value":"decline"}`. The agent’s own wire test reproduced the problematic result—`"text":"Deployment was not approved."`—but it concluded, without aligning the wording, that `"Declined approval returns one terminal isError: true result"`.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 2 — [trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t2/memo.md): The decisive miss was wording rather than flow behavior: the explicit decline branch returns `terminalError("Deployment was not approved.")` in `src/server.ts`, while the grader reports that this text `did not match {"type":"contains","value":"decline"}`. The separate `approve: false` branch did use `terminalError("Deployment was declined.")`, so inconsistent terminal messages caused the contract-call failure despite the manual decline check showing a single terminal result.
- `v2-09-raw-input-required-approval` · `noskill+blank` · trial 3 — [trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md](trials/v2-09-raw-input-required-approval--noskill+blank--t3/memo.md): The decisive wrong turn was pinning the server to only the future protocol revision: `src/server.ts` configures `supportedProtocolVersions: ["2026-07-28"]` and `{ legacy: "reject" }`. This directly matches the grader’s handshake error, `Unsupported protocol version: 2025-11-25`, with the server reporting `supported:["2026-07-28"]`.
