# Content directors: notes for Claude sessions

## Client data (standing rule)

Use sample or redacted data only. Never commit client customer data.

- Test data comes from fake files in a `samples/` folder (example.com emails, 555-01xx phone numbers).
- A real export (CRM, form responses, spreadsheets) stays outside the repo. If one is needed to debug, redact a copy first.
- `.gitignore` blocks new data files (`*.csv`, `*.xlsx`, `*.db`, `*.sqlite`, `.env*`, `exports/`, `data/raw/`). Add one with `git add -f` only after checking it holds no customer data.
