# 🏋️ StakeFitness

> A full-stack Web3 fitness challenge platform where users stake cryptocurrency on exercise challenges, complete daily AI-tracked workouts, and compete for prize pools. Miss one day — you're eliminated.

🔗 **Live Demo:** [stakefitness.indevs.in](https://stakefitness.indevs.in)

⚠️ *Source code is in a private repository. This repo showcases the architecture, features, and engineering decisions.*

---

## Features

| Feature | Description |
|---------|-------------|
| **AI Rep Tracking** | Real-time pose detection via MediaPipe PoseLandmarker — 33 body keypoints, angle-based rep counting, all processed locally in the browser |
| **Challenge Elimination** | Miss one day of your daily target → eliminated, stake forfeited to the prize pool |
| **5 Exercise Types** | Push-Ups, Squats, Jumping Jacks, High Knees, Sit-Ups — each with custom angle thresholds |
| **Secure Auth** | Email OTP verification, bcrypt hashing (12 rounds), JWT sessions, rate limiting via Upstash Redis |
| **Crypto Staking** | USDT/USDC wallet system with transaction ledger, Solidity smart contracts (Foundry) |
| **Premium UI** | Dark athletic theme, Framer Motion animations, mobile-first responsive design |
| **Email System** | Transactional emails via Resend — verification, password reset, HTML templates |
| **CI/CD** | GitHub Actions pipeline: lint → typecheck → build on every push |

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                    CLIENT                         │
│    Next.js App Router (React 19 + TypeScript)    │
│  ┌───────────┐ ┌────────────┐ ┌──────────────┐ │
│  │ Challenge │ │  Workout   │ │    Wallet    │ │
│  │  Browser  │ │ Dashboard  │ │   Manager    │ │
│  └─────┬─────┘ └─────┬──────┘ └──────┬───────┘ │
│        │              │                │         │
│  ┌─────┴──────────────┴────────────────┴───────┐ │
│  │         useAuth() Hook (SWR cached)          │ │
│  └─────────────────────┬───────────────────────┘ │
└────────────────────────┼─────────────────────────┘
                         │ HTTPS
┌────────────────────────┼─────────────────────────┐
│                   API LAYER                        │
│  ┌─────────────────────┴───────────────────────┐ │
│  │   /api/me   /api/challenges   /api/auth     │ │
│  └─────────────────────┬───────────────────────┘ │
│                        │                          │
│  ┌─────────────────────┴───────────────────────┐ │
│  │            SERVER SERVICES                   │ │
│  │   auth/  challenges/  wallet/  workouts/    │ │
│  └────┬────────────┬───────────────┬───────────┘ │
│       │            │               │             │
│  ┌────┴────┐ ┌─────┴─────┐ ┌──────┴──────┐     │
│  │ Prisma  │ │  Resend   │ │   Upstash   │     │
│  │   ORM   │ │  Email    │ │    Redis    │     │
│  └────┬────┘ └───────────┘ └─────────────┘     │
│       │                                          │
└───────┼──────────────────────────────────────────┘
        │
┌───────┴───────┐
│     Neon      │
│  PostgreSQL   │
└───────────────┘
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | Next.js 16 (App Router, Server Components) |
| **Language** | TypeScript 6 (strict mode) |
| **UI** | React 19, Tailwind CSS 4, Framer Motion |
| **Data Fetching** | SWR (stale-while-revalidate caching) |
| **Database** | PostgreSQL (Neon serverless) |
| **ORM** | Prisma (migrations, transactions, composite indexes) |
| **Auth** | Custom JWT + bcrypt + HTTP-only cookies |
| **Rate Limiting** | Upstash Redis (sliding window, 5 req / 15 min) |
| **AI/ML** | MediaPipe PoseLandmarker (WebAssembly + GPU) |
| **Email** | Resend (transactional, HTML templates) |
| **Smart Contracts** | Solidity + Foundry (Base Sepolia L2) |
| **Web3** | Wagmi + Reown AppKit (WalletConnect) |
| **Deployment** | Vercel (serverless) |
| **CI/CD** | GitHub Actions |

---

## Database Schema

```
User ─────────────┬──── Wallet ──── WalletTransaction
                  │
                  ├──── EmailVerificationToken
                  │
                  ├──── PasswordResetToken
                  │
                  └──── ChallengeParticipation ──── ChallengeCheckIn
                              │
                         Challenge
```

**Key models:**
- **User** — email, passwordHash, emailVerified, username, walletAddress
- **Challenge** — exerciseType (enum), duration, dailyTarget, entryFee, prizePool
- **ChallengeParticipation** — status (ACTIVE → COMPLETED | FAILED), completedDays
- **ChallengeCheckIn** — one per day per participation (unique constraint)
- **Wallet** — USDC/USDT balances (Decimal 18,6 precision)

---

## Authentication Flow

```
┌─────────┐     ┌──────────┐     ┌─────────┐     ┌──────────┐
│ Register│────▶│ OTP Sent │────▶│ /verify │────▶│ Session  │
│         │     │ (Resend) │     │ 6-digit │     │ Created  │
└─────────┘     └──────────┘     └─────────┘     └──────────┘
                                       │
                                  Email must be
                                  verified before
                                  any access

┌─────────┐     ┌──────────┐     ┌──────────┐
│  Login  │────▶│Rate Check│────▶│  Session │
│         │     │ (Redis)  │     │  or 403  │
└─────────┘     └──────────┘     └──────────┘
```

**Security measures:**
- Email OTP verification required before session creation
- Rate limiting: 5 failed attempts → 15 min lockout (Upstash Redis)
- Timing-safe comparisons to prevent user enumeration
- Password rules: 8-64 chars, complexity requirements, common password blocklist
- HTTP-only cookies with SameSite=strict, Secure flag in production

---

## AI Workout Tracking

```
Camera Feed
    │
    ▼
MediaPipe PoseLandmarker (33 keypoints)
    │
    ▼
evaluatePose() — exercise-specific angle thresholds
    │
    ▼
Two-phase state machine: READY → LOADED → READY (+1 rep)
    │
    ▼
On target reached: POST /api/challenges/:id/check-in
    │
    ▼
Day marked complete ✓
```

**Rep counting (Push-ups example):**
- **LOADED:** elbow angle < 95° (bottom position)
- **RESET:** elbow angle > 155° (top position)
- **Validation:** body angle > 145° (plank integrity check)

All processing runs locally — no video leaves the device.

---

## Metrics & Production Readiness

| Category | Implementation |
|----------|---------------|
| **Security** | Rate limiting, email verification, bcrypt (12 rounds), CSRF protection, no user enumeration |
| **Reliability** | Error boundaries, loading skeletons, graceful fallbacks, PostgreSQL transactions |
| **Performance** | SWR caching, Next/Image optimization (WebP/AVIF), composite database indexes, deduped API calls |
| **Accessibility** | `prefers-reduced-motion`, focus-visible styles, semantic HTML, ARIA attributes |
| **Scalability** | Fully serverless (Vercel + Neon + Upstash), zero in-memory state, connection pooling |
| **Maintainability** | Shared TypeScript types, CI/CD pipeline, clean server/client separation, consistent naming |

---

## Key Engineering Decisions

| Decision | Rationale |
|----------|-----------|
| **Custom auth over Auth.js** | Full control over email verification flow, rate limiting, and security invariants |
| **SWR over React Query** | Lighter (~4KB vs ~13KB), sufficient for this use case (no mutations/infinite queries needed) |
| **Upstash Redis for rate limiting** | Serverless-compatible (REST API), works across isolated Vercel functions, atomic Lua scripts |
| **Neon over Supabase** | Standard Postgres without unnecessary services, scales to zero, built-in connection pooling |
| **JWT over DB sessions** | No DB lookup per request on serverless (avoids cold start latency), acceptable 7-day expiry |
| **Browser-side ML** | Privacy-first (no video upload), zero server cost, sub-frame latency for real-time tracking |
| **Prisma transactions for joins** | Race condition protection — prevents double-joining and balance overdraft |

---

## What I'd Improve

- Replace raw fetch with tRPC for end-to-end type safety
- Move elimination checks to a cron job (currently runs on page load)
- Add integration tests with Playwright for critical flows
- Implement WebSocket/SSE for real-time leaderboard updates
- Use XState for participation lifecycle state machine

---

## Contact

Built by **[Your Name]** — [your.email@example.com](mailto:your.email@example.com) | [LinkedIn](https://linkedin.com/in/yourprofile) | [Portfolio](https://yourportfolio.com)
