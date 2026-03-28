# 🦁 Kidz & Kash — Financial Literacy for Kenya's Next Generation

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript)](https://www.typescriptlang.org/)
[![PWA](https://img.shields.io/badge/PWA-Enabled-5A0FC8?logo=pwa)](https://web.dev/progressive-web-apps/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.x-38BDF8?logo=tailwindcss)](https://tailwindcss.com/)
[![Prisma](https://img.shields.io/badge/Prisma-5.x-2D3748?logo=prisma)](https://www.prisma.io/)
[![Capacitor](https://img.shields.io/badge/Capacitor-5.x-119EFF?logo=capacitor)](https://capacitorjs.com/)

**A gamified, offline-first financial literacy platform for Kenyan learners aged 10–24.**  
Built on the Safari Trail narrative, aligned with CBC & IGCSE, and deployable as a Web App, PWA, or native iOS/Android app.

[Live Demo](#) · [Report Bug](../../issues) · [Request Feature](../../issues) · [Contributing Guide](#contributing)

</div>

---

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [Curriculum Overview](#curriculum-overview)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Running the App](#running-the-app)
- [Building for Production](#building-for-production)
- [Mobile Builds (Capacitor)](#mobile-builds-capacitor)
- [Testing](#testing)
- [Deployment](#deployment)
- [Partner Integrations](#partner-integrations)
- [Internationalization](#internationalization)
- [Offline & PWA Support](#offline--pwa-support)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## About the Project

**Kidz & Kash** transforms financial education into an adventure. Learners progress along the **Safari Trail** — a narrative-driven journey through Kenya's 47 counties — completing modules, earning XP, unlocking badges, and building real-world money skills along the way.

The platform was designed to address a critical gap: most Kenyan youth lack access to structured, engaging financial education. Kidz & Kash solves this with content that is:

- **Locally relevant** — KES-based examples, M-Pesa, SACCOs, NSE, NHIF/SHA
- **Curriculum-aligned** — mapped to CBC strands and IGCSE syllabi (0450, 0452, 0455)
- **Accessible offline** — fully functional after the first load, syncing progress when reconnected
- **Multi-platform** — runs as a web app, installable PWA, or native Android/iOS app

---

## Key Features

| Feature | Description |
|---|---|
| 🗺️ **Safari Trail Map** | Interactive county-by-county learning journey across all 47 counties |
| 📚 **6 Core Modules** | 18+ structured lessons covering money basics through investing |
| 🎯 **Quizzes & XP** | Per-lesson knowledge checks with instant explanations and XP rewards |
| 🏅 **Badge System** | Earnable badges (Cub Scout → Market Eagle) tied to module completion |
| 📊 **Progress Tracking** | Per-user progress persisted to PostgreSQL and synced from IndexedDB |
| 📡 **Offline-First** | Dexie.js (IndexedDB) queue syncs progress automatically on reconnect |
| 🌐 **i18n Ready** | English and Swahili supported out of the box via `next-i18next` |
| 💳 **Partner Sandbox** | Simulate M-Pesa, Airtel Money, M-Changa, Visa, and Insurance flows |
| 📱 **PWA + Native** | Installable as a PWA; native Android & iOS builds via Capacitor |
| 👩‍🏫 **Role System** | Student, Teacher, Parent, and Admin roles with scoped dashboards |
| 🔐 **Auth** | NextAuth.js — email/password credentials + Google OAuth |
| 📈 **Admin Stats** | Aggregated learner analytics dashboard for teachers and admins |

---

## Curriculum Overview

The curriculum is structured around **age-tiered modules** that map to both CBC and IGCSE standards.

### Modules

| # | Module | Level | XP | Badge | County Focus |
|---|---|---|---|---|---|
| 1 | 🦁 Money Safari Basics | Cub (10–13) | 100 | 🥉 Cub Scout | Nairobi |
| 2 | 🐘 Savings & Goal Setting | Explorer (13–16) | 150 | 🥈 Trail Finder | Nakuru |
| 3 | 📱 Banking & Digital Money | Explorer (13–16) | 150 | 💳 Digital Ranger | Mombasa |
| 4 | 🦒 Entrepreneurship & Income | Pioneer (16–19) | 200 | 🏅 Hustle Pioneer | Kisumu |
| 5 | 🦅 Investing for the Future | Trailblazer (19–24) | 250 | 🏆 Market Eagle | Eldoret |
| 6 | 🛡️ Insurance & Risk Protection | Pioneer (16–19) | 200 | 🔰 Shield Bearer | Garissa |

### CBC Strand Mapping

| CBC Strand | Modules | Grade Band |
|---|---|---|
| Financial Literacy | 1, 2, 3 | Grades 4–9 |
| Entrepreneurship | 4, 5 | Senior School |
| Risk Management | 6 | Senior School |

### IGCSE Alignment

| Code | Subject | Modules |
|---|---|---|
| 0450 | Business Studies | 1, 4 |
| 0455 | Economics | 2, 3, 5 |
| 0452 | Accounting | 2, 4, 5 |

---

## Tech Stack

### Frontend
- **[Next.js 14](https://nextjs.org/)** — React framework (Pages Router)
- **[TypeScript 5](https://www.typescriptlang.org/)** — Type safety throughout
- **[TailwindCSS 3](https://tailwindcss.com/)** — Utility-first styling
- **[React Query (TanStack)](https://tanstack.com/query)** — Server state management
- **[Zustand](https://zustand-demo.pmnd.rs/)** — Lightweight client state
- **[React Hook Form](https://react-hook-form.com/)** — Form handling
- **[next-i18next](https://github.com/i18next/next-i18next)** — i18n (EN + SW)

### Backend
- **[Next.js API Routes](https://nextjs.org/docs/api-routes/introduction)** — REST-style API layer
- **[NextAuth.js](https://next-auth.js.org/)** — Authentication (Credentials + Google OAuth)
- **[Prisma 5](https://www.prisma.io/)** — Type-safe ORM
- **[PostgreSQL](https://www.postgresql.org/)** — Relational database

### Offline & Mobile
- **[Dexie.js](https://dexie.org/)** — IndexedDB wrapper for offline progress queuing
- **[next-pwa](https://github.com/shadowwalker/next-pwa)** — Service Worker and PWA manifest
- **[Capacitor 5](https://capacitorjs.com/)** — Native Android & iOS builds
- **[Howler.js](https://howlerjs.com/)** — Audio narration support

### Testing & CI/CD
- **[Jest 29](https://jestjs.io/)** — Unit & integration tests
- **[Playwright](https://playwright.dev/)** — End-to-end tests
- **[GitHub Actions](https://github.com/features/actions)** — CI pipeline
- **[Vercel](https://vercel.com/)** — Production deployment

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Client (Browser / App)                      │
│                                                                     │
│  Next.js Pages  ──→  React Components  ──→  Zustand / React Query  │
│       │                     │                        │              │
│  Service Worker          Dexie.js               Howler.js           │
│  (next-pwa)           (IndexedDB queue)        (Audio layer)        │
└──────────────────────────┬──────────────────────────────────────────┘
                           │ HTTP / API Routes
┌──────────────────────────▼──────────────────────────────────────────┐
│                         Next.js API Layer                           │
│                                                                     │
│  /api/auth/[...nextauth]  ──→  NextAuth.js + Prisma Adapter        │
│  /api/modules             ──→  JSON data files                      │
│  /api/progress            ──→  Prisma → PostgreSQL                  │
│  /api/progress/sync       ──→  Offline queue flush                  │
│  /api/admin/stats         ──→  Aggregated analytics                 │
└──────────────────────────┬──────────────────────────────────────────┘
                           │ Prisma ORM
┌──────────────────────────▼──────────────────────────────────────────┐
│                      PostgreSQL Database                            │
│                                                                     │
│   User  ──→  UserProgress  ──→  QuizAttempt                        │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
kidz-and-kash/
├── .github/
│   └── workflows/
│       └── ci.yml                  # GitHub Actions CI/CD
├── prisma/
│   ├── schema.prisma               # Database models
│   └── seed.ts                     # DB seeding script
├── public/
│   ├── icons/                      # PWA icons (192px, 512px)
│   ├── locales/
│   │   ├── en/common.json          # English translations
│   │   └── sw/common.json          # Swahili translations
│   ├── manifest.json               # PWA manifest
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── AdminStats.tsx          # Admin analytics dashboard
│   │   ├── Badge.tsx               # Achievement badge component
│   │   ├── Layout.tsx              # App shell / nav
│   │   ├── LessonView.tsx          # Lesson reader + quiz flow
│   │   ├── PartnerSandbox.tsx      # M-Pesa / fintech simulator
│   │   ├── QuizCard.tsx            # Multiple-choice quiz widget
│   │   ├── SafariMap.tsx           # Interactive county trail map
│   │   └── XPBar.tsx               # Experience points progress bar
│   ├── data/
│   │   ├── counties.json           # Kenya county data
│   │   ├── lessons.json            # Lesson content
│   │   └── modules.json            # Module definitions
│   ├── hooks/
│   │   ├── useAuth.ts              # Auth helpers
│   │   ├── useModules.ts           # Module data fetching
│   │   ├── useProgress.ts          # User progress queries
│   │   └── useSync.ts              # Offline sync queue
│   ├── lib/
│   │   ├── db.ts                   # Dexie IndexedDB setup
│   │   ├── offlineSync.ts          # Offline-to-online sync logic
│   │   └── prisma.ts               # Prisma client singleton
│   ├── pages/
│   │   ├── api/
│   │   │   ├── auth/[...nextauth].ts
│   │   │   ├── admin/stats.ts
│   │   │   ├── modules/index.ts
│   │   │   └── progress/
│   │   │       ├── index.ts
│   │   │       └── sync.ts
│   │   ├── auth/
│   │   │   └── signin.tsx
│   │   ├── _app.tsx
│   │   ├── _document.tsx
│   │   ├── dashboard.tsx
│   │   └── index.tsx
│   └── styles/
│       └── globals.css
├── .env.example
├── capacitor.config.ts
├── jest.config.js
├── next.config.js
├── package.json
├── playwright.config.ts
├── postcss.config.js
├── tailwind.config.js
└── tsconfig.json
```

---

## Getting Started

### Prerequisites

| Tool | Version |
|---|---|
| Node.js | 18.x or higher |
| npm | 9.x or higher |
| PostgreSQL | 14.x or higher |
| Git | Latest |

> **Tip:** Use [nvm](https://github.com/nvm-sh/nvm) to manage Node versions. A `.nvmrc` file is included with `18`.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/your-org/kidz-and-kash.git
cd kidz-and-kash
```

**2. Install dependencies**

```bash
npm install
```

**3. Copy the environment template**

```bash
cp .env.example .env
```

**4. Configure your environment variables** (see [Environment Variables](#environment-variables))

**5. Set up the database**

```bash
# Run migrations
npx prisma migrate dev --name init

# Seed static data
npx prisma db seed
```

**6. Start the development server**

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

### Environment Variables

Create a `.env` file in the project root. All required variables are shown below:

```env
# ── Database ──────────────────────────────────────────────────────────
DATABASE_URL="postgresql://username:password@localhost:5432/kidzandkash"

# ── NextAuth.js ───────────────────────────────────────────────────────
NEXTAUTH_SECRET="generate-a-strong-random-secret-here"
NEXTAUTH_URL="http://localhost:3000"

# ── Google OAuth (optional — remove if not using Google sign-in) ──────
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# ── Email provider (optional) ─────────────────────────────────────────
EMAIL_SERVER="smtp://user:password@smtp.example.com:587"
EMAIL_FROM="noreply@kidzandkash.com"

# ── Partner sandbox API keys (Phase 2) ────────────────────────────────
MPESA_API_KEY=""
AIRTEL_API_KEY=""
```

> **Security note:** Never commit your `.env` file. It is listed in `.gitignore` by default.

To generate a secure `NEXTAUTH_SECRET`:

```bash
openssl rand -base64 32
```

---

## Running the App

| Command | Description |
|---|---|
| `npm run dev` | Start development server at `localhost:3000` |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run test:unit` | Run Jest unit tests |
| `npm run test:e2e` | Run Playwright end-to-end tests |
| `npm run seed` | Re-seed the database |
| `npm run cap:sync` | Sync web assets to native Capacitor projects |
| `npm run cap:android` | Open Android project in Android Studio |
| `npm run cap:ios` | Open iOS project in Xcode |

---

## Building for Production

```bash
npm run build
npm start
```

The build output will be placed in `.next/`. Vercel automatically picks this up on push to `main`.

---

## Mobile Builds (Capacitor)

Kidz & Kash ships as a native Android and iOS app using [Capacitor](https://capacitorjs.com/).

**Step 1 — Build and export the static assets**

```bash
npm run build && npm run export
```

**Step 2 — Sync to native projects**

```bash
npx cap sync android
npx cap sync ios
```

**Step 3 — Open in native IDE**

```bash
npx cap open android   # Opens Android Studio
npx cap open ios       # Opens Xcode
```

**Step 4 — Build & sign** from the respective IDE for your target store (Google Play / App Store).

> **Requirements:** Android Studio (for Android) and Xcode 14+ on macOS (for iOS).

---

## Testing

### Unit Tests (Jest)

```bash
npm run test:unit
```

Tests are located in `src/**/__tests__/` and `src/**/*.test.ts(x)`.

### End-to-End Tests (Playwright)

Ensure the dev server is running, then:

```bash
npm run test:e2e
```

Playwright config is in `playwright.config.ts`. Tests run against `http://localhost:3000` by default.

### CI

GitHub Actions automatically runs both test suites on every push and pull request to `main`. See `.github/workflows/ci.yml` for the full pipeline definition.

---

## Deployment

### Vercel (Recommended)

1. Connect your GitHub repository to [Vercel](https://vercel.com).
2. Add all environment variables from `.env.example` in the Vercel project settings.
3. Every push to `main` automatically triggers a production deployment.

### Database

Use any managed PostgreSQL provider:

| Provider | Notes |
|---|---|
| [Supabase](https://supabase.com) | Free tier available, built-in auth |
| [Neon](https://neon.tech) | Serverless PostgreSQL, generous free tier |
| [Railway](https://railway.app) | Simple setup, good for prototypes |
| [AWS RDS](https://aws.amazon.com/rds/) | Production-grade, scalable |

Copy the `DATABASE_URL` connection string from your provider into the Vercel environment variables.

---

## Partner Integrations

The **Partner Sandbox** (`src/components/PartnerSandbox.tsx`) simulates financial product flows for educational purposes.

| Partner | Simulation Type | Status |
|---|---|---|
| 🟢 **M-Pesa** (Safaricom) | Send/receive money, M-Shwari savings | ✅ Sandbox |
| 🔴 **Airtel Money** | Mobile transfers | ✅ Sandbox |
| 🔵 **M-Changa** | Crowdfunding / harambee | ✅ Sandbox |
| 💛 **Visa** | Card payments | ✅ Sandbox |
| 🛡️ **Insurance** (Jubilee/Britam) | Policy lookup, premium simulation | ✅ Sandbox |

> Production API keys can be configured via `.env` variables when integrating live APIs in Phase 2.

---

## Internationalization

The app supports **English (en)** and **Swahili (sw)** out of the box using `next-i18next`.

Translation files are located in:

```
public/locales/
├── en/common.json
└── sw/common.json
```

To add a new language:

1. Create a new folder under `public/locales/` (e.g., `public/locales/fr/`).
2. Copy `en/common.json` into the new folder and translate the values.
3. Add the locale code to the `i18n.locales` array in `next.config.js`.

The active locale is detected from the browser and can be toggled by the user.

---

## Offline & PWA Support

Kidz & Kash is built **offline-first**:

1. **Service Worker** (via `next-pwa` + Workbox) caches all static assets and API responses using a `NetworkFirst` strategy.
2. **IndexedDB** (via `Dexie.js`) stores lesson progress locally while the user is offline.
3. **Sync Queue** (`src/lib/offlineSync.ts`) automatically flushes queued progress to the PostgreSQL backend when the device reconnects.
4. Users see an in-app banner (`offline_mode` i18n key) when they are offline, and a success message on sync.

### PWA Installation

On Chrome/Edge (Android or desktop): click the **Install** prompt in the browser address bar.  
On iOS Safari: use **Share → Add to Home Screen**.

---

## Roadmap

### Phase 1 — MVP (Current)
- [x] 6 modules, 18+ lessons, per-lesson quizzes
- [x] Safari Trail map (6 county nodes)
- [x] XP system, badges, progress tracking
- [x] Offline-first with IndexedDB sync
- [x] PWA manifest + Service Worker
- [x] Capacitor Android/iOS scaffolding
- [x] NextAuth.js (email + Google)
- [x] Swahili i18n
- [x] Partner Sandbox (simulated)
- [x] Admin stats dashboard

### Phase 2 — Growth
- [ ] All 47 counties on the Safari Trail map
- [ ] Audio narration for all lessons (Howler.js integration)
- [ ] Live M-Pesa API integration (sandbox → production)
- [ ] Teacher and parent portals with class/child dashboards
- [ ] Leaderboards and social challenges
- [ ] Push notifications (Capacitor + FCM)
- [ ] School subscription licensing model

### Phase 3 — Scale
- [ ] East Africa expansion (Uganda, Tanzania, Rwanda)
- [ ] AI-powered adaptive learning paths
- [ ] Financial simulator (budget, portfolio, business)
- [ ] Exam prep mode (CBC KCPE/KCSE, IGCSE mock papers)
- [ ] SMS fallback for feature phones

---

## Contributing

Contributions are welcome! Here's how to get started:

1. **Fork** the repository.
2. **Create a branch** for your feature or fix:
   ```bash
   git checkout -b feat/your-feature-name
   ```
3. **Make your changes** and add appropriate tests.
4. **Run tests** before committing:
   ```bash
   npm run test:unit
   npm run lint
   ```
5. **Commit** using [Conventional Commits](https://www.conventionalcommits.org/):
   ```bash
   git commit -m "feat: add county spotlight for Kisumu"
   ```
6. **Push** your branch and open a **Pull Request** against `main`.

### Code Style

- TypeScript strict mode is enabled — avoid `any` where possible.
- Follow the existing component structure (props interface → component → export).
- All new UI text must have a corresponding key in both `en/common.json` and `sw/common.json`.
- API routes must validate inputs and return consistent `{ data, error }` shaped responses.

### Reporting Issues

Please use the [GitHub Issues](../../issues) tab. Include:
- Steps to reproduce
- Expected vs actual behavior
- Browser/OS/device info
- Console errors (if any)

---

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full text.

---

## Acknowledgements

Kidz & Kash was built with support from and inspired by:

- 🟢 **Safaricom / M-Pesa** — Kenya's mobile money pioneer
- 🔴 **Airtel Money Kenya** — Expanding mobile finance access
- 💙 **M-Changa** — Digital harambee and crowdfunding
- 💛 **Visa Kenya** — Digital payments education
- 🏫 **British Council Kenya** — Curriculum alignment guidance
- 📈 **Nairobi Securities Exchange (NSE)** — Investment literacy content
- 🏛️ **Kenya Institute of Curriculum Development (KICD)** — CBC framework
- 🌍 All the educators, parents, and young Kenyans who inspired this platform

---

<div align="center">

**Made with ❤️ for Kenya's next generation of financially empowered youth.**

[⬆ Back to top](#-kidz--kash--financial-literacy-for-kenyas-next-generation)

</div>
