# AGENTS.md

- `browser.mjs` is the main probe. `probe.py` is the Python SDK probe.
- `.github/workflows/probe.yml` runs on `workflow_dispatch` only.
- Never print or commit `LK_TOKEN`.
- The repo has no tests. Check a change by running the `probe` workflow.
