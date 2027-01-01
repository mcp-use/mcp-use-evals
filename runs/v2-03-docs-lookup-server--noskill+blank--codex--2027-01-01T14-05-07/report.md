# mcp-use SDK agentic eval — 2027-01-01

Run `v2-03-docs-lookup-server--noskill+blank--codex--2027-01-01T14-05-07` · batch `53149020654-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m27s
- Median turns: 13
- Median tool calls: 20
- Median tokens in/out: 821626 / 6717
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The agent had API-discovery friction on a blank workspace: it first fetched npm metadata and the package README with `npm view mcp-use readme`, then inspected installed declarations using `rg -n "resource\\(|Streamable|listen\\(|http" node_modules/mcp-use/dist` and `sed -n '1,260p' node_modules/mcp-use/dist/resources.d.ts`. The README exposed the docs URL `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but the transcript does not show that URL being fetched; the implementation instead leaned on package type declarations.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The main discovery cost was learning the SDK API from installed package declarations rather than guidance: the agent ran `sed -n '1,260p' node_modules/mcp-use/dist/server.d.ts`, then grepped for `"listen\\("`, `StreamableHTTP`, resource, tool, and config types. It explicitly concluded, `"The SDK is installed and provides native typed resource templates and streamable HTTP serving"`, but reaching that point required several node_modules probes; no skill file or fetched documentation URL appears in the transcript.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent had to discover the SDK shape rather than relying on a skill or ready scaffold. It first fetched npm metadata and the package README with `npm view mcp-use readme`, which pointed to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, then inspected installed declarations using `rg -n "resource\\(" node_modules/mcp-use` and `sed -n '1,280p' node_modules/mcp-use/dist/server.d.ts`. The declarations were useful enough to reveal details such as `MCPServer.listen`, resource callbacks, and templates, but this added several exploratory calls before implementation.
