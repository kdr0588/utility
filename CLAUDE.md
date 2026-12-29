# Project handoff: Utilities Automator

Read this first. It is the full context for any AI coding agent (Claude Code, T3 Code, Codex) picking up this project.

## What this is

A Python command line tool for a landlord with two rental houses ("58" and "23"). Once a month it:

1. Logs in to Enbridge Gas and Alectra Utilities for each house (Selenium + Chrome) and reads the latest bill.
2. Splits each bill between that house's tenants by a `share` (for example 0.22 = 22%), rounded to the cent.
3. Saves the month to `bills.xlsx`, one sheet per house. Re-running a month replaces its row.
4. Emails each tenant their rent plus utilities breakdown through Gmail SMTP, after a y/N prompt per tenant.

If a website login fails, the tool saves a screenshot to `debug/` and asks the user to type the amount.

## Layout

| File | Job |
| --- | --- |
| `utilities_automator/cli.py` | Entry point and the monthly steps in order |
| `utilities_automator/config.py` | Reads and validates `houses.toml` |
| `utilities_automator/scrapers.py` | Enbridge and Alectra logins (`fetch_enbridge`, `fetch_alectra`) |
| `utilities_automator/billing.py` | Split math, money rounding and formatting |
| `utilities_automator/spreadsheet.py` | Writes `bills.xlsx` |
| `utilities_automator/emailer.py` | Builds and sends the emails |
| `tests/` | pytest suite (57 tests), no network or real logins needed |

## Commands

Requires Python 3.11 or newer (the code uses `tomllib`).

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
python -m pytest
python -m utilities_automator --dry-run --manual
```

Useful flags: `--dry-run`, `--manual`, `--house 58`, `--month 2026-12`, `--no-email`, `--yes`, `--show-browser`.

## Rules

- **Never commit personal data or secrets.** `.env` (passwords), `houses.toml` (tenant names, emails, rent) and `*.xlsx` are gitignored. This repo is a **public** fork, so keep it that way. Only edit `.env.example` and `houses.example.toml` with placeholder values.
- **Never print or log passwords.**
- Use `Decimal` for money, never floats. Round each line with `billing.money()` so the email always adds up.
- Run `python -m pytest` before every commit. Add a test for any behavior change.
- Do not send real emails while testing. Use `--dry-run`, or set a tenant's email to the user's own address.

## Current status (December 2026)

- Code is complete and merged on `main`. All tests pass.
- **Not yet proven on real sites.** The scrapers were only tested against fake copies of the login pages, built from element IDs in the original 2022 script. The real Enbridge and Alectra pages have likely changed. Expect to update selectors in `scrapers.py` on the first real run, using the screenshots in `debug/` and `--show-browser`.
- **Real Gmail sending has not been tested yet.**
- **macOS ships Python 3.9**, which fails with `No module named 'tomllib'`. Install Python 3.11+ from python.org, delete `.venv`, and recreate it with the new Python (for example `/Library/Frameworks/Python.framework/Versions/3.13/bin/python3.13 -m venv .venv`).
- To back up the spreadsheet, point the `workbook` setting in `houses.toml` at a synced folder using a full path (no `~`). Keep the repo itself in a folder that does not sync.

## Next steps, in order

1. Get Python 3.11+ working on the Mac and run `python -m utilities_automator --dry-run --manual`.
2. Fill in `houses.toml` and `.env` (the user types passwords into `.env` themselves).
3. Test the real logins one house at a time: `python -m utilities_automator --house 58 --dry-run --show-browser`. Fix the scrapers as needed.
4. Send one real test email to the user's own address.
5. Later, optional: support `~` in the `workbook` path; schedule bill collection with `--no-email`.

## Working with this user

- Explain things at a Grade 10 reading level, start with a short summary, and use bullet points.
- Do not use long dash characters (em dashes). Use commas, semicolons or separate sentences.
- Be honest and practical. Say plainly what was and was not tested.
- The user is not a developer. Give Mac Terminal commands one per code block, and say what they should see.
