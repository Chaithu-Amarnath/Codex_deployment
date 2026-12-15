# Repository Guidelines

## Project Structure & Module Organization

This repository is a compact FastAPI task tracker. Application code lives in `app/`: `main.py` defines HTTP routes, `schemas.py` defines Pydantic request and response models, `service.py` contains task logic, and `store.py` reads and writes JSON. Sample runtime data is in `data/tasks.json`. `README.md` documents setup and the hands-on lab. There is no test directory or separate assets directory currently.

## Build, Test, and Development Commands

Use Python 3.11 or later. From the repository root, create and activate a virtual environment, then install dependencies:

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1   # Windows PowerShell
pip install -r requirements.txt
```

Run the API locally with `uvicorn app.main:app --reload`; open `/docs` for interactive API documentation. No build step or automated test suite is configured. For manual checks, exercise `/health` and the task routes, or use FastAPI `TestClient` when adding tests.

## Coding Style & Naming Conventions

Follow the existing Python style: four-space indentation, type annotations on route and service interfaces, `snake_case` for modules, functions, and variables, and `PascalCase` for model classes. Keep HTTP concerns in `main.py`, validation in `schemas.py`, business rules in `service.py`, and file access in `store.py`. No formatter or linter is configured; keep changes consistent with nearby code.

## Testing Guidelines

There is no established test framework, test naming convention, or coverage threshold yet. When adding tests, use `pytest` and descriptive names such as `test_list_tasks_filters_by_status`; avoid changing `data/tasks.json` as a side effect of manual API checks. Verify new behavior for normal, missing-record, and invalid-input cases.

## Commit & Pull Request Guidelines

Recent commits use short, imperative descriptions, sometimes with a scope prefix (for example, `docs: align ...` or `Add ...`). Keep commits focused and summaries concise. Pull requests should explain the behavior change, list verification performed, and note any data-file changes; include reproduction steps for API changes. Link an issue when one exists.

## Data and Configuration

Task data is persisted directly to `data/tasks.json`; local API mutations can modify this tracked file. Review `git diff` after exercising write endpoints and restore unintended sample-data changes before committing. Dependencies are declared in `requirements.txt`; do not commit virtual environments or secrets.
