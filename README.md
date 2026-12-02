# Content Analyzer SaaS

An AI-powered content quality analyzer, built as a complete SaaS product: a web dashboard for writers and a metered public REST API for developers.

**[Live demo →](https://content-analyzer-saas.vercel.app)**

Paste an article and get a readability score, an SEO score, keyword density and concrete suggestions for improvement. Every analysis is stored, so users can track their history and usage.

## Features

- **AI analysis:** readability and SEO scoring, keyword density and improvement suggestions, with token use and processing time recorded per request.
- **Public REST API (v1):** `POST /api/v1/analyze`, `POST /api/v1/batch-analyze`, `GET /api/v1/usage` and `GET /api/v1/health`.
- **API keys done properly:** keys are hashed at rest and shown only by prefix and last four characters, with production and testing environments, expiry, revocation and optional IP allow-lists.
- **Rate limiting and quotas:** per-key limits per minute, day and month in Redis, plus per-plan monthly quotas.
- **Subscriptions:** Free, Pro, Business and three API tiers, sold through Polar.sh checkout, a customer portal and webhooks.
- **Outgoing webhooks:** users register endpoints and receive signed event notifications.
- **Dashboard:** analysis history, API usage charts, key management, webhooks and settings.
- **Auth:** Clerk, with user records kept in sync through Clerk webhooks (verified with Svix).

## Tech stack

| Layer | Tools |
|---|---|
| App | Next.js (App Router), React, TypeScript, Tailwind, shadcn/ui, TanStack Query, React Hook Form + Zod |
| Data | PostgreSQL + Prisma, Upstash Redis (rate limiting and caching) |
| Auth and billing | Clerk, Polar.sh |
| AI | LLM provider behind a small adapter (`src/lib/ai`), with prompt templates and response parsers |
| Email | Resend |

## Project structure

```
src/app/(marketing)     landing page
src/app/dashboard       history, api-keys, api-usage, webhooks, settings
src/app/api/v1          public, API-key authenticated endpoints
src/app/api/internal    dashboard endpoints (session authenticated)
src/app/api/webhooks    Clerk + Polar webhook receivers
src/lib/api             auth, rate limiter, error and response helpers
src/lib/ai              LLM client, prompts, parsers
src/lib/webhooks        outgoing webhook signing and delivery
prisma/schema.prisma    users, analyses, API keys, usage logs, webhook endpoints
```

## Running locally

```bash
npm install
# create .env.local with DATABASE_URL plus Clerk, Polar, Upstash and AI provider keys
npx prisma migrate dev
npm run dev
```
