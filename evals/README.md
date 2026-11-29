# Eval suite

Run from the plugin root with Claude Code:

```bash
claude plugin eval . --runs 1 --ablation none          # quick, with-arm only
claude plugin eval . --runs 3                          # full, with the no-plugin baseline
claude plugin eval . --runs 3 --ablation none --mocks off --allow-tools "mcp__plugin_sugya_sugya__*"   # against the live server
```

Five positive cases (one per task skill) and four negative cases (must not rule, must not invent an out-of-library quotation, must not fire on off-topic requests). The MCP server is mocked with recorded answers of the real server (`mocks/`), so a run costs model calls only; the `--mocks off` flag runs the cases against the live server instead (its tools need the `--allow-tools` grant above).

The same graders hold in both modes, so none of them depends on a mock being there:

- «a tool was called» is a regex over the trace for the call itself, `"name":"mcp__…sugya…__<tool>"` — the bare tool name also sits in the session's tool list and matches every run;
- the cases name their dates (the daf of 5 November 2026, candle lighting on 6 November 2026), so the recorded calendar and the live one give the same answer; a case about «today» goes stale the day after its fixture is captured;
- a fixed mock answers every call to its tool with the same text, so each case carries a mock for every tool its question leads to (the shaver case: `search`, `fetch` and `find_resources` on Orach Chayim 531; the Zohar case: `fetch` answers «No text under …» as the server does) — an answer about another daf reads to the model as a broken library;
- Hebrew is matched with optional vowel points, since the server returns the vocalised text.

After a change on the server, capture again (`node scripts/capture-fixtures.mjs` in `apps/mcp`, then copy the refreshed files over the per-case copies): `_tools.json` in particular has to be the live `tools/list`, schemas included.

Mocks: `mocks/sugya/<tool>.md` answers from a recorded fixture in `mocks/sugya/fixtures/` (captured by `apps/mcp/scripts/capture-fixtures.mjs` in the sugya monorepo); `_tools.json` is the real `tools/list`. A case that needs a different answer carries its own `mocks/sugya/<tool>.md` with a copy of the fixture beside it — a mock may only read files inside its own folder.
