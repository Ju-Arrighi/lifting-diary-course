# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

```bash
npm run dev      # Start development server (localhost:3000)
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

No test runner is configured yet.

## Architecture

This is a Next.js 16 app using the App Router (`src/app/`). Key details:

- **Routing**: File-based via `src/app/` — layouts in `layout.tsx`, pages in `page.tsx`
- **Styling**: Tailwind CSS v4 (uses `@import "tailwindcss"` syntax, not `@tailwind` directives)
- **Path alias**: `@/*` maps to `./src/*`
- **Fonts**: Geist Sans/Mono loaded via `next/font/google` in the root layout

Tailwind v4 and Next.js 16 have significant API changes from prior versions — check `node_modules/next/dist/docs/` before using any Next.js APIs.
