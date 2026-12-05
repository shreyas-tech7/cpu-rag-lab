# AGENTS.md

Every agent (Claude Code, Cowork, Codex, Hermes) reads this file before it does anything.
Confirm with this first line in your reply: "Read AGENTS.md (version <date>)."

AGENT-RULES START (version 2026-11-30)
These are stand-in rules. The agents-kit installer replaces everything between the
START and END lines with the current shared rules. Do not edit this block by hand.

1. Do not ask questions. If something is not clear, write your assumption and continue.
2. Do not stop until you have a deliverable result.
3. Use free tools and free tiers only. Do not spend money.
4. Skip any step that needs a key, a sign-in or a payment. List it under "Manual steps".
5. Never commit secrets. Keys go in .env (git ignored). List every key in .env.example.
6. Ask before you delete files, rewrite history or change anything you cannot undo.
7. Write the least code that works. Test each step before the next step.
8. Record each real choice (stack, service, data model) in DECISIONS.md.
9. Keep README.md and PROJECT_CONTEXT.md true when setup or commands change.
10. End with a plain recap: what works, what is left, Manual steps.
AGENT-RULES END

## Project notes

Put rules that are only for this project below this line. The installer keeps them.

- Read PROJECT_CONTEXT.md next, then PROGRESS.md, feature_list.json and DECISIONS.md.
- Run `./init.sh` before and after any change. It makes `.venv`, installs the project, lints, checks links and runs every test offline.
- Never type numbers into README.md or docs/DECISION_GUIDE.md. Run `cpu-rag-lab report` to write them.
- Tests run offline. `tests/conftest.py` blocks non-local sockets.
- No model bigger than a small embedding model. Runs stop over the memory limit in the config.

### Commands

| Job | Command |
| --- | --- |
| Setup, lint and test | `./init.sh` |
| Lint only | `.venv/bin/ruff check src tests scripts` and `.venv/bin/ruff format --check src tests scripts` |
| Test only | `.venv/bin/python -m pytest` |
| Build | `uv build` |
| Tiny grid (no download) | `.venv/bin/cpu-rag-lab run --config configs/tiny.json` |
| Grid progress | `.venv/bin/cpu-rag-lab status --config configs/default.json` |
| Fetch data and model | `.venv/bin/python scripts/fetch_data.py scifact models` |
| Write README tables and docs | `.venv/bin/cpu-rag-lab report` (add `--check` to verify) |

### Folder map

- `src/cpu_rag_lab/`: the package. `cli.py` is the entry point.
- `tests/`: pytest suite. It runs offline.
- `configs/`: grid configs. `models.json`: pinned models.
- `data/selfmade/`: committed docs, licenses and manifest. `data/scifact/`: downloaded, not committed.
- `results/`: `results.jsonl` (default grid) and `tiny.jsonl`.
- `docs/`: site, decision guide, study kit, build prompt and human steps.
- `scripts/`: data fetch, link check and social preview.
