# NM-Tech Agency Website

A premium dark-themed agency website for NM-Tech / Midnight Galaxy — featuring a 3D particle scene, animated preloader, services hub with plans modal, and a superadmin dashboard.

## Run & Operate

- `pnpm --filter @workspace/nm-tech run dev` — run the frontend (port 24699, preview at `/`)
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, preview at `/api`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 18 + Vite + Tailwind CSS v4 + Three.js + Framer Motion
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth for API contracts)
- `lib/db/src/schema/` — Drizzle schema files (software, software-plans, purchase-requests, contact-requests)
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/nm-tech/src/` — React frontend
  - `pages/Home.tsx` — Main landing page (hero, about, services hub, contact)
  - `pages/AdminPage.tsx` — Superadmin dashboard
  - `components/ParticleScene.tsx` — Three.js 3D particle animation
  - `components/Preloader.tsx` — Animated loading screen

## Architecture decisions

- WebGL graceful degradation: ParticleScene detects WebGL support before initializing; falls back to CSS gradient nebula when unavailable (e.g., headless/sandbox environments)
- Admin auth is a simple email-check stored in localStorage (hardcoded superadmin email: `nawazhero5@gmail.com`) — no full auth system needed
- Three.js particle scene uses Fibonacci sphere distribution and transitions to starfield on scroll past 15% progress
- All API routes validate inputs and outputs using Orval-generated Zod schemas from `@workspace/api-zod`

## Product

- **Home page**: Animated preloader → Hero section with 3D particle nebula → About section with stats → Services Hub with software cards and plans modal → Contact form + footer
- **Admin dashboard** (`/admin`): Protected by email check; tabs for Messages, Purchase Requests, Software Manager (CRUD), Plans Manager (CRUD)

## User preferences

- Pure black (#000000) background with electric blue (#0066ff) accent throughout
- Inter font from Google Fonts
- No emojis in UI

## Gotchas

- `dark` cannot be used as a Tailwind utility class in `@apply` (it's a variant, not a utility) — the body is permanently dark-themed via `:root` CSS variables
- Google Fonts `@import url(...)` MUST be the very first line in `index.css` before `@import "tailwindcss"`
- Three.js requires `three` and `@types/three` as devDependencies in `@workspace/nm-tech`
- The `price` column in `software_plans` is Drizzle `numeric` — always `parseFloat()` it when returning from routes

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
