# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

Package manager is pinned: `pnpm@11.20.0` (`packageManager` field). Use `pnpm`, not npm/yarn.

```bash
pnpm dev            # next dev
pnpm build          # next build
pnpm start          # next start (needs a prior build)
pnpm lint           # bare `eslint` (flat config picks up the project)
pnpm exec tsc --noEmit   # typecheck; there is no `typecheck` script
```

No test runner is installed. If tests are added, pick the framework first — nothing is wired up.

`pnpm-workspace.yaml` only exists to block postinstall builds (`sharp`, `unrs-resolver`); this is not a monorepo.

## State of the repo

Untouched `create-next-app` scaffold (single commit). `app/page.tsx` is still the Next.js splash screen, `app/layout.tsx` metadata still says "Create Next App". The regex-generator product does not exist yet — expect to create the first real files rather than fit into existing structure.

## Architecture

- **Next.js 16.3.0 App Router**, React 19.2.8, TypeScript strict. No `pages/`, no `src/` — `app/` sits at the repo root.
- **Generated route types.** Layout and page props come from globals emitted into `.next/types` — `app/layout.tsx` uses `LayoutProps<"/">`, not a hand-written props interface. Use `LayoutProps<"/route">` / `PageProps<"/route">` for new routes; these regenerate on `next dev`/`next build`, so a fresh clone will show type errors until one of those has run once.
- **Tailwind v4, CSS-first.** No `tailwind.config.*` exists and none should be added. Theme tokens live in `@theme inline` inside `app/globals.css`; wiring is `@import "tailwindcss"` plus the `@tailwindcss/postcss` plugin in `postcss.config.mjs`. Dark mode is `prefers-color-scheme`-driven CSS variables (`--background`/`--foreground`) combined with Tailwind `dark:` utilities.
- **Fonts** are `next/font/google` (Geist, Geist Mono) exposed as `--font-geist-sans` / `--font-geist-mono` CSS variables on `<html>`, mapped to Tailwind's `--font-sans` / `--font-mono` in `globals.css`. Note `globals.css` currently hardcodes `font-family: Arial...` on `body`, which overrides the Geist wiring unless a `font-sans` class is applied.
- **Import alias** `@/*` resolves to the repo root (`tsconfig.json` paths).

Version note: this Next.js is newer than the model's training data. Before writing routing, caching, or config code, read the matching guide under `node_modules/next/dist/docs/` (`01-app/` for App Router, `03-architecture/`).
