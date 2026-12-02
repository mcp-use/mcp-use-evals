The agent relied heavily on package-local discovery rather than external docs, first querying npm with `npm view mcp-use version description repository.url`, then grepping `node_modules/mcp-use` for `"streamable|Streamable|resource|createServer|McpServer|tool\\("`, and finally reading `node_modules/mcp-use/README.md`, `dist/resources.d.ts`, and `dist/server.d.ts`. This worked, but indicates API-shape discovery friction around resources, templates, and HTTP startup.

The first typecheck failed despite `@types/node` being installed: `Cannot find name 'process'. Do you need to install type definitions for node?`, followed by confirmation that `@types/node@26.6.11` existed. The agent then modified `tsconfig.json`, suggesting the blank-project TypeScript setup required an easy-to-miss explicit Node types configuration.

A combined verification command produced a misleading failure after typechecking because the directory was not a Git repository: `warning: Not a git repository. Use --no-index to compare two paths outside a working tree`. This was avoidable scaffold friction from running `git diff --check` in the blank workspace.

The first server launch exited with code 1 and dumped minified SDK internals beginning at `node_modules/mcp-use/dist/index-node.js:92`; the agent modified `src/server.ts` before retrying successfully. The visible error output is unusually noisy and obscures the actionable cause, even though the later run reported `Project issue tracker listening at http://localhost:3100/mcp`.

Manual protocol verification also took a wrong turn: the first post-initialization resource read returned only `Invalid JSON`. Reissuing essentially the same request through a heredoc then succeeded with `"text":"0"`, pointing to shell-quoting fragility in the ad hoc curl workflow rather than server behavior.

There was also minor dependency uncertainty: `npm ls zod --depth=0` reported `└── (empty)`, prompting a separate `npm install zod` after the main SDK installation.