# VirtualSim API

FastAPI health service and Supabase project configuration for VirtualSim. The
FastAPI service exposes `GET /health` and does not connect directly to Supabase.
Authentication/company records use Supabase Auth and RLS-protected Postgres;
platform administration uses the migrations and `supabase/functions/admin-invite`
Edge Function.

Run locally with:

```sh
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn src.api.main:app --reload --env-file .env
```

Copy `.env.example` to `.env` to configure allowed frontend origins. The FastAPI
service does not need a service-role key. Deploy the admin invitation function
separately with Supabase CLI and configure its secret values from
`supabase/functions/.env.example`; never commit populated secret files. Apply
the migrations in order before using the admin UI. The root
`API_REQUIREMENTS.md` documents the endpoint and setup details.
# Virtualso
