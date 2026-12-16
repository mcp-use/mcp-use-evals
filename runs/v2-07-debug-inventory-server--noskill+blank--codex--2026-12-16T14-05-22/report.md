# mcp-use SDK agentic eval — 2026-12-16

Run `v2-07-debug-inventory-server--noskill+blank--codex--2026-12-16T14-05-22` · batch `49814760294-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 0m56s
- Median turns: 13
- Median tool calls: 15
- Median tokens in/out: 346049 / 4059
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The main discovery detour was checking the SDK listener behavior: the first grep failed because `node_modules/mcp-use` was absent (`No such file or directory`), so the agent ran `npm install` and then searched installed declarations and bundled code for `listen()` and `resolveListenPort`. This established that `server.listen()` already honors `PORT`, via `resolveListenPort(port,this.#config.port)` and `env.PORT`, but required several tool calls despite the existing source already ending with `await server.listen();`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The agent quickly localized the behavioral defects from the scaffold, including thrown errors and incorrect state mutation: `if (available === undefined) throw new Error`, `inventory.set(sku, available + quantity)`, and `const localInventory = new Map(inventory)`.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The main detour was API discovery around `listen()`: the agent first searched before dependencies existed and hit `find: ‘node_modules/mcp-use’: No such file or directory`, then ran `npm install` and grepped package internals with `rg -n "class MCPServer|listen\\(|tool\\(" node_modules/mcp-use`. It also guessed a declaration-file path that did not exist—`node_modules/mcp-use/dist/index-node.d.ts: No such file or directory`—before listing `node_modules/mcp-use/dist` and inspecting `config.d.ts` and `listen-address.d.ts`. No skill file or external docs URL was used; the visible resources were the package README (`sed -n '95,180p' node_modules/mcp-use/README.md`) and installed declarations.
