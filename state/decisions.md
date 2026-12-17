# Decisions

Append only, newest last. One entry per decision. Status is `open`, `settled`
or `superseded`.

## 2026-12-14 — Keep project context in state files

Decision: this repo keeps its working context in `state/now.md`,
`state/progress.md`, `state/decisions.md` and `state/context.md`, read at the
start of every session.

Why: a chat history is not available to the next session. The repo has real
rules (`README.md`, read-only auth files) that a session forgets otherwise.

Rejected: rely on `README.md` alone (it has no status or history); one long
`NOTES.md` (mixes facts, plans and history, so it rots).

Status: settled.

## 2026-12-14 — `bun run build` is the check

Decision: use `bun run build` (`tsc -b && vite build`) as the default check
before a commit. No test suite is added.

Why: `package.json` has no test script, and the build runs the TypeScript
compiler over the app. Adding tests was not requested.

Rejected: adding vitest and a first test file (extra dependency and scope);
relying on `bun run lint` only (it does not typecheck).

Status: settled.
