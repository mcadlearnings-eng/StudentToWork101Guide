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

## Getting started (run on your machine)

Follow these steps to clone the project and open the website locally. They work on
Windows, macOS, and Linux.

### Prerequisites
- **Node.js 20 or newer** (check with `node --version`). Download: https://nodejs.org
- **Git** (check with `git --version`).
- That's it — the server has **no npm dependencies to build or compile** (it uses only Node's built-in modules).

### 1. Get the code and switch to this branch
```sh
git clone https://github.com/mcadlearnings-eng/StudentToWork101Guide.git
cd StudentToWork101Guide
git checkout initial-import
```
> Already have the repo? Just run `git fetch` then `git checkout initial-import` (or `git pull`).

### 2. Create your local config file (`.env`)
The app reads settings from a `.env` file in the project root. Copy the template:

```sh
# macOS / Linux / Git Bash:
cp .env.example .env

# Windows PowerShell:
Copy-Item .env.example .env

# Windows Command Prompt:
copy .env.example .env
```

> `.env` is git-ignored, so your secrets stay on your machine and are never committed.

### 3. Fill in the required values in `.env`
Open `.env` in any editor and set at least these four:

```txt
API_KEY=your-openai-api-key            # only needed for live chat replies (see note below)
SESSION_SECRET=replace-with-a-long-random-string
ADMIN_EMAIL=admin@aucklanduni.ac.nz
ADMIN_PASSWORD=choose-a-strong-password   # min 8 characters
```

Generate a strong random `SESSION_SECRET` with this command (works on any OS that has Node):
```sh
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```
Copy the output and paste it after `SESSION_SECRET=`.

To explore the UI instantly without creating accounts, also make sure these are enabled:
```txt
ENABLE_ADMIN_DEMO_LOGIN=true
ENABLE_PREMIUM_DEMO_LOGIN=true
```

### 4. (Optional) Install dev tooling
```sh
npm install
```
This is **optional** — it only fetches dev tooling. The server runs fine without it.

### 5. Start the server
```sh
npm start
```
You should see: `AI Assistant demo running at http://localhost:3000`

### 6. Open the website
Open your browser and go to **http://localhost:3000**.

### 7. Log in to test the features
You do **not** need a real account to look around:

| To test as… | How |
|-------------|-----|
| **Admin** (settings, user management, knowledge files) | Sign in with the `ADMIN_EMAIL` / `ADMIN_PASSWORD` you set in `.env` |
| **Free / Premium / Admin** | Use the one-click **demo login** buttons (enabled in step 3) |

The full UI, login, plan gating, and admin panels all work **without** an OpenAI key or
Supabase. **Live chat replies are the only feature that needs a real OpenAI key** — set
`API_KEY=` in `.env` and restart (step 5) to chat with the assistant.

### Stopping and restarting
- **Stop** the server: press `Ctrl + C` in the terminal where it's running.
- **Restart** (e.g. after editing `.env`): run `npm start` again.

### Troubleshooting
- **`Error: listen EADDRINUSE ... :3000`** — port 3000 is already in use. Either stop the
  other process, or set a different port in `.env` (e.g. `PORT=3001`) and restart.
- **`API_KEY is not set on the server`** when sending a chat — add a real OpenAI key to
  `API_KEY=` in `.env` and restart.
- **Page won't load** — confirm the terminal shows `AI Assistant demo running...` and that
  you opened the same port shown there.
- **Old Node version errors** — upgrade to Node 20+ (`node --version`).

### Optional integrations
- **OpenAI**: `API_KEY` — required for assistant replies.
- **Supabase**: `PROVIDER_URL`, `PROVIDER_PUBLISHABLE_KEY` (or `PROVIDER_ANON_KEY`), and `PROVIDER_SERVICE_ROLE_KEY` — enable real registration/login, user profiles, trial-credit persistence, and PDF knowledge storage.

### Other environment variables
`ALLOWED_EMAIL_DOMAINS`, `DEFAULT_FREE_CHAT_CREDITS`, `DEMO_TRIAL_FULL_NAME`, `DEMO_TRIAL_EMAIL`,
`PORT`, `CHAT_RATE_LIMIT_PER_MINUTE`, `AUTH_RATE_LIMIT_PER_MINUTE`, `ENABLE_SETTINGS_ENV_WRITE`.
See `.env.example` for the full list.
