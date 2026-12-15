# Pet Care Information System

ICT305 Software Development Project 2 – Group 3

Sprint 2 release candidate draft for the Happy Paws Pet Care case study. The site lets an owner manage pets, care records and clinic appointments. It uses Python, Flask, SQLite, HTML and CSS. No clinic portal, medical advice, payments or email/SMS reminders are included.

## Scope

US-01–US-09 are the nine Must stories from A1 (30 story points). Sprint 2 adds US-06 (edit/delete care) and US-08 (edit/cancel visits). Cancelled visits stay in the visit history but are excluded from reminders. The code also supports the 'Other' care type. US-10–US-13 are lower-priority stories deferred pending stakeholder agreement. US-14 is outside the release scope. The planned release tag is `v1.0.0-rc1`; this archive is not yet a tagged or deployed release.

## Run locally

Install Python 3.12 or later. Open a terminal in the project folder.

Windows:

```powershell
py -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe app.py
```

macOS or Linux:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```

Open http://127.0.0.1:5000. Create an owner account with fictional data. The SQLite file is created in `instance/` unless `DATABASE_PATH` is set. Never commit the database or secrets.

## Tests

With the virtual environment activated:

```bash
python -m playwright install chromium
python -m pytest -v --cov=core --cov=app --cov-report=term-missing
python -m pip install pip-audit
python -m pip_audit
```

The CI workflow builds/checks Python syntax, runs the full tests and scans dependencies. A pass is not claimed until GitHub Actions runs on the actual commit. For local database tests only, use `python -m pytest tests/test_core.py -q --cov=core`.

## PythonAnywhere deployment

1. Keep the existing GitHub repository. Put the changed files in a feature branch, open a PR and ask the other student to review. Merge only after checks pass.
2. In the PythonAnywhere Bash console, go to the existing project checkout. Back up the database, then fetch and check out the reviewed commit (for staging, main; for release, the actual release tag). Install requirements using the web app's existing virtual environment.
3. In the web app's WSGI configuration, set `SECRET_KEY` to a stable, long random value, `COOKIE_SECURE` to `1`, and `DATABASE_PATH` to an absolute persistent database file path outside the Git checkout. Import `app` as `application` from the project's `app.py`. Keep debug mode off. Enable HTTPS. Do not share or commit secret values.
4. Reload the web app, open `/health` and test login, pet records, edits, cancellation and reminders using fictional data. Verify `git rev-parse HEAD` matches the release tag commit. Record the URL and CI run for the report.
5. Create `v1.0.0-rc1` only after the team has reviewed the release candidate and agreed its scope. Push the tag; check that its CI run passes, then deploy that exact tag. Give the lecturer repository access and provide test-account details privately in submission comments.

The workflow includes a deployment job for hosts supporting SSH. It is disabled unless the repository variable `ENABLE_SSH_DEPLOY` is `true`. Configure variables `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_PATH`, `DEPLOY_VENV`, `DEPLOY_WSGI` and repository secrets `DEPLOY_SSH_KEY`, `DEPLOY_KNOWN_HOSTS` with values from your own host. The project must already be cloned and its WSGI configuration set up. The job deploys the exact passing commit on main or the release tag and touches the configured WSGI file. Use only a trusted private SSH key and verified known-host entry. If the PythonAnywhere plan does not support SSH, use the manual steps above and report that deployment is manual; do not claim automatic deployment. The workflow has not been run here.

## Backup and rollback

Use SQLite's online backup API rather than copying an active database file. In a private console, set `DATABASE_PATH` and `BACKUP_PATH` to the actual database and a private backup location, then run:

```bash
python -c "import os, sqlite3; src=sqlite3.connect(os.environ['DATABASE_PATH']); dst=sqlite3.connect(os.environ['BACKUP_PATH']); src.backup(dst); dst.close(); src.close()"
```

Check a copy of the backup with SQLite `PRAGMA integrity_check` and confirm sample records. For rollback, stop writes, fetch and check out the previous known-good tag, install its requirements and reload. Restore the database backup only if needed and only after retaining a copy of the current data; restoring an earlier backup can lose later records. Test recovery on a separate database first.

## User guide

Register and sign in. Choose **Add a pet**, fill in name and species, and save. Open the pet profile to add a care record or clinic appointment. Use **Edit care** or **Edit appointment** to change details; use **Delete care** or **Cancel appointment** and confirm the action. The dashboard shows overdue and upcoming items within seven days using Sydney time. Cancelled visits are visible in history only. Sign out on shared computers. Only owner accounts are included in this draft.

## Evidence still needed

Run CI on the final commit, verify the deployed site, complete user acceptance tests with approved stakeholders, record actual peer reviews and contribution evidence, and check security, accessibility and performance on the final version. The target is core pages within two seconds under stated test conditions and WCAG 2.2 AA. Report measured results, defects and retests; do not claim compliance from an automated score alone. Test a fresh clone and restore a backup. Record the actual meeting dates and decisions. No passwords belong in the report or repository.

## AI use

ChatGPT assisted with Sprint 2 code, tests and README changes. Both students must review, understand and test the code, record their own actual contributions and disclose the assistance in the A3 AI-use statement.
