# mcp-use SDK agentic eval — 2026-12-28

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2026-12-28T14-06-02` · batch `52310995252-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m44s
- Median turns: 17
- Median tool calls: 20
- Median tokens in/out: 471501 / 5211
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The agent had SDK-discovery friction: `npm view mcp-use version readme --json` returned `"readme": ""`, so it inspected the installed package directly with `sed ... node_modules/mcp-use/README.md`, `server.d.ts`, `tools.d.ts`, and `config.d.ts`. The decisive API shape came from `node_modules/mcp-use/dist/server.d.ts`, including `listen(port?: number...)` and the note `"Serve over HTTP on Node"`.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The agent had discovery friction around the SDK API and transport shape, first checking npm metadata with `npm view mcp-use version description repository.url dist-tags --json`, then inspecting `node_modules/mcp-use/README.md` and grepping declarations via `rg -n "streamable|listen\\(|http|mount" ...`. The declaration that ultimately guided implementation was `listen(port?: number | undefined, options?: ListenOptions): Promise<...>`, after which the agent concluded, `The SDK provides a native listen() method with a streamable HTTP /mcp endpoint`.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): API discovery took several steps: `npm view mcp-use readme --json` returned an empty result (`"output":""`), after which the agent grepped installed package files with `rg -n "Streamable|streamable|createMCPServer|MCPServer|tool\\(" node_modules/mcp-use/README.md node_modules/mcp-use/dist`. It then relied on `node_modules/mcp-use/README.md`, declaration files including `node_modules/mcp-use/dist/server.d.ts` and `tools.d.ts`, and the bundled skill reference `node_modules/mcp-use/node_modules/@mcp-use/cli/dist/agent-skills/openapi-to-mcp/references/testing.md`; that reference supplied the key endpoint guidance: `The server uses streamable HTTP at /mcp`.
