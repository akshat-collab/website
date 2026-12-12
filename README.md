# TechMaster Nexus (TMAI)

A learning platform with **Type Forge** (typing practice), **DSA Practice**, **1v1 Code Arena**, and an AI **Chatbot**. Built with React, TypeScript and Vite, with **Firebase Auth** and **Groq**-powered chat. Deploys to **Netlify** or **Vercel**; Hostinger guides are in [docs/](docs/) (see [docs/HOSTINGER-DEPLOYMENT.md](docs/HOSTINGER-DEPLOYMENT.md)).

---

## Features

- **Type Forge** — Code typing (cursor-sync), Spells (language mode), Fun (Bridge Jump, Astro Type), Live Coding
- **DSA Practice** — Problems, submissions, leaderboard, profile, solo/daily challenges, calendar
- **1v1 Code Arena** — Real-time duels over WebSocket; the socket connects to the host in `VITE_API_URL` when it is set
- **Chatbot** — AI assistant (Groq) via a serverless function: `netlify/functions/chat.js` on Netlify, `api/chat.js` on Vercel
- **Auth** — Firebase Authentication; DSA login/register
- **Code execution** — Runs DSA test cases on the API server when `VITE_API_URL` is set; otherwise in the browser or through the public [Piston](https://emkc.org/api/v2/piston) API (see `src/services/`)
- **Also in the repo** — `src/features/ctf`, `src/features/datascience` and `src/features/student`

---

## Tech Stack

| Layer                  | Stack |
|------------------------|-------|
| Frontend               | React 18, TypeScript, Vite 7, React Router 6, TanStack Query, Tailwind CSS, Radix UI (shadcn) |
| Auth                   | Firebase Authentication (`src/lib/firebase.ts`) |
| Chat                   | Groq SDK in a serverless function (Netlify Functions or Vercel `api/`) |
| Data                   | DSA problems and test cases are bundled in `src/data/`. Supabase SQL migrations and a seed script are included (see [Scripts](#scripts)); the frontend does not read from Supabase at runtime |
| API server (optional)  | Duels (WebSocket) and server-side code execution use the host in `VITE_API_URL`. That server is not part of this repository |
| Hosting                | Netlify or Vercel (static frontend + serverless functions); Hostinger guides in `docs/` |

---

## Prerequisites

- **Node.js** 20 (`netlify.toml` builds with 20.19.0)
- **npm** ≥ 9

---

## Quick Start

```bash
# Clone and install
git clone https://github.com/akshat-collab/website.git
cd website
npm install

# Optional: copy env and set variables (see below)
cp .env.example .env

# Start the dev server
npm run dev
```

- **Frontend:** http://localhost:8080

The app builds and runs without a `.env` file. To try the chatbot locally, put `GROQ_API_KEY` in `.env` and run `netlify dev` (Netlify CLI), which serves the chat function.

---

## Scripts

| Command | Description |
|--------|-------------|
| `npm run dev` (or `npm start`) | Vite dev server on port 8080 |
| `npm run build` | Production Vite build → `dist/` |
| `npm run preview` | Preview production build |
| `npm run lint` | ESLint |
| `npm run lint:fix` | ESLint with `--fix` |
| `npm run test` | Vitest (single run) |
| `npm run test:watch` | Vitest in watch mode |
| `npm run supabase:seed` | Seed a Supabase database (`node supabase-seed.js`); needs `VITE_SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` in `.env` |
| `npm run supabase:seed:gen` | Generate seed data (`scripts/generate-seed-data.mjs`) |
| `npm run generate:500` | Run `scripts/generate-500-problems.mjs` |
| `npm run generate:ctf` | Run `scripts/generate-ctf-challenges.mjs` |

---

## Environment Variables

All variables are optional for running the app. Copy [.env.example](.env.example) to `.env` and fill in what you need:

| Variable | Purpose |
|----------|---------|
| `VITE_API_URL` | Base URL of an API server for duels and server-side code execution. Without it, code runs in the browser or through the public Piston API |
| `GROQ_API_KEY` | Chatbot (serverless function). Add it in the Netlify or Vercel settings for production; use `.env` with `netlify dev` locally |
| `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`, `VITE_FIREBASE_MEASUREMENT_ID` | Override the Firebase web config. Defaults are set in `src/lib/firebase.ts` |
| `VITE_SUPABASE_URL` | Used only by `npm run supabase:seed` |
| `SUPABASE_SERVICE_ROLE_KEY` | Used only by `npm run supabase:seed`. Never give it a `VITE_` prefix |

`.env.example` also lists `VITE_SUPABASE_ANON_KEY`, which nothing in the code currently reads.

`VITE_*` vars are exposed to the frontend; keep secrets only in non-`VITE_` vars.

---

## Project Structure

```
├── src/                    # Frontend (React + Vite)
│   ├── App.tsx             # Routes, layout wiring
│   ├── layouts/            # DsaLayout, TypeForgeLayout
│   ├── pages/              # Index, DSA, typeforge, Login, etc.
│   ├── components/         # UI, dsa/, typeforge/
│   ├── contexts/           # Theme, DSA filters
│   ├── features/           # dsa/ (api, auth, duels, profile, streak), ctf/, datascience/, student/
│   ├── data/               # Typing snippets, passages, DSA problems and test cases
│   ├── hooks/              # useWebSocket, useTimerStopwatch, etc.
│   ├── services/           # Service modules (e.g. code execution)
│   └── lib/                # firebase, api, utils
├── api/                    # Vercel serverless function (chat)
├── netlify/functions/      # Netlify serverless functions (chat, health, knowledgeBase)
├── supabase/               # Supabase config and SQL migrations
├── scripts/                # Seed-data and problem generators
├── init/                   # Seed data (data.js, seedData.json)
├── docs/                   # Deployment and operations guides
├── public/                 # Static assets
├── supabase-seed.js        # Supabase seeding script
├── netlify.toml            # Netlify config, redirects
├── vercel.json             # Vercel SPA rewrite
└── package.json
```

---

## Deployment

- **Netlify:** `netlify.toml` runs `npm install && npm run build`, publishes `dist/` and serves the functions in `netlify/functions`. To test the functions locally, use the Netlify CLI: `netlify dev`.
- **Vercel:** see [VERCEL_DEPLOY.md](VERCEL_DEPLOY.md).
- **Hostinger:** see [docs/HOSTINGER-DEPLOYMENT.md](docs/HOSTINGER-DEPLOYMENT.md) and [docs/HOSTINGER-VPS-UBUNTU-24.md](docs/HOSTINGER-VPS-UBUNTU-24.md).
- **Duels and server-side code execution:** these use a separate API server (not in this repository); point `VITE_API_URL` at it.

---

## License

Private / unlicensed unless stated otherwise.
