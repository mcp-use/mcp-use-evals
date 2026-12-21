# mcp-use SDK agentic eval — 2026-12-21

Run `v2-03-docs-lookup-server--noskill+blank--codex--2026-12-21T14-05-33` · batch `50817603309-1` · agent: codex/gpt-5.6-terra · judge: gpt-5.6-sol · grader 2.1.0 · sandbox docker · 3 trial(s)

## Pass rate: 100% (3/3 valid scored trials)

## Matrix

| Task | Condition | Passes/Trials |
|---|---|---|
| v2-03-docs-lookup-server | noskill+blank | 3/3 |

## pass^k

pass^3: 100% (1/1 task×condition cells all-pass, min 3 trials/cell)

## Performance (passing trials)

- Median duration: 1m51s
- Median turns: 16
- Median tool calls: 25
- Median tokens in/out: 858767 / 5445
- Total cost: - (some trials missing cost)
- Cost per success: -

## Failure breakdown

No contract failures.

Invalid trials: 0

## SDK path

- `mcp-use`: 3

## Memos

- `v2-03-docs-lookup-server` · `noskill+blank` · trial 1 — [trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t1/memo.md): The agent spent several discovery calls before implementation because the npm README did not surface the needed API details: it queried `npm view mcp-use readme`, grepped for `"resource|streamable|listen|http|serve"`, then inspected `node_modules/mcp-use/dist/server.d.ts` for `"resourceTemplate|resource<|resource\\("`. The README pointed to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but the fetched `https://mcp-use.com/prompt.md` returned unrelated Manufact onboarding instructions such as `"Install and connect Manufact first."`, so it did not help with server construction. No mcp-use skill file appears in the transcript; the useful API source was the installed declarations, including `"Register a static resource readable at definition.uri"` and `"Register a parameterized resource"`.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 2 — [trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t2/memo.md): The agent had discovery friction around the SDK API: it first queried npm with `npm view mcp-use readme --json`, then searched the installed package using `rg -n "resource\\(|resourceTemplate|Streamable|listen\\(|http" node_modules/mcp-use/dist node_modules/mcp-use/README.md`, and finally inspected declarations including `node_modules/mcp-use/dist/server.d.ts`. The README pointed to `https://docs.mcp-use.com/v2/typescript/getting-started/welcome`, but the transcript shows package inspection rather than fetching that documentation URL.
- `v2-03-docs-lookup-server` · `noskill+blank` · trial 3 — [trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md](trials/v2-03-docs-lookup-server--noskill+blank--t3/memo.md): The agent spent substantial discovery effort because it started from a blank directory (`total 8 ... . ..`). It first pulled the npm metadata/readme via `npm view mcp-use readme`, then inspected installed declarations with `rg -n "resource\\(" node_modules/mcp-use` and `sed -n '1,260p' node_modules/mcp-use/dist/resources.d.ts`; this suggests the package typings, rather than a skill file or fetched documentation URL, were the primary API reference.
