# AGENTS.md — read this first

## Start of a session, in this order

1. Read `state/now.md`.
2. Read the last three entries of `state/progress.md` (newest is last).
3. Skim `state/decisions.md`.
4. Run `git log --oneline -10` and `git status -sb`.
5. Run the fastest check that covers the area you will touch (see Commands).

Trust the files and the code over your memory of a chat. If they disagree,
the code wins — then fix the state file.

## End of a session, every time

1. Rewrite `state/now.md` (it is a snapshot, not a log).
2. Append one entry to `state/progress.md`.
3. Add any decision to `state/decisions.md`.
4. If `state/progress.md` is over 50 entries, move the oldest to
   `state/progress-archive.md`.
5. Commit the code and the state files together.

The code is not done until these files are updated. A session that leaves a
stale `state/now.md` is an unfinished session.

## What this project is

Studysheet — a homework planner for high-school students. Landing page, email
OTP auth, and a dashboard that tracks assignments and classes per signed-in
user. See `state/context.md` for stack, paths and vocabulary.

## Commands

Use `bun` as the package manager (README).

| Task | Command |
| --- | --- |
| Install | `bun install` |
| Dev server | `bun run dev` (Vite on port 5173) |
| Typecheck + build | `bun run build` (`tsc -b && vite build`) |
| Lint | `bun run lint` |
| Format | `bun run format` |

There is no test script. `bun run build` is the check to run before you
commit. It needs `src/convex/_generated`, which is gitignored: run
`npx convex dev` once in a session to generate it.

In a checkout without `.env.local` and a Convex deployment, `bun run build`
fails with `Cannot find module '@/convex/_generated/api'` and about 60 more
`error TS` lines. That is a setup gap, not a code bug. Fix the setup first; do
not stub the generated files.

Known at the last session: `bun run lint` exits 1 on 5 `react-hooks` errors
(purity and setState-in-effect) and 13 warnings. Check what is still there
before you add new ones.

## Rules for this repo

- Do not modify `src/convex/auth.ts`, `src/convex/auth.config.ts` or
  `src/convex/auth/emailOtp.ts`. Auth is provided and working.
- Do not modify `currentUser` in `src/convex/users.ts`.
- Do not change the `/* DO NOT CHANGE */` blocks in `src/index.css`, and keep
  `...authTables` in `src/convex/schema.ts`.
- Read user data only through `useAuth()` from `src/hooks/use-auth.ts`.
- Protect routes with `RequireAuth`, never with a hand-rolled redirect.
- Every Convex query and mutation must check the signed-in user
  (`getAuthUserId`) and scope rows to that user.
- Follow the README conventions: shadcn primitives, mobile responsive, no
  nested cards, no shadows, toasts for results, framer-motion animations.
- Use `@/...` imports for everything under `src`, including
  `@/convex/_generated/*`.
- Keep document ids as `Id<"table">`, not `string`.
- Do not add a test suite, CI or deploy config unless the user asks.
- Never commit `.env.local` or keys.

## Repo state to know

- The git worktree has **no remote configured**, so `git push` fails. Commit
  locally and say so; ask before adding a remote.
- `VITE_CONVEX_URL` and `CONVEX_DEPLOYMENT` come from `.env.local`, which is
  gitignored and absent in a fresh checkout. Copy `.env.example` and fill it.
