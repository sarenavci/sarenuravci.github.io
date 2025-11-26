<!-- Auto-generated guidance for AI coding agents. Edit if repository details change. -->
# Copilot instructions for this repository

This file gives immediate, actionable context for an AI coding agent to be productive in this repository.

**Repo Snapshot:**
- **Files found:** `Untitled-1.ipynb` (root) — a Jupyter notebook with simple Python code (`import math`). No other project files (e.g., `package.json`, `_config.yml`, `README.md`) were present during analysis.

**What to do first (quick wins):**
- **Scan for site/build files:** search for `package.json`, `_config.yml`, `config.toml`, `Gemfile`, `requirements.txt`, `pyproject.toml`, `README.md` to determine the site generator or language/runtime. Use the repo root as the starting point.
- **Notebook handling:** Treat any root `.ipynb` files like `Untitled-1.ipynb` as reproducible analysis artifacts. For changes, prefer adding a `.py` module alongside the notebook when introducing reusable logic.

**If you find a `package.json`:**
- Install and build using PowerShell:
```powershell
npm install
npm run build
```
- Look for `scripts` entries to discover test and dev commands.

**If you find a Jekyll site (`_config.yml` or `Gemfile`):**
- Build locally with Bundler (if `Gemfile` exists):
```powershell
bundle install
bundle exec jekyll build
```

**If you find Python artifacts (`requirements.txt` or `.ipynb`):**
- Create/activate a venv and run tests or notebooks:
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pytest
```

**Repository conventions discovered (explicit / discoverable):**
- Notebooks are stored in the repo root (example: `Untitled-1.ipynb`). Keep outputs small and prefer saving analysis code into `.py` modules for reuse.
- No explicit CI, test, or build files were present. Before adding automation, check with the maintainer whether this repository is intended as a GitHub Pages site or a personal dump.

**How to propose changes (PR guidance):**
- Keep PRs small and descriptive. Reference the notebook cell number when changing notebooks (e.g., "Update calculation in `Untitled-1.ipynb` cell 1").
- If adding build tooling (Node, Jekyll, Python), include a brief `README.md` explaining why and how to run builds locally.

**Files to inspect when uncertain:**
- `package.json`, `_config.yml`, `config.toml`, `Gemfile`, `requirements.txt`, `pyproject.toml`, `README.md`, any `*.ipynb` files.

**When to ask the user:**
- If you need to add a build system, create CI, or reorganize notebooks into a package — ask whether this repo should remain a simple static site/notebook collection or be converted into a project with automated builds.

If any of the above items are unclear or you want the instructions tailored (for example, to prefer a specific static site generator), tell me which direction to take and I will update this file.
