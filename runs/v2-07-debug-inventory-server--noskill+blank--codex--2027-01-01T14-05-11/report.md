# mcp-use SDK agentic eval — 2027-01-01

Run `v2-07-debug-inventory-server--noskill+blank--codex--2027-01-01T14-05-11` · batch `53149020654-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-07-debug-inventory-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m04s
- Median turns: 11
- Median tool calls: 17
- Median tokens in/out: 458915 / 4564
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-07-debug-inventory-server` · `noskill+blank` · trial 1 — [trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t1/memo.md): The agent correctly localized the behavioral defects from explicit scaffold clues such as `// BUG: a reservation should decrease stock, not increase it.` and `// BUG: this copy is discarded after the call`, so the repair itself was straightforward.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 2 — [trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t2/memo.md): The main friction was SDK/protocol discovery rather than implementation. The agent first grepped before dependencies existed and hit `node_modules/mcp-use: No such file or directory`, then ran `npm install` and inspected SDK declarations such as `node_modules/mcp-use/dist/server.d.ts` and `node_modules/mcp-use/dist/config.d.ts`; no skill file or external docs URL was used. The SDK’s port behavior was not immediately obvious: the agent said it was checking whether the listener “explicitly honors `PORT` rather than relying on an implicit default,” while the final source simply uses `await server.listen();` (`src/server.ts`), relying on SDK environment handling.
- `v2-07-debug-inventory-server` · `noskill+blank` · trial 3 — [trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md](trials/v2-07-debug-inventory-server--noskill+blank--t3/memo.md): The clearest SDK API papercut was the `listen` signature: the agent first passed an options object and hit `Argument of type '{ port: number; }' is not assignable to parameter of type 'number'`. It recovered by grepping the installed SDK declarations—`node_modules/mcp-use/dist/server.d.ts:343: listen(port?: number | undefined, options?: ListenOptions)`—then changed the call to `await server.listen(Number(process.env.PORT ?? 3000));` (`src/server.ts:65`).
