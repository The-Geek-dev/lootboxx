# LootBoxx

**A Nigerian real-money gaming and rewards web app: play skill, arcade and casino-style mini-games, earn points, refer friends and cash out in Naira.**

![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-Radix-000000)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Edge%20Functions-3FCF8E?logo=supabase&logoColor=white)
![Deno](https://img.shields.io/badge/Edge_Functions-Deno-000000?logo=deno&logoColor=white)

> **Responsible gaming.** LootBoxx involves real money. It is for people aged **18 and over** only, and the app asks every visitor to confirm their age before entering. Play for fun, set yourself a budget, never chase losses, and take a break if gaming stops being enjoyable.

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [How it works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Known limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## Overview

LootBoxx is a single-page web app for Nigerian players. Users sign up, activate their account with a deposit, play short games for Naira prizes or points, and request withdrawals to a Nigerian bank account. An admin area lets the operator review withdrawals, tune game payouts live, manage ads and answer support chats.

The frontend is a Vite + React + TypeScript app styled with Tailwind CSS and shadcn/ui. The backend is [Supabase](https://supabase.com): Postgres with Row Level Security for data, Supabase Auth for accounts, and Deno edge functions for payments, email, push notifications, AI features and admin operations.

## Features

**Games**
- 35 reusable game engines in `src/components/engines` (slots, wheel, crash, plinko, mines, dice, keno, roulette, blackjack, baccarat, sic bo, scratch cards, quick maths, memory match, reaction, penalty shootout and more), driven by a game catalogue in `src/config/gamesData.ts` and one dynamic route, `/games/play/:gameId`
- Dedicated pages for Spin the Wheel, Lucky Slots, Trivia Quiz and Raffle Draw
- Central payout configuration in `src/config/payouts.ts` (amounts in Naira) that admins can override live from the Payout Tuner; overrides are stored in Supabase and loaded when the app starts
- Per-game payout caps, daily win tracking, XP/lives and a progressive jackpot

**Wallet and payments**
- Deposits through Flutterwave (card, bank transfer, USSD) with server-side verification and a webhook
- Paystack initialize/verify edge functions are also included
- Withdrawal requests to a Nigerian bank account, reviewed by an admin, with processing and success pages
- Transaction history
- Account activation gate before cash play

**Engagement**
- Points system, ad-reward page and referral programme
- Prediction markets generated from current news (AI-assisted) and resolved automatically, staked with points or cash
- Influencer earnings page
- In-app notifications, web push notifications (VAPID) and transactional/nudge emails with one-click unsubscribe
- Live chat widget with AI-drafted replies and an admin chat panel

**Account and security**
- Email/password auth via Supabase Auth, with password reset
- Optional two-factor authentication with emailed one-time codes (rate limited)
- 18+ age confirmation on first visit
- Role-based admin access, checked server-side in the `admin-api` edge function

**Admin**
- Admin dashboard (users, withdrawals, email logs, manual receipts, chat), payout tuner and ad settings

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 18, TypeScript 5, Vite 5 (SWC), React Router 6, TanStack Query 5 |
| UI | Tailwind CSS 3, shadcn/ui (Radix primitives), Framer Motion, Recharts, Lucide icons, Lottie |
| Forms and validation | React Hook Form, Zod |
| Backend | Supabase Postgres (RLS), Supabase Auth, Supabase Storage, pg_cron |
| Server functions | Supabase Edge Functions (Deno) |
| Payments | Flutterwave, Paystack |
| Email and messaging | Resend (OTP codes), Lovable email API (queued transactional email), Web Push |
| AI | Lovable AI gateway (chat replies, prediction markets, receipt checks), Brave Search and Firecrawl (news for predictions), ElevenLabs (voiceover helper) |
| Testing | Vitest, Testing Library, jsdom |
| Video (optional) | Remotion (tutorial video in `remotion/`) |

## How it works

```
Browser (React SPA)
   │  supabase-js (publishable key + user JWT)
   ▼
Supabase ──► Postgres tables protected by RLS (wallets, game_results, deposits, withdrawals, ...)
   │
   └──► Edge Functions (Deno)
          ├─ payments:      flutterwave-initialize / -verify / -webhook, paystack-initialize / -verify
          ├─ auth helpers:  send-otp, verify-otp
          ├─ email:         send-transactional-email, process-email-queue (pg_cron), unsubscribe/suppression handlers
          ├─ notifications: send-push, promo-push-blast, daily-engagement-nudge, notify-withdrawal-eligibility, weekly-bonus
          ├─ AI:            chat-ai-reply, predictions-generator, predictions-resolver, verify-receipt
          └─ admin/API:     admin-api, generate-api-key, trading-bot-api
```

1. The SPA talks to Supabase directly with the publishable key; Row Level Security decides what each signed-in user can read and write.
2. Anything that needs a secret (payment provider keys, the service-role key, email and AI keys) runs in an edge function.
3. Game outcomes and payouts follow `src/config/payouts.ts`, patched at runtime with admin overrides from the `payout_overrides` table.
4. Database schema changes live in `supabase/migrations`.

## Prerequisites

- **Node.js 20.19+ or 22.12+** and npm. No version is pinned in the repo; Vitest 4 needs at least this. Bun also works (`bun.lock` is committed).
- **Git**
- **A Supabase project** (the free tier is fine) for the database, auth and edge functions
- **[Supabase CLI](https://supabase.com/docs/guides/cli)** to apply migrations, deploy edge functions and set secrets. Running Supabase locally with `supabase start` also needs Docker.
- Accounts with the third-party services you want to enable (Flutterwave and/or Paystack, Resend, ElevenLabs, Brave Search, Firecrawl)

## Installation

```bash
# 1. Clone
git clone https://github.com/The-Geek-dev/lootboxx.git
cd lootboxx

# 2. Install dependencies
npm install

# 3. Configure the frontend
cp .env.example .env
# then fill in the VITE_SUPABASE_* values from your Supabase project

# 4. Set up the backend (in your own Supabase project)
supabase login
supabase link --project-ref <your-project-ref>
supabase db push                      # apply supabase/migrations
supabase functions deploy             # deploy every function in supabase/functions
supabase secrets set NAME=value ...   # see the secrets table below

# 5. Start the dev server
npm run dev
```

The dev server runs on [http://localhost:8080](http://localhost:8080) (set in `vite.config.ts`).

`supabase/config.toml` contains the original project's reference ID. When you link your own project, update `project_id` there.

## Configuration

### Frontend (`.env`)

Vite exposes only variables prefixed with `VITE_` to the browser. See [`.env.example`](.env.example).

| Name | Required | What it does | Default |
| --- | --- | --- | --- |
| `VITE_SUPABASE_URL` | Yes | Supabase project URL, used by the client and for direct edge-function calls | none |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Yes | Supabase publishable (anon) key for the browser client | none |
| `VITE_SUPABASE_PROJECT_ID` | No | Supabase project reference ID (kept for tooling; not read by the app code) | none |

The publishable key is designed to be public. Your data is only safe if Row Level Security policies are enabled and correct on every table.

### Edge function secrets

Set these with `supabase secrets set` (or in the Supabase dashboard under Edge Functions > Secrets). `SUPABASE_URL`, `SUPABASE_ANON_KEY` and `SUPABASE_SERVICE_ROLE_KEY` are provided automatically by Supabase in deployed functions.

| Name | Required | Used by | What it does |
| --- | --- | --- | --- |
| `SUPABASE_URL` | Auto | most functions | Project URL |
| `SUPABASE_ANON_KEY` | Auto | `admin-api`, `generate-api-key`, `send-otp`, `verify-receipt` | Builds a client scoped to the caller's JWT |
| `SUPABASE_SERVICE_ROLE_KEY` | Auto | most functions | Server-side database access that bypasses RLS |
| `FLUTTERWAVE_SECRET_KEY` | For Flutterwave deposits | `flutterwave-initialize`, `flutterwave-verify`, `flutterwave-webhook` | Flutterwave API secret key |
| `FLUTTERWAVE_WEBHOOK_HASH` | For the Flutterwave webhook | `flutterwave-webhook` | Secret hash used to verify webhook calls |
| `PAYSTACK_SECRET_KEY` | For Paystack deposits | `paystack-initialize`, `paystack-verify` | Paystack API secret key |
| `RESEND_API_KEY` | For 2FA codes | `send-otp` | Sends one-time codes by email |
| `LOVABLE_API_KEY` | For email and AI features | `chat-ai-reply`, `predictions-generator`, `predictions-resolver`, `verify-receipt`, `process-email-queue`, `preview-transactional-email`, `handle-email-suppression` | Lovable AI gateway and email API key; also verifies suppression webhooks |
| `LOVABLE_SEND_URL` | Optional | `process-email-queue` | Overrides the email send endpoint |
| `BRAVE_SEARCH_API_KEY` | For predictions | `predictions-generator` | Fetches news used to generate prediction markets |
| `FIRECRAWL_API_KEY` | For predictions | `predictions-generator` | Fetches news content used to generate prediction markets |
| `VAPID_PUBLIC_KEY` | For web push | `send-push` | VAPID public key |
| `VAPID_PRIVATE_KEY` | For web push | `send-push` | VAPID private key |
| `VAPID_SUBJECT` | For web push | `send-push` | VAPID contact subject (a `mailto:` address or URL) |
| `ELEVENLABS_API_KEY` | Optional | `tts-narration` | Voiceover generation helper |

### Edge functions

| Function | Purpose |
| --- | --- |
| `admin-api` | Admin-only operations (role checked server-side) |
| `chat-ai-reply` | Drafts AI replies for the live chat |
| `daily-engagement-nudge` | Scheduled in-app and email reminders |
| `flutterwave-initialize` / `flutterwave-verify` / `flutterwave-webhook` | Flutterwave deposit flow |
| `paystack-initialize` / `paystack-verify` | Paystack deposit flow |
| `generate-api-key` | Issues hashed API keys for the signed-in user |
| `trading-bot-api` | API-key protected status/config/trades endpoints from an earlier version of the project |
| `send-otp` / `verify-otp` | Emailed one-time codes for two-factor authentication |
| `send-transactional-email` / `process-email-queue` / `preview-transactional-email` | Queued transactional email (templates in `_shared/transactional-email-templates`); the queue is drained by a pg_cron job created in the migrations |
| `handle-email-unsubscribe` / `handle-email-suppression` / `nudge-unsubscribe` | Unsubscribe links and bounce/complaint suppression |
| `send-push` / `promo-push-blast` | Web push notifications |
| `notify-withdrawal-eligibility` | Tells users when they become eligible to withdraw |
| `weekly-bonus` | Weekly bonus for activated users |
| `predictions-generator` / `predictions-resolver` | Create and settle prediction markets |
| `verify-receipt` | AI check of an uploaded bank-transfer receipt |
| `tts-narration` | Temporary ElevenLabs voiceover helper |

JWT verification per function is set in `supabase/config.toml`; functions with `verify_jwt = false` do their own auth or signature checks.

## Usage

### Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server on port 8080 |
| `npm run build` | Production build into `dist/` |
| `npm run build:dev` | Build in development mode |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |
| `npx vitest run` | Run the test suite (there is no `test` script in `package.json`) |

### Main routes

| Path | Page |
| --- | --- |
| `/` | Landing page |
| `/signup`, `/login`, `/forgot-password`, `/reset-password` | Authentication |
| `/dashboard` | Player dashboard |
| `/games`, `/games/play/:gameId` | Game catalogue and any game by ID |
| `/games/spin-wheel`, `/games/slots`, `/games/trivia`, `/games/raffle` | Featured games |
| `/deposit`, `/payments` | Deposit and payment status |
| `/withdraw` | Withdrawal request |
| `/transactions` | Transaction history |
| `/points`, `/ad-rewards`, `/referrals`, `/predictions`, `/influencer`, `/leaderboard` | Rewards and engagement |
| `/settings` | Profile, 2FA, notifications |
| `/admin`, `/admin/payouts`, `/admin/ads` | Admin area |
| `/about`, `/features`, `/how-it-works`, `/faq`, `/contact`, `/testimonials`, `/privacy`, `/terms`, `/unsubscribe` | Info and legal pages |

### Calling an edge function

```ts
import { supabase } from "@/integrations/supabase/client";

const { data, error } = await supabase.functions.invoke("flutterwave-initialize", {
  body: { /* plan / amount details */ },
});
```

### Tutorial video (optional)

`remotion/` is a separate Remotion project that renders the in-app LootBoxx tutorial video (served from `public/videos/tutorial.mp4`). It has its own `package.json` and uses Bun:

```bash
cd remotion
bun install
node scripts/render-remotion.mjs ./lootboxx-tutorial.mp4
```

The render script needs a Chromium binary (`PUPPETEER_EXECUTABLE_PATH`, default `/bin/chromium`).

## Project structure

```
lootboxx/
├── public/               # Static assets, favicons, push service worker, tutorial video
├── remotion/             # Remotion project for the tutorial video (separate package)
├── src/
│   ├── assets/           # Images for games, features and branding
│   ├── components/
│   │   ├── admin/        # Admin panels (chat, email logs, receipts)
│   │   ├── engines/      # Reusable game engines
│   │   ├── features/     # Landing-page feature sections
│   │   ├── pricing/      # Pricing / activation plans
│   │   └── ui/           # shadcn/ui components
│   ├── config/           # Games catalogue, payouts, engine config, themes, promo
│   ├── data/             # Static content pools
│   ├── hooks/            # Wallet, points, XP, push, game settings, etc.
│   ├── integrations/
│   │   └── supabase/     # Supabase client and generated DB types
│   ├── lib/              # Utilities
│   ├── pages/            # Route components
│   ├── test/             # Vitest setup
│   ├── App.tsx           # Routes and providers
│   └── main.tsx          # Entry point
├── supabase/
│   ├── config.toml       # Project ref and per-function JWT settings
│   ├── functions/        # Deno edge functions (+ _shared helpers and email templates)
│   └── migrations/       # SQL migrations
├── .env.example
├── index.html
├── package.json
├── tailwind.config.ts
├── vite.config.ts
└── vitest.config.ts
```

## Deployment

The repo has no hosting config (no `vercel.json`, Netlify or Docker files). The project was built with [Lovable](https://lovable.dev), which hosts the frontend and syncs with this repository.

To self-host:

1. Run `npm run build` and serve `dist/` from any static host. Configure the host to rewrite unknown paths to `index.html`, since the app uses client-side routing.
2. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` in the host's build environment.
3. Deploy the backend with `supabase db push` and `supabase functions deploy`, and set the secrets listed above.
4. Point your Flutterwave webhook at `https://<project-ref>.supabase.co/functions/v1/flutterwave-webhook`.
5. Schedule the periodic functions (`weekly-bonus`, `daily-engagement-nudge`, `notify-withdrawal-eligibility`, `promo-push-blast`, `predictions-generator`, `predictions-resolver`) with pg_cron or another scheduler. Only the email queue job is created by the migrations.

## Known limitations

- Withdrawals are paid out manually after admin review; there is no automated payout integration.
- The deposit page uses Flutterwave only; the Paystack functions are not wired to the UI.
- The leaderboard, winner ticker and jackpot-winner list use simulated, seeded data rather than live results, and landing-page testimonials rotate from a static pool.
- Test coverage is light: one test file (`WheelEngine.test.tsx`) and no `test` npm script.
- `trading-bot-api`, the API key manager and some crypto assets are left over from an earlier version of the project.
- `supabase/config.toml` and `src/integrations/supabase/types.ts` are tied to the original Supabase project; update them (`supabase gen types typescript`) if your schema differs.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow, and use the issue and pull request templates in `.github/`.

## License

No license has been chosen yet. Until one is added, all rights are reserved by the author.

## Author

**Austine Okoye**

- GitHub: [@The-Geek-dev](https://github.com/The-Geek-dev)
- LinkedIn: [austine-okoye](https://linkedin.com/in/austine-okoye/)
- Portfolio: [austine-okoye.vercel.app](https://austine-okoye.vercel.app)
- Fiverr: [austine_okoye](https://www.fiverr.com/austine_okoye)
