# Python dependencies

**Goal:** install and pin Python packages in an isolated virtual environment using `venv` and `pip`.

This guide uses only the standard library (`venv`) and `pip`. Other tools exist; see the footnote on conda.[^conda]

## Package source

Packages come from the Python Package Index (PyPI): <https://pypi.org>

## Create a virtual environment

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

The prompt shows `(.venv)`. `python` and `pip` now refer to the environment.

Add `.venv/` to `.gitignore`. Never commit it.

VS Code: run **Python: Select Interpreter** and choose `./.venv/bin/python`.

## Install packages

```bash
python -m pip install --upgrade pip
python -m pip install requests
```

Use `python -m pip` instead of `pip` so the command always matches the active interpreter.

## Declare and pin dependencies

Choose one approach per project.

### Applications: `requirements.txt`

1. List direct dependencies with loose constraints in `requirements.in`:

   ```text
   requests>=2.31,<3
   ```

2. Install them, then record exact versions of everything installed:

   ```bash
   python -m pip install -r requirements.in
   python -m pip freeze > requirements.txt
   ```

3. Commit both files. Others install the exact versions with:

   ```bash
   python -m pip install -r requirements.txt
   ```

### Libraries and packaged projects: `pyproject.toml`

Declare direct dependencies in `pyproject.toml`:

```toml
[project]
name = "my-package"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
  "requests>=2.31,<3",
]

[project.optional-dependencies]
dev = ["pytest"]
```

Install the project in editable mode with development extras:

```bash
python -m pip install -e ".[dev]"
```

For applications built this way, still generate a pinned `requirements.txt` with `pip freeze` for reproducible installs.

## Remove a package

```bash
python -m pip uninstall requests
```

Then remove it from `requirements.in` or `pyproject.toml` and regenerate `requirements.txt`.

## Verify

```bash
which python               # .../.venv/bin/python
python -m pip list         # shows installed packages
python -m pip check        # reports no broken requirements
```

## Common mistakes

- **Installing without an active environment.** Packages go to the system Python. Activate `.venv` first.
- **`error: externally-managed-environment`.** Same cause. Create and activate a virtual environment.
- **Forgetting to update `requirements.txt`.** Teammates and CI install a different set of packages.

[^conda]: conda (with the community `conda-forge` channel, <https://conda-forge.org>) is an alternative package and
    environment manager that also installs non-Python libraries such as compilers and C libraries. It is common in
    data science. Use it only when a project already uses an `environment.yml`, and do not mix `conda install` and
    `pip install` in the same environment without care.

## Next

[R](03-r.md)
