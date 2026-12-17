# Context — stable facts

Edit in place. Never append. Only facts that stay true between sessions.

## What this is

`Studysheet` — a homework planner for high-school students. A public landing
page sells it, email OTP auth signs people in, and `/dashboard` tracks each
student's assignments and classes.

## Stack

- Vite 7 + React 19 + TypeScript 5.9 (`package.json`).
- React Router 7. Import from `react-router`, not `react-router-dom` (README).
- Tailwind v4 with oklch color tokens, shadcn/ui primitives, lucide icons.
- Convex for database and backend; Convex Auth with email OTP and anonymous.
- framer-motion for animation, date-fns for dates, sonner for toasts,
  next-themes for light/dark.
- Package manager: bun (`bun.lock`). `package-lock.json` is also present.

## Commands

- Install: `bun install`
- Dev: `bun run dev` — Vite, port 5173
- Build: `bun run build` — `tsc -b && vite build`
- Lint: `bun run lint` — `eslint .`
- Format: `bun run format` — `prettier --write .`
- No test script in `package.json`.

## Entry points

- `index.html` — loads `/src/main.tsx`, sets the title and fonts, applies the
  saved theme before paint.
- `src/main.tsx` — router, providers, error boundaries. Routes: `/`, `/auth`,
  `/dashboard`, `*`.
- `src/pages/Landing.tsx`, `src/pages/Auth.tsx`, `src/pages/Dashboard.tsx`.
- `src/convex/schema.ts` — tables `users`, `classes`, `assignments` plus auth
  tables.
- `src/convex/assignments.ts`, `src/convex/classes.ts` — all data changes.
- `src/lib/homework.ts` — pure helpers: grouping by due date, due labels,
  priority order, class colors.
- `main.ts` — Deno server that serves `dist/` with a Hono SPA fallback.

## Words

- **Assignment** — one homework item, quiz or project. Table `assignments`.
- **Class** — a school subject or period. Table `classes`. Has a color.
- **Group** — the due-date bucket of an assignment: overdue, today, tomorrow,
  week, later, someday, done (`GROUPS` in `src/lib/homework.ts`).
- **Priority** — `low` | `medium` | `high`.
- **Quick add** — the one-line form at the top of the dashboard.
- **Workload** — count of open items per day for the next 7 days.
- **Generated files** — `src/convex/_generated/`, made by Convex, gitignored.

## Environment

- `.env.local` holds `VITE_CONVEX_URL` and `CONVEX_DEPLOYMENT`. It is
  gitignored and not in the repo; `.env.example` lists the names.
- Convex server env: `JWKS`, `JWT_PRIVATE_KEY`, `SITE_URL` (README).
- `VLY_INTEGRATION_KEY` and `VLY_INTEGRATION_BASE_URL` power
  `@vly-ai/integrations` (`integrations.md`). Not used by app code yet.

## Do not touch

- `src/convex/auth.ts`, `src/convex/auth.config.ts`,
  `src/convex/auth/emailOtp.ts` — provided auth, marked read-only.
- `currentUser` in `src/convex/users.ts`.
- `/* DO NOT CHANGE */` blocks in `src/index.css`; `...authTables` in the
  schema.
- `src/components/ui/*` — shadcn primitives. Restyle through tokens in
  `src/index.css`, not by rewriting them.

## Links

- Convex docs: https://docs.convex.dev
- Convex Auth docs: https://labs.convex.dev/auth
- shadcn/ui: https://ui.shadcn.com
- Tailwind v4: https://tailwindcss.com/docs
