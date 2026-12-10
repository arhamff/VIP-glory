# VIP-glory

Python web application for the VIP-glory project.

## Local setup

1. Create and activate a Python 3.11+ virtual environment.
2. Install dependencies with `pip install -r requirements.txt`.
3. Set a strong `ADMIN_PASSWORD` environment variable. See `.env.example`.
4. Start the app with `python app.py`.

Runtime state, account credentials, tokens, device records, and other local data are intentionally ignored by Git. Do not commit secrets or production data.

## Deployment

The included `render.yaml` configures the service. Set `ADMIN_PASSWORD` as a secret environment variable in the hosting provider dashboard before deploying.
