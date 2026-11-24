# New GitHub project template

The starting point for a new project: the same checks, hooks and working rules every time. Click **Use this template** on GitHub, then follow the steps below.

## What you get
- Python 3.12 with `uv`, `ruff` (lint and format), `mypy --strict` and `pytest`.
- Pre-commit hooks: lint and format, type checks, `gitleaks`, and blocks on `.env` files, anything in `private/`, and pushes to `main`.
- CI on every pull request: the same checks, all tests, and the database tests on a fresh local Supabase.
- A rules check (`docs/rules/`): every rule other code depends on names its code and its tests, or the build fails.
- A structure check: modules that must stay independent never import each other, and no folder shadows an installed package.
- Decision records in `docs/adr/`, a pull request template, and `CLAUDE.md` with the working rules for Claude Code.
- Optional `supabase/`: an append-only audit log written by trigger, an example table, and tests that fail if any table lacks the audit trigger.

## After you create a repo from it
1. Rename `new-project` in `pyproject.toml` and `supabase/config.toml`.
2. Install: `uv sync --all-groups`, then `uv run pre-commit install` (sets up the pre-commit and pre-push hooks).
3. Database: set `major_version` in `supabase/config.toml` to the hosted project's Postgres version. If there is no database, delete `supabase/`, the `database` job in `.github/workflows/ci.yml`, and rules AUD-01 and AUD-02.
4. Replace the example code (`app/money.py`, the `notes` table) and its rule APP-01 with your own.
5. Fill in the goal, stack and layout in `CLAUDE.md`, and record the stack in `docs/adr/0001-stack.md` from the template.
6. Open the first pull request. CI must be green before anything merges.

## Keeping it current
This is a snapshot of the setup used in Pantheon. Improvements are copied across by pull request; projects already created from it keep their own copy.
