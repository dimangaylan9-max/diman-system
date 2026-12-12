# OSINT SYSTEM — Public Information Platform

A starter project with FastAPI, a bilingual Sorani Kurdish/Arabic web dashboard, Telegram bot,
Wikipedia public search, GDELT news search, public DNS lookup, safe URL parsing, and a basic-protected admin panel.

## Scope and safety
For lawful research using public information only. It does not search private accounts, obtain passwords,
track private people, reveal private addresses, bypass access controls, or exploit systems.
URL inspection parses the submitted URL and checks public DNS only; it never visits the destination.
Respect source terms, rate limits, and applicable laws. Verify important findings at their original sources.

## Requirements
Python 3.11+. Optional: Docker and a Telegram bot token from the official @BotFather.

## Local installation
1. Extract this ZIP and open a terminal in the `osint-system` folder.
2. Create and activate a virtual environment:
   - Windows PowerShell: `py -3.11 -m venv .venv` then `.venv\\Scripts\\Activate.ps1`
   - macOS/Linux: `python3.11 -m venv .venv` then `source .venv/bin/activate`
3. Install: `pip install -r requirements.txt`
4. Copy `.env.example` to `.env`; set a long unique `ADMIN_PASSWORD`.
5. Start: `uvicorn app.main:app --reload`
6. Open http://127.0.0.1:8000. Admin panel: http://127.0.0.1:8000/admin.

## Telegram bot
1. Create a bot using the official Telegram @BotFather.
2. Add its token to `.env` as `TELEGRAM_BOT_TOKEN`.
3. In a second terminal run: `python -m bot.main`.
4. For cloud hosting set `API_BASE_URL` to your HTTPS API URL. Do not expose a development server directly.

## Docker
Configure `.env`, then run `docker compose up --build`.
For the bot too: `docker compose --profile bot up --build`.

## API
- `GET /api/health`
- `GET /api/search?q=...` — Wikipedia public API
- `GET /api/news?q=...` — GDELT
- `GET /api/domain?domain=example.com` — public DNS
- `GET /api/url?url=https://example.com/path` — URL parsing + DNS only
- `GET /api/admin/stats` — HTTP Basic protected
- `GET /api/admin/audit` — HTTP Basic protected

This is a functional starter implementation, not a substitute for a security review before public deployment.
Use HTTPS, change secrets, restrict admin access, and maintain backups.
