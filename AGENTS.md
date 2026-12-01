# pyinventory_ynh

Also read `doc/ADMIN.md` — don't duplicate its content here.

## Derived from a vibe-template source template

This project was created from the source template `yunohost_django_package` of
[vibe-template](https://codeberg.org/jedie/vibe-template). The `[vibe_template]` table in
`pyproject.toml` is the single source of truth — it records the template repo, the template
path and the applied revisions.

An AI agent updates this project from the source template by running the `update-project`
skill from the root directory of the vibe-template git clone on this computer — the skills
live in the clone's `.vibe/skills/`, not in this project. Propose it to the user when the
template has moved on.

## What this project is

A YunoHost app package: `pyinventory_ynh` packages the Django project `pyinventory`.
`manifest.toml`, `config_panel.toml`, `tests.toml`, `scripts/`
(install/remove/upgrade/backup/restore/change_url) and `conf/` (settings, urls, wsgi, gunicorn,
nginx, systemd) install and run the Django app behind nginx/gunicorn with Postgres and Redis.
The Python package is built with setuptools + setuptools_scm (required by YunoHost packaging); on
the server, dependencies are installed hash-pinned from `conf/pylock.toml` via `uv pip sync`.

## Everyday commands

No Makefile — everything runs through the dev CLI `./dev-cli.py` (bootstraps `./.venv` with `uv` on the first call):

    ./dev-cli.py lint       # check/fix code style with ruff (config: [tool.ruff] in pyproject.toml)
    ./dev-cli.py test       # run the Django unittests
    ./dev-cli.py coverage   # run the tests and show the coverage report
    ./dev-cli.py nox        # run nox (test matrix)
    ./dev-cli.py mypy       # type checking (config: [tool.mypy] in pyproject.toml)
    ./dev-cli.py uv-audit  # vulnerability audit of the locked requirements (uv audit)
    ./dev-cli.py update     # uv lock --upgrade + uv audit + uv sync + renew conf/requirements.txt
    ./dev-cli.py install    # uv sync + pip install --no-deps -e .
    ./dev-cli.py publish    # run the tests, then build and upload to PyPI
    ./dev-cli.py local-test # build a local YunoHost test install, start the Django dev server
    ./dev-cli.py version    # print the version

`uv.lock` is the dev lock; the YunoHost install locks are `conf/pylock.toml` and `conf/requirements.txt`,
exported from `uv.lock` with `uv export`. Local dev against a simulated YunoHost install: see
`./dev-cli.py local-test` in *Everyday commands* above, plus `manage_local_test.py` (`ENV_TYPE=local`).
CI: `.github/workflows/tests.yml` (Python 3.12/3.13/3.14: uv audit + coverage) and
`.github/workflows/package_linter.yml` (YunoHost package linter).

## Rules

- On update from the source template, a file changed on both sides is overwritten with the
  template version (ADR 005). Git history and your manual commit are the safety net: commit
  local work before updating, or uncommitted changes are lost.
- After applying changes: run linter/formatter and tests (see *Everyday commands* above), then commit.
