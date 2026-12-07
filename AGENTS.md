# AGENTS.md

## Project

WorkBot — Next.js (App Router), TypeScript, Tailwind CSS, `src/` directory.
Package manager: pnpm.

## Commands

- `pnpm dev` — start dev server
- `pnpm build` — production build
- `pnpm check` — ESLint (`--max-warnings 0`), Prettier, `tsc --noEmit`, `next build`
- `pnpm lint` — ESLint only
- `pnpm format` — Prettier only
- `pnpm typecheck` — TypeScript only

## Conventions

- **File locations:** routes in `src/app/`, components in `src/components/`, UI primitives in `src/components/ui/`.
- **Rendering:** Server Components by default; add `'use client'` only when interactivity is needed.
- **Environment:** one module reads `process.env`; do not scatter env reads across the codebase.
- **Formatting:** run Prettier over generated shadcn/ui files (button, card) in the commit that adds them.

## Pull Request workflow

1. Branch from `main`
2. Implement changes
3. Run `pnpm check` locally (it must pass)
4. Open a PR; Vercel deploys a preview
5. Review on preview, then merge to `main` (production deploy)

## Cline notes

- Use `pnpm`, not `npm`.
- Run shell commands in the integrated terminal.
- Follow existing patterns in `src/` before creating new files.
- Run `pnpm check` after completing a feature and before opening a PR.
