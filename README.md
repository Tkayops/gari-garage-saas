# Gari: garage management SaaS for Nairobi

Gari replaces paper job cards in motor garages. Every part used is logged against a job and a stock ledger, customers approve an itemised quote from their phone, and invoices carry VAT and an eTIMS reference. It is built for the disputes Nairobi garages actually face: parts that were never fitted, extra work nobody agreed to, and "is my car ready?" calls.

## Features

- **Job workflow** from check-in to paid, with the rules enforced on the server: legal status transitions only, a mechanic assigned before work starts, a manager signs off "ready", and no invoice while extra work is unapproved.
- **Customer quote approval** by a single-use link, shareable by WhatsApp. Adding a line after approval puts the job back to "needs approval".
- **Stock ledger** with atomic deductions, so counts can be audited and rebuilt.
- **M-Pesa codes** validated and unique per garage, so a code can't be reused.
- **Invoices** with 16% VAT and an eTIMS reference field.
- **Multi-tenant:** every row carries `garage_id`, and a second garage gets 404 on every foreign resource.
- **Roles:** owner, manager and mechanic. Mechanics see only their own jobs and never see prices or costs.

## Security

scrypt password hashing, JWT re-checked against the database on every request, login throttling, parameterised SQL throughout, no `innerHTML` in the UI, CSP and other security headers, request size limits, and an audit log of sensitive actions.

## Stack

Flask, SQLite (WAL), gunicorn, and a vanilla JS single-page app with no build step, so it stays light on mobile data. See [ARCHITECTURE.md](gari/ARCHITECTURE.md) for the design, the research behind it, and the known gaps.

## Run it

```bash
cd gari
pip install -r requirements.txt
export GARI_SECRET=$(python3 -c "import secrets;print(secrets.token_hex(32))")
python3 app.py                          # http://localhost:5000
```

With Docker:

```bash
docker build -t gari gari
docker run -p 8000:8000 -e GARI_SECRET=... -v gari-data:/data gari
```

Tests: `python3 -m unittest discover -s tests` (API) and `tests/run_e2e.sh` (browser, needs Playwright).

## Roadmap

Offline mode, M-Pesa Daraja STK Push, direct eTIMS submission, SMS reminders via Africa's Talking, and httpOnly cookie sessions.

## Licence

[MIT](LICENSE)
