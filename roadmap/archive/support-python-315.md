+++
id = "support-python-315"
title = "Test on Python 3.15 in CI"
filed = 2026-10-09
gate = "CPython 3.15.0 final is released and installable through uv"
closed = 2026-12-02
outcome = "shipped"
shipped_as = "add-python-315-ci-legs"

[refs]
files = [".github/workflows/check.yml", ".github/workflows/deliver.yml"]
+++

CI tests only Python 3.14: `code_check` runs a GIL-enabled `3.14` leg and a
free-threaded `3.14t` leg, and `install_smoke_test` and `deliver.yml` run on
`3.14` alone. `requires-python = ">=3.14"` already admits 3.15, so once 3.15 is
released, snakestream claims to support an interpreter it has never been tested
on. Most at risk is the free-threaded build. Real CPU parallelism under
`.parallel()` depends on it (PEP 779), and the fork/join executor's thread
dispatch is exactly the code a change to the free-threaded runtime could break.

Done looks like:

- `code_check` gains `3.15` and `3.15t` legs next to the 3.14 pair, and both
  pass `uv run pytest` and the ruff checks.
- The single-leg steps are placed deliberately. `ty`, `pip-audit` and the
  coverage gate run on one GIL-enabled leg, and `CLAUDE.md` says the coverage
  gate runs on the newest interpreter, which suggests moving them to `3.15`.
  `CLAUDE.md`'s description of the CI legs is updated to match.
- `install_smoke_test` and `deliver.yml` either move to `3.15` or test both
  versions, with the choice recorded here when the item closes.

Out of scope: raising `requires-python` or ruff's `target-version`. Either one
drops 3.14, which is a separate decision, like the earlier floor sequence
(`python-floor-sequence` in `done.md`).

Outcome (2026-12-02): the gate is met. The `add-python-315-ci-legs` legs
landed on 2026-10-09 against a release candidate, and CI run 46860465980
resolved both `3.15` and `3.15t` to CPython **3.15.2 final** through setup-uv,
with all four `code_check` legs and both smoke-test legs green. `ty`, pip-audit
and the coverage gate moved to the `3.15` leg. `install_smoke_test` and
`deliver.yml` test **both** versions (`["3.14", "3.15"]`) rather than moving to
3.15, since the supported set is both, and neither gets a free-threaded leg: the
distribution is a pure-Python, dependency-free wheel, so that leg would install a
byte-identical artifact (`install-smoke-test` spec).
