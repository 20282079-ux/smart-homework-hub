# Now

Last updated: 2026-12-14.

## Goal

Studysheet: a homework planner for high-school students. Landing page, email
OTP sign-in, and a dashboard that tracks each student's assignments and
classes in the cloud.

## Status

working

The v1 feature set exists in the code: landing page, auth, dashboard with
quick add, filters, per-class progress and a 7-day workload chart, backed by
Convex tables `classes` and `assignments`. Nothing has been verified by a
passing build in this checkout, because the Convex generated types are
missing.

## Current step

Setup session done. The state files and `AGENTS.md` are in place and
committed. No application code was changed.

## Next action

Create `.env.local` from `.env.example` with a real `CONVEX_DEPLOYMENT` and
`VITE_CONVEX_URL`, run `npx convex dev` once to generate
`src/convex/_generated/`, then run `bun run build`. Only then is the build
check meaningful.

## Blocker

- No Convex deployment is configured here, so `npx convex codegen` fails with
  "No CONVEX_DEPLOYMENT set". `src/convex/_generated/` is gitignored, so a
  fresh checkout cannot typecheck.
- The git worktree has no remote configured. `git push` fails.

## Invariants — do not change

- The auth files (`src/convex/auth.ts`, `auth.config.ts`, `auth/emailOtp.ts`)
  and `currentUser` in `src/convex/users.ts` stay as they are.
- Every query and mutation scopes rows by the signed-in user.
- `Auth` stays at `/auth`, and `/dashboard` stays behind `RequireAuth`.
- The style rules in `README.md` hold: shadcn primitives, mobile responsive,
  no nested cards, no shadows, toasts for results.
- `src/index.css` `/* DO NOT CHANGE */` blocks stay untouched.
- The five state files stay five. Keep `state/now.md` under 60 lines.
