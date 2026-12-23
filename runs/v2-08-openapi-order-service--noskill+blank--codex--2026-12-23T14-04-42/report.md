# mcp-use SDK agentic eval — 2026-12-23

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-23T14-04-42` · batch `51350890307-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (2/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 2/2 |

## pass^k

pass^2: 100% (1/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

- Median duration: 2m10s
- Median turns: 18.5
- Median tool calls: 26.5
- Median tokens in/out: 853089 / 8245
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 1

- `infra.agent`: 1

## SDK path

- `mcp-use`: 2
- `unknown`: 1

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The agent spent notable time discovering API shape by grepping installed declarations rather than relying on a direct example: `rg -n "fromOpenAPI|streamable|Streamable" node_modules/mcp-use` followed by reads of `node_modules/mcp-use/dist/server.d.ts`, `openapi/types.d.ts`, and the MCP client’s `index.d.mts`. This successfully clarified listener behavior—`listen(port?: number...)` returns an actual `port` and `url`—but required several exploratory calls before implementation.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The agent had to discover the SDK API shape by inspecting installed declarations rather than using a skill or fetched docs: it ran `rg -n "fromOpenAPI|StreamableHTTP|streamable" node_modules/mcp-use` and opened `node_modules/mcp-use/dist/openapi/types.d.ts` and `dist/server.d.ts`. This inspection surfaced the non-obvious generated-tool body shape, summarized as `request bodies under a \`body\` argument`, which was later confirmed by the listed schema’s `"required":["body"]`.
