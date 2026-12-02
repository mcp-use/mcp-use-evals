# mcp-use SDK agentic eval — 2026-12-02

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-02T14-06-31` · batch `46898514898-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m34s
- Median turns: 15
- Median tool calls: 25
- Median tokens in/out: 612939 / 5605
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The main discovery cost was learning the SDK API from the installed package rather than a skill or external docs: the agent queried npm with `npm view mcp-use version description repository.url dist-tags --json`, then inspected `node_modules/mcp-use/README.md` and searched declarations using `rg -n -i 'streamable|listen|http|serve|transport' ...` and `sed -n '1,240p' node_modules/mcp-use/dist/server.d.ts`. This worked, but required several exploratory calls before implementation.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The agent spent notable time discovering the SDK API from the installed package rather than from ready-to-use documentation: it inspected `node_modules/mcp-use/README.md`, then `dist/server.d.ts`, `dist/tools.d.ts`, and searched for `listen(` via `rg -n "listen\\(" node_modules/mcp-use/dist/...`. The initial `npm view mcp-use readme --json` yielded no README content beyond package metadata, which likely prompted this deeper inspection.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The run was successful but spent noticeable effort discovering the SDK shape locally: it first queried npm with `npm view mcp-use version description repository.url dist.tarball --json`, then grepped package internals using `rg -n "streamable|Streamable|createServer|MCPServer|tool\\(" node_modules/mcp-use`, and finally inspected `node_modules/mcp-use/README.md`, `dist/server.d.ts`, and `dist/tools.d.ts`. The README quickstart provided the decisive pattern—`import { MCPServer } from "mcp-use"` and `export const getWeather = server.tool(`—while the declarations supplied the listening API via `listen(port?: number | undefined, options?: ListenOptions)`. No skill file or external docs page was used; the only docs URL surfaced as an unfetched README link, `https://mcp-use.com/docs/typescript/server/tools`.
