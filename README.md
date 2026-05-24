# ETEST Compass

[![CI](https://github.com/quan3107/PhoFilledHackersProject/actions/workflows/ci.yml/badge.svg)](https://github.com/quan3107/PhoFilledHackersProject/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-0d9488.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000.svg)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6.svg)](https://www.typescriptlang.org/)

An AI-assisted US university admissions advisor built for **ETEST** (`PhoFilledHackersProject`). ETEST Compass pairs a multi-turn student intake chatbot with a **deterministic Reach / Target / Safety recommendation engine** backed by a curated, source-verified university catalog and human counselor handoff.

[Architecture](#architecture) · [Features](#features) · [Monorepo Structure](#monorepo-structure) · [Quick Start](#quick-start) · [Curated Ingest](#curated-school-ingest) · [Testing & QA](#testing--pre-deploy-gate)

---

## Architecture

A core design principle of ETEST Compass is **separating deterministic scoring from LLM explanations** so the model never invents schools, tuition figures, or admissions criteria:

```mermaid
flowchart LR
    Curate["Curated Catalog\n(52+ US Universities\nSource-Backed JSON)"]
    Review["Internal QA Review\n(draft -> publishable)"]
    Intake["Multi-Turn LLM Intake\n(Structured Student Profile)"]
    Engine["Deterministic Scoring Engine\n(Shortlist + Reach/Target/Safety)"]
    Explain["LLM Explanation Layer\n(Grounded Reasoning & Next Steps)"]
    UI["Next.js 16 Web App\n(Student Dashboard & Counselor Handoff)"]

    Curate --> Review
    Review --> Engine
    UI --> Intake
    Intake --> Engine
    Engine --> Explain
    Explain --> UI
```

---

## Features

- **Multi-Turn Admissions Intake:** Conversational onboarding extracts structured academic, testing, budget, and major preferences into persistent PostgreSQL profiles (supporting both current and projected student states).
- **Deterministic Fit Scoring:** Evaluates only published catalog records (`validationStatus = "publishable"`) to compute transparent **Reach**, **Target**, and **Safety** classifications with reproducible score breakdowns.
- **Grounded LLM Explanations:** Explains shortlisted schools, trade-offs, and actionable next steps strictly from stored catalog facts and source provenance.
- **Curated School Ingestion & QA:** CLI workflow (`@phofilledhackers/ingest`) for validating, reviewing, and importing source-backed university profiles (`data/curated-schools/`).
- **Authentication & Counselor Handoff:** Better Auth integration with Google and Facebook OAuth (plus a local dev auth flag for zero-OAuth local development) and smooth transition from AI intake to human ETEST counselors.

---

## Tech Stack

| Layer              | Technologies                                                                                              |
| :----------------- | :-------------------------------------------------------------------------------------------------------- |
| **Web App**        | Next.js 16, React 19, TypeScript 5.9                                                                      |
| **Monorepo**       | Turborepo, npm workspaces                                                                                 |
| **Database**       | PostgreSQL, Drizzle ORM (`drizzle-orm`, `drizzle-kit`)                                                    |
| **Authentication** | Better Auth (Google & Facebook OAuth + local dev bypass)                                                  |
| **AI & Data**      | OpenAI API, source-backed curated university catalog (52+ schools)                                        |
| **Quality & CI**   | ESLint, Prettier, Husky + `lint-staged`, TypeScript strict checks, Playwright E2E, GitHub Actions, Vercel |

---

## Monorepo Structure

```text
.
├── apps/
│   ├── student-onboarding/   # Next.js 16 student onboarding & recommendation web app (port 3001)
│   └── ingest/               # Offline catalog import & curated-school CLI (@phofilledhackers/ingest)
├── packages/
│   ├── api-contracts/        # Shared request/response contracts (@etest/api-contracts)
│   ├── auth/                 # Better Auth configuration & session helpers (@etest/auth)
│   ├── backend-data/         # Shared domain data access & recommendation logic (@etest/backend-data)
│   ├── catalog/              # Catalog validation, schema & provenance rules (@etest/catalog)
│   └── db/                   # Drizzle schema, client & migrations (@etest/db)
├── data/curated-schools/     # Source-backed curated US university artifacts
├── docs/                     # PRD, recommendation layer spec, curation runbook & design tokens
└── .github/workflows/ci.yml  # Format, lint, typecheck, test, build & Playwright QA pipeline
```

---

## Quick Start

### Prerequisites

- **Node.js >= 22.22.1** (see `.nvmrc`) and **npm >= 11.15.0**
- **PostgreSQL** database for the full backend path

### 1. Install Dependencies

```bash
npm ci
```

### 2. Configure Environment Variables

For fast local UI development without configuring OAuth providers, enable the local-only auth path:

```dotenv
STUDENT_ONBOARDING_AUTH_DEV=true
```

For the full backend path, set the required environment variables:

| Variable                                            | Required | Purpose                                             |
| :-------------------------------------------------- | :------: | :-------------------------------------------------- |
| `DATABASE_URL`                                      |   Yes    | PostgreSQL connection string                        |
| `BETTER_AUTH_SECRET`                                |   Yes    | Secret key for Better Auth sessions                 |
| `BETTER_AUTH_URL`                                   |   Yes    | Base URL for auth callbacks                         |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`         |   Yes    | Google OAuth credentials                            |
| `FACEBOOK_CLIENT_ID` / `FACEBOOK_CLIENT_SECRET`     |   Yes    | Facebook OAuth credentials                          |
| `OPENAI_API_KEY`                                    |   Yes    | OpenAI API key for intake and grounded explanations |
| `BRIGHT_DATA_API_KEY` / `BRIGHT_DATA_ZONE`          | Optional | Legacy scraping / ingest fallback                   |
| `BRIGHT_DATA_BROWSER_WSS` / `USERNAME` / `PASSWORD` | Optional | Optional browser fallback for ingest                |
| `INGEST_SCHOOL_SLUG`                                | Optional | Target slug for single-school ingest runs           |

### 3. Run Database Migrations

```bash
npm --workspace @etest/db run build
npm --workspace @etest/db run migrate
```

### 4. Start the Web App

```bash
npm --workspace student-onboarding run dev
```

Open [http://localhost:3001](http://localhost:3001) to access the student onboarding and recommendation app.

---

## Curated School Ingest

Curated artifacts let reviewers verify source-backed university data before importing it into the catalog:

```bash
# Pick the next school in the curation queue and generate a curation prompt
npm --workspace @phofilledhackers/ingest run curate -- next
npm --workspace @phofilledhackers/ingest run curate -- prompt <school-slug>

# Validate and import a reviewed school artifact
npm --workspace @phofilledhackers/ingest run curate -- validate data/curated-schools/<school-slug>.json
npm --workspace @phofilledhackers/ingest run import:curated -- data/curated-schools/<school-slug>.json
```

To run the configured single-school ingest slice:

```bash
npm --workspace @phofilledhackers/ingest run build
npm --workspace @phofilledhackers/ingest run start -- --school <school-slug>
```

---

## Testing & Pre-Deploy Gate

CI (`.github/workflows/ci.yml`) enforces the full quality gate on every push and pull request:

```bash
npm ci
npm run format:check
npm run lint
npm run typecheck
npm test
npm run build
npm run qa
```

Vercel builds the `student-onboarding` deployment through Turborepo:

```bash
npm run build -- --filter=student-onboarding...
```

---

## Documentation & Contributing

| Document                                                   | Description                                                |
| :--------------------------------------------------------- | :--------------------------------------------------------- |
| [Product Requirements (PRD)](docs/PRD.md)                  | Product goals, user flows, and scope                       |
| [Recommendation Layer Spec](docs/recommendation-layer.md)  | Canonical catalog -> scoring -> explanation architecture   |
| [School Curation Runbook](docs/school-curation-runbook.md) | Step-by-step workflow for verifying and publishing schools |
| [Backend Sprint Notes](docs/backend_sprint.md)             | Backend milestones and integration notes                   |
| [Contributing Guide](CONTRIBUTING.md)                      | Branching, code style, and PR guidelines                   |

---

## License

Distributed under the [MIT License](LICENSE).
