# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start dev server at http://localhost:3000
npm run build    # Production build
npm run start    # Start production server (requires build first)
npx tsc --noEmit # Type-check without emitting files
```

No test runner or linter is configured yet.

## Architecture

**Next.js 16 with App Router** — this version has breaking changes from earlier Next.js versions. Before writing any Next.js-specific code, check `node_modules/next/dist/docs/` for the current API. Do not rely on training-data knowledge of Next.js conventions.

**Entry points:**
- `app/layout.tsx` — root layout, wraps all pages; sets Geist font CSS variables and global metadata
- `app/globals.css` — global styles and Tailwind theme configuration
- `app/page.tsx` — home route (`/`)

**Tailwind v4** — uses CSS-based configuration instead of `tailwind.config.js`. Theme tokens are defined with `@theme inline` in `app/globals.css`. To extend the theme (colors, fonts, spacing), add variables under `@theme inline` in that file — do not create a `tailwind.config.js`.

**Path alias** — `@/*` resolves to the project root. Use `@/app/...`, `@/components/...`, etc. for imports.

**TypeScript** — strict mode is on. No `any` casts without justification.
