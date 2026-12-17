# Progress

Append only, newest last. One short entry per session: what changed, how it
was checked (command and result), what failed and why, what is next. Keep the
newest 50 entries here; move older ones to `state/progress-archive.md`.

## 2026-12-14 — Setup: state files and rule book

Changed: added `AGENTS.md` and `state/now.md`, `state/progress.md`,
`state/decisions.md`, `state/context.md`. No application code touched.

Checked:

- Read `README.md`, `package.json`, `src/main.tsx`, `src/convex/*`,
  `src/lib/homework.ts`, `src/pages/*`, `src/components/homework/*`,
  `src/index.css`. Stack and commands below come from those files.
- `bun install` → 390 packages, exit 0.
- `bun run build` → exit 2, 61 `error TS`. Every error points at the missing
  `@/convex/_generated/api` and `.../dataModel` imports (and the implicit
  `any` they cause).
- `bun run lint` → exit 1, 5 errors and 13 warnings. The errors are
  `react-hooks/purity` in `src/pages/Dashboard.tsx:128` and
  `src/components/ui/sidebar.tsx:611`, and setState-in-effect in
  `src/components/homework/AssignmentDialog.tsx:73`,
  `src/components/ui/carousel.tsx:96` and `src/hooks/use-mobile.ts:14`.
  Pre-existing; not fixed here because this session must not change app code.
- `npx convex codegen` → fails: "No CONVEX_DEPLOYMENT set".

Failed: generating the Convex types. There is no `.env.local` and no
deployment, so the codegen step cannot run in this sandbox. Until it does, the
typecheck part of `bun run build` cannot pass.

Next: fill `.env.local` (`CONVEX_DEPLOYMENT`, `VITE_CONVEX_URL`), run
`npx convex dev` once to create `src/convex/_generated/`, then run
`bun run build` and record the true result. Also decide on the 5 lint errors
and on adding a git remote.
