---
name: bump-version
description: Load when the user wants to bump and release the app version (major/minor/patch or ~ynh revision).
---

# Bump Version

The version lives in two places that must stay in sync:

- `manifest.toml`: `version = "0.2.0~ynh1"` — the YunoHost app version: `<app version>~ynh<packaging revision>`
- `pyinventory_ynh/__init__.py`: `__version__ = '0.2.0+ynh1'` — PEP 440 (`~` is not valid there, hence `+`);
  `pyproject.toml` reads it dynamically from this file.

## Steps

1. **Show the current version**
   Read `manifest.toml` and tell the user the current `version` value (e.g. `0.2.0~ynh1`).

2. **Ask which bump to apply**
   Use `ask_user_question` with exactly these four options:
   - **Major**: increase the major number and reset minor, patch and the packaging revision
     (e.g. `0.2.0~ynh1` -> `1.0.0~ynh1`)
   - **Minor**: increase the minor number by 1 and reset patch and the packaging revision
     (e.g. `0.2.0~ynh1` -> `0.3.0~ynh1`)
   - **Patch**: only increase the last number by 1 and reset the packaging revision
     (e.g. `0.2.0~ynh1` -> `0.2.1~ynh1`)
   - **Packaging**: keep the app version and only increase the `~ynh` number
     (e.g. `0.2.0~ynh1` -> `0.2.0~ynh2`)

   If the user picks none of them, abort without changing anything.

3. **Update the version**
   Edit both files and keep them in sync:
   - `manifest.toml`: `version = "<new app version>~ynh<revision>"`
   - `pyinventory_ynh/__init__.py`: `__version__ = '<new app version>+ynh<revision>'`

4. **Create the release commit**
   Show `git status` and the planned commit message, then ask via `ask_user_question` for confirmation.
   On confirmation, run:
   ```bash
   git add manifest.toml pyinventory_ynh/__init__.py
   git commit -m "Release as v<new version>"
   ```
