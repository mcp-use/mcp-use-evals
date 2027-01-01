The agent had some API-discovery friction in the blank workspace: it first queried npm with `npm view mcp-use readme --json`, then inspected installed declarations using `rg -n "listen\\(|streamable|serve\\(|MCPServer" node_modules/mcp-use/dist` and `sed -n '1,120p' node_modules/mcp-use/dist/server.d.ts`; no skill file or fetched docs URL was used.

The first typecheck failed even though `@types/node` had been installed, because the generated tsconfig did not expose Node globals: `Cannot find name 'process'... add 'node' to the types field in your tsconfig.` The agent modified `tsconfig.json`, after which `npx tsc --noEmit` succeeded.

A cleanup/check command assumed Git metadata in the blank directory and failed with `fatal: not a git repository (or any of the parent directories): .git`, requiring a separate inspection command.

Running the SDK created an unexpected telemetry/usage artifact, shown as `./.mcp-use/usage.json`; the agent explicitly deleted it and removed `.mcp-use`. Installation also surfaced ecosystem noise: `4 critical severity vulnerabilities` and an `esbuild@0.28.2` install-script approval warning.

Despite those papercuts, verification was direct and useful: the transcript shows `tools/call add` returning `"text":"41.75"`, and invalid input returning `Input validation error: Invalid arguments for tool add: a: Invalid input: expected number, received string`.