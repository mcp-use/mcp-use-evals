# mcp-use SDK agentic eval — 2026-12-02

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-02T14-06-26` · batch `46898514898-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (2/2 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 2/2 |

## pass^k

pass^2: 100% (1/1 task×condition cells all-pass, min 2 trials/cell)

## Performance (passing trials)

- Median duration: 1m52s
- Median turns: 22.5
- Median tool calls: 26.5
- Median tokens in/out: 942912 / 8388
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

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The main cost was API discovery through installed package internals rather than concise documentation: the agent repeatedly searched declarations and bundled implementation with `rg -n "fromOpenAPI|streamable|StreamableHTTP|listen\\(" node_modules/mcp-use`, inspected `node_modules/mcp-use/dist/openapi/types.d.ts`, `server.d.ts`, and even searched the minified `chunk-Y26DNVWA.js` for `"requestBody|baseUrl"`. This was necessary to establish the generated request-body shape: `The installed SDK confirms ... the request-body input under \`body\``. It similarly inspected `@modelcontextprotocol/client/dist/index.d.mts` for `Client`, `listTools`, `callTool`, and `StreamableHTTPClientTransport` before writing verification. No skill file or fetched docs URL appears; the resources used were `node_modules` declarations, implementation bundles, package metadata, and `node_modules/mcp-use/README.md`.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The agent relied heavily on installed-package inspection rather than external docs, first running `rg -n "fromOpenAPI|streamable|Streamable" node_modules/mcp-use` and reading `node_modules/mcp-use/dist/server.d.ts`, `dist/openapi/types.d.ts`, and `README.md`. It later inspected the minified implementation with `rg -n "registerOpenAPITools|requestBody|operationId" node_modules/mcp-use/dist/chunk-Y26DNVWA.js`, apparently to confirm generated request-body binding behavior. It also grepped `@modelcontextprotocol/client` declarations for `StreamableHTTP` and `Client` to construct lifecycle verification.
