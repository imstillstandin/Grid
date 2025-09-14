# grid-bot-railway
Deployable grid-bot skeleton using **CCXT** with env-driven config. Works in PAPER mode by default; flip to live at your own risk.

## Quick start (local)
```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# edit .env as needed
python bot.py
```

## Deploy on Railway
Push this repo to GitHub and connect it to Railway. Railway will build the Dockerfile and run `python bot.py`.
