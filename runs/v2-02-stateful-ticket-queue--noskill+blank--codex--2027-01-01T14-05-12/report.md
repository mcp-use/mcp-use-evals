# mcp-use SDK agentic eval — 2027-01-01

Run `v2-02-stateful-ticket-queue--noskill+blank--codex--2027-01-01T14-05-12` · batch `53149020654-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-02-stateful-ticket-queue | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m19s
- Median turns: 15
- Median tool calls: 20
- Median tokens in/out: 753732 / 5769
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 1 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t1/memo.md): The agent had some SDK discovery friction: it first queried npm with `npm view mcp-use version description repository.url --json && npm view mcp-use readme --json`, then inspected installed declarations using `find node_modules/mcp-use` and `rg -n "class MCPServer|serve\(|listen\(|streamable|http"`. It ultimately relied on `node_modules/mcp-use/dist/server.d.ts`, whose documentation exposed `listen(port?: number | undefined, options?: ListenOptions)` and the returned `{ port, url }`; no skill file or fetched docs URL appears in the transcript.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 2 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t2/memo.md): The main SDK discovery path was local package inspection rather than a skill file or fetched docs: the agent read `node_modules/mcp-use/README.md`, `node_modules/mcp-use/dist/index.d.ts`, `server.d.ts`, and `config.d.ts`, then concluded that “`The installed SDK provides a native MCPServer.listen() path`.” It also spent several searches discovering the bundled MCP client API, including `rg -n "StreamableHTTP.*Transport|listTools|callTool"` and later inspecting `node_modules/@modelcontextprotocol/client/dist/extension-5PuVK59J.d.mts`.
- `v2-02-stateful-ticket-queue` · `noskill+blank` · trial 3 — [trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md](trials/v2-02-stateful-ticket-queue--noskill+blank--t3/memo.md): The main wrong turn was module configuration: the first launch failed with `Top-level await is currently not supported with the "cjs" output format`, and inspection showed `node -p "require('./package.json').type"` returning `commonjs`. The agent attributed this to `a duplicated type field in package.json` and had to modify `package.json` again before the server ran.
