---
name: check-python-format
description: Check and fix formatting warnings and errors in Python scripts before they are run
---

# Check Python Format

When you write or modify a Python script, use this skill to check for formatting issues before running it.

## Setup

The skill will automatically check if the virtual environment exists and create it with ruff if needed.

If `.agents/skills/check-python-format/.venv` doesn't exist, run:

```bash
cd .agents/skills/check-python-format
python3 -m venv .venv
.venv/bin/pip install ruff
```

## Steps

1. If the virtual environment doesn't exist, create it and install ruff
2. Run `.venv/bin/ruff check` on the Python file to identify linting issues
3. Run `.venv/bin/ruff format` to automatically fix formatting issues
4. Run `.venv/bin/ruff check --fix` to automatically fix linting issues
5. Report any issues that couldn't be automatically fixed

## Guidelines

- Use `.venv/bin/ruff check --fix` to automatically fix linting issues
- Use `.venv/bin/ruff format` to format the code
- If errors persist after automatic fixes, report them for manual review
- The goal is to ensure clean, standards-compliant Python code before execution

## Example commands

```bash
.venv/bin/ruff check day-1/solution-1.py
.venv/bin/ruff format day-1/solution-1.py
.venv/bin/ruff check --fix day-1/solution-1.py
```
