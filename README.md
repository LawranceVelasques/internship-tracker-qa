# Internship Tracker — QA Automation Project

A small web app for tracking internship applications, built as the **system under test** for a QA portfolio project. The focus is the testing: a written test plan, 39 documented test cases mapped to requirements, **109 automated tests** across three levels, four real bug reports (two found by exploratory testing, one flaky test), and CI on every push.

## What's tested

| Level | Tool | Tests |
|-------|------|-------|
| Unit — validation & status rules | pytest | 58 |
| API — every endpoint and error case | pytest + Flask test client | 41 |
| End-to-end — the UI in a real browser | Playwright (Chromium) | 10 |

Techniques: equivalence partitioning, boundary value analysis, state transition testing (every allowed and forbidden status change is generated from the transition table), and negative testing (malformed JSON, wrong types, unknown fields, HTML/SQL-like input).

- 📄 [Test plan](docs/TEST_PLAN.md) — scope, requirements, approach, exit criteria
- ✅ [Test cases](docs/TEST_CASES.md) — 39 cases, each linked to a requirement and its automated test
- 🐞 [Bug reports](docs/BUG_REPORTS.md) — one bug caught by the end-to-end tests, two found by exploratory testing, and one flaky test, each with cause and fix

## The app

REST API (Flask + SQLite) and a one-page UI.

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/applications?status=` | List, optionally filtered by status |
| POST | `/api/applications` | Create (409 if an open application for the same role exists) |
| GET / PATCH / DELETE | `/api/applications/<id>` | Read, update, delete |
| GET | `/api/stats` | Count per status and interview rate |

Status workflow: `Wishlist → Applied → Interview → Offer → Accepted`, with `Rejected` reachable from any open stage. `Accepted` and `Rejected` are final. A new application starts as `Wishlist` or `Applied`, and only one open application per company and position is allowed (409 Conflict otherwise).

## Run it

Run each line on its own. Text after `#` is a comment, not part of the command.

**Windows (Command Prompt)**
```bat
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m playwright install chromium
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m playwright install chromium
```

Then, with the virtual environment active (the prompt starts with `(.venv)`):

```bash
flask --app "app:create_app('tracker.db')" run    # then open http://127.0.0.1:5000
pytest                                            # all tests
pytest -m "not e2e"                               # unit + API only (no browser needed)
pytest -m e2e                                     # browser tests only
```

Open a new terminal later? Activate the environment again first (`.venv\Scripts\activate` on Windows, `source .venv/bin/activate` on macOS/Linux).

## Project structure

```
app/            the system under test (Flask API, rules, UI)
tests/          test_rules.py (unit) · api/ (API) · e2e/ (Playwright)
docs/           test plan, test cases, bug reports
.github/        CI: runs all tests and uploads JUnit reports
```
