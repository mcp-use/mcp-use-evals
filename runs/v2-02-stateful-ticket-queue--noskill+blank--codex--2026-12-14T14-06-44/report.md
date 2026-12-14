# mcp-use SDK agentic eval — 2026-12-14

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-14T14-06-44` · batch `49304465279-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m12s
- Median turns: 14
- Median tool calls: 22
- Median tokens in/out: 462976 / 5654
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The main friction was SDK/API discovery. Fetching the npm README failed with `SyntaxError: /tmp/mcp-use-readme.json: Unexpected end of JSON input`, so the agent inspected the installed package instead: `sed -n '1,220p' node_modules/mcp-use/README.md`, `node_modules/mcp-use/dist/server.d.ts`, and `node_modules/mcp-use/dist/tools.d.ts`. It also grepped declarations for the listener shape with `rg -n "listen\\(" node_modules/mcp-use/dist/server.d.ts`. No skill file or external docs URL was used.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The main discovery cost was inspecting the installed package rather than using an external guide: the agent read `node_modules/mcp-use/README.md`, then searched declarations with `rg -n "listen\\(|httpStream|streamable|transport"` and opened `node_modules/mcp-use/dist/server.d.ts`, `config.d.ts`, and `tools.d.ts`. This paid off without implementation churn: the first recorded typecheck, `npx tsc --noEmit`, returned `exitCode:0`.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The main time loss was SDK discovery. The agent first tried npm metadata and README extraction, but `npm view mcp-use readme --json` yielded `SyntaxError: /tmp/mcp-use-readme.json: Unexpected end of JSON input`. It then ran `npm pack mcp-use --dry-run`, which only listed tarball contents, so the next attempt failed with `tar: mcp-use-2.13.3.tgz: Cannot open: No such file or directory`. It ultimately leaned on the installed package documentation and declarations via `sed -n '1,320p' node_modules/mcp-use/README.md` and searches such as `rg -n "listen\\(|securitySchemes|basePath|port" node_modules/mcp-use/dist/server.d.ts node_modules/mcp-use/dist/config.d.ts node_modules/mcp-use/dist/tools.d.ts`; the README exposed the docs URL `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but the transcript does not show it being fetched.
