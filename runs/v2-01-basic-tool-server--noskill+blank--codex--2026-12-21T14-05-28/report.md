# mcp-use SDK agentic eval — 2026-12-21

Run `v2-01-basic-tool-server--noskill+blank--codex--2026-12-21T14-05-28` · batch `50817603309-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-01-basic-tool-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m35s
- Median turns: 14
- Median tool calls: 17
- Median tokens in/out: 394274 / 3542
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-01-basic-tool-server` · `noskill+blank` · trial 1 — [trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t1/memo.md): The agent spent several calls discovering the SDK shape by inspecting installed package artifacts rather than using external docs: `sed -n '1,220p' node_modules/mcp-use/README.md` followed by `rg -n "streamable|listen|node-http|MCPServer|serve" ...` and inspection of `dist/server.d.ts`. That exploration did reveal the key API directly: `listen(port?: number ...): Promise<{ ... url: string; }>`, after which the implementation used `await server.listen(port)` in `src/server.ts`.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 2 — [trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t2/memo.md): The main time sink was API discovery rather than implementation. The agent first queried npm metadata with `npm view mcp-use version description repository.url dist-tags --json`, then inspected the installed package via `sed -n '1,200p' node_modules/mcp-use/README.md` and `rg -n "streamable|Streamable|tool\\(" node_modules/mcp-use`. It subsequently dug into declaration files including `node_modules/mcp-use/dist/server.d.ts`, `tools.d.ts`, and `config.d.ts`; the useful signature it found was `listen(port?: number | undefined, options?: ListenOptions)`. It also consulted a bundled skill despite the “noskill” variant, specifically `node_modules/mcp-use/node_modules/@mcp-use/cli/dist/agent-skills/openapi-to-mcp/SKILL.md`; no external docs URL was fetched.
- `v2-01-basic-tool-server` · `noskill+blank` · trial 3 — [trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md](trials/v2-01-basic-tool-server--noskill+blank--t3/memo.md): The agent needed package/API discovery before implementation: it fetched the npm README with `npm view mcp-use readme --json`, then inspected installed declarations via `sed -n '1,240p' node_modules/mcp-use/dist/index.d.ts` and searched for the listener signature with `rg -n "listen\\(" node_modules/mcp-use/dist/server.d.ts`. This successfully established that `listen(port?: number...)` was available, but indicates the API shape was not obvious from the initial package metadata.
