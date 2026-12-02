# RUNBOOK

cpu-rag-lab is a command line tool. It has no server, no database and no live URL.

## Start

1. Install Python 3.11 or newer. `uv` is optional and faster.
2. Run `./init.sh`. It makes `.venv`, installs the project, lints and runs every test offline.
3. Run `.venv/bin/cpu-rag-lab run --config configs/tiny.json` for a quick check with no download.
4. For the real grid, install the `dense` extra, run `scripts/fetch_data.py scifact models`, then `cpu-rag-lab run --config configs/default.json`.
5. Run `.venv/bin/cpu-rag-lab report` to rewrite the README tables, the decision guide and the site.

## Stop

Press Ctrl+C. The runner writes a journal, so the same command resumes. A run that was cut off goes back to pending.

## Deploy

There is nothing to deploy. A merge to `main` runs CI. `docs/index.html` opens from disk. A release is a git tag that the owner makes on GitHub.

## Roll back

1. Find the merge commit on `main`.
2. On GitHub, open the pull request and press Revert. Or run `git revert -m 1 <merge-sha>` on a new branch and open a pull request.
3. Wait for CI to pass, then merge.

## Check health

- `./init.sh` prints `init.sh: all checks passed`.
- `.venv/bin/cpu-rag-lab report --check` exits 0.
- `.venv/bin/cpu-rag-lab status --config configs/default.json` shows no failed runs.
- The CI badge on the README is green.

## Rotate a key (owner steps)

The lab uses no key today. If the answer-quality stretch is built later:

1. Make a new key in the provider dashboard.
2. Put it in your local `.env`.
3. Update the GitHub Actions secret with the same name.
4. Delete the old key in the provider dashboard.

## Common errors

| Error | Cause | Fix |
| --- | --- | --- |
| `report --check` fails in CI | Results changed but generated files did not | Run `cpu-rag-lab report` and commit the result |
| A run ends as failed with a memory error | The run went over `memory_limit_mb` | Lower the chunk size or raise the limit in the config |
| Hash mismatch in `fetch_data.py` | A download changed upstream | Do not use the file. Check the source and update the pinned hash on purpose |
| Dense runs fail with an import error | The `dense` extra is not installed | `uv pip install --python .venv/bin/python -e ".[dense]"` |
