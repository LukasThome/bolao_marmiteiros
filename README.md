# Bolão dos Marmiteiros 🏆

[![CI](https://github.com/LukasThome/bolao_marmiteiros/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/LukasThome/bolao_marmiteiros/actions/workflows/ci.yml)

A World Cup prediction pool for a group of friends: players submit score predictions before kick-off, results sync automatically from a football API, and the ranking and prize split update on their own. Built for the 2026 World Cup and deployed on Vercel.

**Live:** https://bolao-dos-marmiteiros.vercel.app

Real people put real money on the ranking, so the scoring rules, the prediction deadline and the result sync had to be right. That's where the testing effort went.

---

## Quality engineering

| What | How |
|---|---|
| **Specs first** | 28 Gherkin scenarios across 5 features ([`docs/features/`](docs/features/)) written as acceptance criteria before implementation: auth, predictions, ranking, admin, scoring |
| **Unit and component tests** | **138 tests** in 19 files (Vitest + Testing Library) |
| **Coverage** | 95% statements / 86% branches, with a CI gate at 80% lines, functions and statements and 75% branches |
| **CI** | GitHub Actions on every push and PR to `main`/`develop`: install, type check, tests with coverage gate |
| **Static analysis** | SonarCloud configuration in [`sonar-project.properties`](sonar-project.properties) |

The highest-risk logic has the densest tests:

- **Scoring** ([`pontuacao.test.ts`](src/features/boloes/lib/pontuacao.test.ts), [`score.test.ts`](src/features/boloes/lib/score.test.ts)): exact score (10), correct result (5), miss (0), home/away/draw outcomes, inverted scores, and points piling up across many predictions
- **Prediction deadline** ([`lockTime.test.ts`](src/features/boloes/lib/lockTime.test.ts)): predictions lock 1 hour before the earliest match or at the round deadline, whichever comes first
- **Result sync** ([`syncResultados.test.ts`](src/features/boloes/lib/syncResultados.test.ts)): only finished matches are scored, a fallback provider takes over when the primary football API fails, and one failing round doesn't abort the whole sync
- **Audit trail** ([`auditoria.test.ts`](src/features/boloes/lib/auditoria.test.ts)): every point movement goes into a ledger with a running balance, and a reconciliation check flags any member whose balance doesn't add up
- **Access control** ([`role-guard.test.ts`](src/lib/role-guard.test.ts)): admin-only routes reject regular players
- **Passwords** ([`password.test.ts`](src/features/auth/lib/password.test.ts)): PBKDF2 + salt hashing and verification

The Gherkin specs are documentation and acceptance criteria. They are not wired to an automated E2E runner yet.

## Scoring rules

| Prediction | Points |
|---|---|
| Exact score | **10** |
| Correct draw (the match was a draw and the player predicted a draw) | **5** |
| Correct winner, wrong score | **5** |
| Wrong | **0** |

**Ties in the ranking:** when players finish with the same points, the prizes for the tied positions are added together and split equally among them.

---

## Stack

Next.js 16 (App Router) · NextAuth v5 (email + password, PBKDF2 + salt) · Prisma 6 + MongoDB Atlas · Tailwind CSS v4 · Resend (password reset e-mails) · Vitest

## Run it locally

```bash
npm install
cp .env.example .env.local
npm run dev            # http://localhost:3000
```

Minimum variables (no external services):

```env
DEV_USER_EMAIL="dev@bolao.local"
DEV_USER_NAME="Dev User"
NEXTAUTH_SECRET="any-long-random-string"
NEXTAUTH_URL="http://localhost:3000"
DATABASE_URL="mongodb+srv://<user>:<password>@<cluster>.mongodb.net/<dbname>?retryWrites=true&w=majority"
```

For production, also set:

```env
RESEND_API_KEY="re_..."                                       # password reset e-mails
RESEND_FROM="Bolão dos Marmiteiros <noreply@your-domain.com>" # optional
```

Seed the database:

```bash
npm run db:push    # sync the schema
npm run db:seed    # sample pool and matches
```

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Development server (Turbopack) |
| `npm run build` | Production build |
| `npm run test` | Unit and component tests |
| `npm run test:coverage` | Tests with the coverage gate |
| `npm run typecheck` | TypeScript without emitting |
| `npm run lint` | ESLint |
| `npm run db:generate` / `db:push` / `db:seed` | Prisma client / schema sync / seed |

## Project structure

```
src/
  app/            # App Router pages and API route handlers
  features/       # Feature modules: admin, auth, boloes (components + lib + tests)
  components/     # Shared components
  lib/            # Auth, Prisma, role guard, utilities
  types/          # Type augmentations (NextAuth)
prisma/           # Schema and seed
scripts/          # Admin and seed scripts
docs/             # Architecture, requirements, plans, Gherkin features
```

More detail in [`docs/`](docs/): [architecture](docs/ARCHITECTURE.md), [requirements](docs/REQUIREMENTS.md), [deployment](docs/DEPLOYMENT.md), [setup](docs/SETUP.md). Contribution rules are in [`CONTRIBUTING.md`](CONTRIBUTING.md).
