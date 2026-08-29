# Rythu Mithara — Auth API

FastAPI service handling mobile OTP login (via VIEWIN SMS gateway) and
JWT-based session authentication, backed by AWS RDS PostgreSQL.

## Folder structure

```
rythumithara_api/
├── run.py                     # entrypoint — uvicorn run:app --reload
├── requirements.txt
├── .env.example                # copy to .env and fill in real values
└── app/
    ├── main.py                 # FastAPI() instance, router wiring, startup/shutdown
    ├── core/
    │   ├── config.py            # all environment variables, read once
    │   ├── database.py          # asyncpg connection pool
    │   └── security.py          # JWT access tokens + opaque refresh tokens
    ├── services/
    │   ├── sms_service.py       # VIEWIN gateway call (send_otp_sms)
    │   └── otp_service.py       # OTP generate/verify, farmer + field lookups
    ├── schemas/
    │   └── auth.py               # Pydantic request/response models
    └── api/
        └── routes/
            └── auth.py           # /auth/generate-otp, /auth/verify-otp
```

## Setup

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
## Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/generate-otp` | Generates 6-digit OTP, stores it, sends via SMS gateway |
| POST | `/auth/verify-otp` | Verifies OTP, returns farmer profile + fields (existing user) or a new-user stub, plus JWT + refresh tokens |
| GET  | `/health` | Basic liveness check |

## Adding new features

- New DB tables/queries → add functions to `app/services/`
- New endpoints → new file under `app/api/routes/`, then `app.include_router(...)` in `app/main.py`
- New env vars → add to both `.env.example` and `app/core/config.py`

## Notes
- SMS text in `sms_service.py` must exactly match your DLT-approved template — any deviation gets rejected by the operator.
- Never commit `.env` — it holds the RDS password and JWT secret.
