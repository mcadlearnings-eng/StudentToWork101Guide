# Study to Work 101 Assistant

A New Zealand–specific career-readiness AI assistant (ENGGEN731 demo). It helps university
students, recent graduates, and early-career job seekers transition from study to work with
practical, NZ-focused guidance on CVs, interviews, workplace etiquette, job-offer review, and
basic work-related financial concepts (KiwiSaver, PAYE, payslips).

It is a single-file Node.js HTTP server (no framework, Node built-ins only) with a single-page
frontend, deployable to Vercel. Chat is powered by the OpenAI Responses API; auth, user
profiles, and knowledge-file storage are backed by Supabase.

## Files
- `server.js` — Node HTTP server: auth, sessions, plans, admin APIs, knowledge retrieval, and assistant responses.
- `public/index.html` — Single-page frontend UI.
- `api/[...path].js` — Vercel serverless entrypoint (re-exports the server's `handleRequest`).
- `data/settings.json` — Demo bot config, plan feature gating, and trial settings.
- `.env.example` — Environment variable template.

## Features

### Chat assistant
- NZ-only career guidance with a detailed system prompt (CV, interview/STAR, job offers, workplace etiquette, KiwiSaver/PAYE/payslips).
- OpenAI **Responses API** (`gpt-4.1-mini` by default), with both **streaming (SSE)** and standard responses.
- **Multi-language replies**: English, Simplified Chinese, French, Spanish.
- **File attachments** in chat (up to 4 files, 6 MB each): PDF, TXT, Markdown, CSV, JSON, DOCX, and images. PDFs are header-validated.
- **Knowledge retrieval**: keyword-scored lookup over admin-uploaded knowledge files, injected as context.
- Plan-aware answers — free tier gets previews and upgrade nudges for premium-only content.

### Accounts & authentication
- **University-email-gated** registration and login (configurable allowed domains).
- Email/password auth via Supabase, with **email verification** required before sign-in.
- **Password reset** flow.
- Local **admin** account (configured via env).
- **Demo logins** (toggleable): Free trial, Premium, and Admin — no real account needed.
- **Promo codes** (e.g. `ENGGEN731` grants +5 trial chat credits).
- HMAC-signed session cookies; secure cookies in production.

### Plans, gating & trial credits
- **Free (Trial)** and **Premium** tiers, each with its own bot config and conversation starters.
- **Per-feature gating** across 19 resources (CV structure/profile/skills/experience guidance, CV checklist, sample CVs, interview & STAR guides, question bank, follow-up scripts, workplace etiquette, job-offer checklist, KiwiSaver/IRD, payslip, salary negotiation, etc.).
- **Trial chat credits** (default 10, metered per message); Premium is unlimited.

### Admin panel
- Edit the assistant's config (name, description, instructions, model, capabilities, starters) per plan.
- Manage plan features and labels, and trial settings (default credits).
- **User management**: list users, reset trial credits, upgrade/downgrade plan.
- **Knowledge files**: upload/list/delete TXT/Markdown/PDF; large PDFs upload directly to Supabase Storage via signed URLs.
- Manage the assistant service API key (when env writes are enabled).

### Security & operations
- Per-user/IP **rate limiting** for chat and auth endpoints.
- Security headers on all responses.
- Production-runtime detection (Vercel) with environment-appropriate defaults.

## Run locally

```sh
cp .env.example .env      # then edit values (see below)
npm install               # optional — runtime uses only Node built-ins
npm start                 # starts on http://localhost:3000
```

Open `http://localhost:3000`.

### Minimum configuration
Set at least the following in `.env`:

```txt
API_KEY=your-openai-api-key            # required for chat replies
SESSION_SECRET=replace-with-a-long-random-string
ADMIN_EMAIL=admin@aucklanduni.ac.nz
ADMIN_PASSWORD=replace-with-a-strong-admin-password
```

In development, `ENABLE_ADMIN_DEMO_LOGIN` and `ENABLE_PREMIUM_DEMO_LOGIN` let you sign in
instantly as Admin/Premium/Free to explore the UI. The app boots and serves the full UI
**without** an OpenAI key or Supabase — only live chat replies and Supabase-backed profile/
knowledge features require them.

### Optional integrations
- **OpenAI**: `API_KEY` — required for assistant replies.
- **Supabase**: `PROVIDER_URL`, `PROVIDER_PUBLISHABLE_KEY` (or `PROVIDER_ANON_KEY`), and `PROVIDER_SERVICE_ROLE_KEY` — enable real registration/login, user profiles, trial-credit persistence, and PDF knowledge storage.

### Other environment variables
`ALLOWED_EMAIL_DOMAINS`, `DEFAULT_FREE_CHAT_CREDITS`, `DEMO_TRIAL_FULL_NAME`, `DEMO_TRIAL_EMAIL`,
`PORT`, `CHAT_RATE_LIMIT_PER_MINUTE`, `AUTH_RATE_LIMIT_PER_MINUTE`, `ENABLE_SETTINGS_ENV_WRITE`.
See `.env.example` for the full list.
