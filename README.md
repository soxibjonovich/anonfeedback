# MedByte

Team project — see the contributors list.

A hospital platform built as several small backend services plus a React web app. Patients can find hospitals and doctors, book appointments, pay, and leave feedback. Staff and admins can manage the data.

## Demo

<!-- TODO: add a screenshot or GIF -->

The repo also contains `Presentation.pdf`, a slide deck about the project.

## Features

Taken from the services and frontend routes in the code:

- Register and log in with email and password, or with Google. Passwords are hashed with bcrypt and sessions use JWT.
- Hospital list, hospital detail pages and a hospital leaderboard sorted by rating.
- Doctor pages and appointment booking. A simple keyword-based helper in the frontend suggests a medical category from symptoms.
- Payment checkout using Stripe in demo/test mode. Payme and Uzum Bank routes exist but are not implemented.
- Feedback after an appointment: rating, tags, a text comment and optional audio. Audio is transcribed in the background by a worker that calls a speech-to-text service.
- AI chat page backed by an OpenAI-compatible LLM endpoint (the default config points at a local LM Studio server), with audio-to-text for voice messages. Chat history is not stored.
- In-app notifications and email reminders through RabbitMQ and SMTP.
- Live queue updates over a WebSocket.
- Discounts for users.
- Admin and staff pages: statistics (with export), audit log, and create/edit/delete for hospitals, doctors, categories, discounts and feedback questions.

## Tech stack

- Backend (Python 3.13, `uv`): FastAPI, SQLAlchemy + asyncpg, Alembic, PyJWT, bcrypt, `google-auth`, `aio-pika`, `aiosmtplib`, Redis, httpx, pytest.
- Infrastructure: PostgreSQL 16, Redis 7, RabbitMQ 3.13 (with the delayed-message plugin), Docker Compose.
- Frontend: React 19, TypeScript, Vite, TanStack Router and Query, Tailwind CSS v4, shadcn/ui (Base UI), react-hook-form, zod, zustand, Recharts. Managed with `bun`.

## How to run

You need Docker, Docker Compose, `uv` and `bun`.

1. Create the `.env` files that `docker-compose.yml` expects (they are gitignored). Use your own values:

```env
# backend/auth/.env
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_REDIRECT_URI=http://localhost:8004/api/v1/auth/callback
JWT_SECRET=your-random-secret

# backend/payment/.env
STRIPE_SECRET_KEY=sk_test_your-key
STRIPE_WEBHOOK_SECRET=whsec_your-secret

# backend/ai/.env  (also read by stt-worker)
LLM_BASE_URL=http://your-llm-host:1234/v1
LLM_MODEL=your-model-id
LLM_API_KEY=your-llm-key
STT_API_KEY=your-stt-key
```

2. Optional variables read by `docker-compose.yml`: `JWT_SECRET`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`, `FRONTEND_URL`, `PAYMENT_SUCCESS_URL`, `PAYMENT_CANCEL_URL`, `LLM_BASE_URL`, `LLM_MODEL`, `STT_BASE_URL`. Set `JWT_SECRET` yourself: the default in the compose file is only for development.

3. Start the backend:

```bash
make up        # docker compose up -d
make health    # check the services
make test      # pytest in each backend service (needs uv)
```

4. Start the frontend:

```bash
cd frontend
bun install
bun run dev    # http://localhost:5173, proxies /api/* to the services
```

Service ports: auth 8004, database 8005, hospitals 8006, admin 8007, feedback 8008, notifications 8009, payment 8010, ai 8011.

## Project structure

```
backend/
  auth/ user/ hospitals/ admin/ feedback/
  notifications/ payment/ ai/ stt-worker/
  database/      models + Alembic migrations; other services call it over HTTP
frontend/        React app (routes/, components/, lib/)
infra/rabbitmq/  RabbitMQ image with the delayed-message plugin
docker-compose.yml, Makefile
```

## What I learned

<!-- TODO: write 2-4 sentences in your own words -->
