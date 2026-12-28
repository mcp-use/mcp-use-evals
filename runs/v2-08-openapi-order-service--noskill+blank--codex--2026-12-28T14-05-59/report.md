# mcp-use SDK agentic eval — 2026-12-28

Run `v2-08-openapi-order-service--noskill+blank--codex--2026-12-28T14-05-59` · batch `52310995252-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-08-openapi-order-service | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 2m14s
- Median turns: 15
- Median tool calls: 23
- Median tokens in/out: 703222 / 7516
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-08-openapi-order-service` · `noskill+blank` · trial 1 — [trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t1/memo.md): The main time sink was API discovery in installed packages: the agent repeatedly searched SDK declarations and bundles with `rg -n "fromOpenAPI|Streamable|streamable|MCPServer" node_modules/mcp-use`, then inspected `node_modules/mcp-use/dist/openapi/types.d.ts`, `server.d.ts`, `config.d.ts`, `README.md`, and even `chunk-Y26DNVWA.js`. It did not use a skill file or fetch external docs; the visible resources were package-local types, README, and implementation code.
- `v2-08-openapi-order-service` · `noskill+blank` · trial 2 — [trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t2/memo.md): The agent relied heavily on installed package internals rather than a skill file or fetched docs, searching `node_modules/mcp-use` for `"fromOpenAPI|Streamable|streamable|transportType|listen\\("` and then reading `dist/server.d.ts`, `dist/openapi/index.d.ts`, and `dist/config.d.ts`. It also spent several calls investigating the MCP client/protocol shape—`rg -n "LATEST_PROTOCOL_VERSION|SUPPORTED_PROTOCOL_VERSIONS|protocolVersion"` and `find node_modules/@modelcontextprotocol/client/dist`—but ultimately wrote a custom SSE parser because `mcp-use uses streamable HTTP and emits a single JSON-RPC response as SSE` (`src/verify.ts`).
- `v2-08-openapi-order-service` · `noskill+blank` · trial 3 — [trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md](trials/v2-08-openapi-order-service--noskill+blank--t3/memo.md): The agent relied heavily on installed package internals rather than external docs or a skill file, grepping declarations and README content with `rg -n "fromOpenAPI|streamable|Streamable|HTTP" node_modules/mcp-use` and inspecting `node_modules/mcp-use/dist/server.d.ts` plus `openapi/types.d.ts`. It repeated this discovery process for lifecycle verification by searching `@modelcontextprotocol/client` for `"StreamableHTTP|Client"`, then reading `index.d.mts` to find `Client`, `listTools`, and `callTool`; this suggests the client verification path was not immediately discoverable.
