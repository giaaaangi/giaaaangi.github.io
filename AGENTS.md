# AGENTS.md

Personal portfolio site. Early stage: the Nuxt 4 app is still the untouched starter (`app/app.vue` renders `<NuxtWelcome />`), while the real design lives as standalone HTML mockups in `mockup/`.

## Commands

| Task | Command |
| --- | --- |
| Dev server | `npm run dev` |
| Lint + typecheck (the done gate) | `npm run check` |
| Production build | `npm run build` or `npx nuxt build --preset github_pages` |
| Static generation | `npm run generate` |
| Preview built site | `npm run preview` |

- There are **no tests** — no test runner is installed. Verification is `npm run check`.
- npm only (a `package-lock.json` exists; CI uses `npm ci`).
- If `eslint` or typecheck fails on missing `.nuxt` configs, run `npx nuxt prepare` first.

## CI / deploy gate

`.github/workflows/deploy.yml` runs on every push to `main`: `npm ci` → `npm run check` → build with the `github_pages` preset → deploy `.output/public` to GitHub Pages.

- **Pushing to `main` deploys immediately.** Make sure `npm run check` passes locally before pushing.
- It is a user site (`<user>.github.io`): do **not** set `NUXT_APP_BASE_URL`. The workflow comments explain when that changes.

## Structure and boundaries

- `app/` — Nuxt 4 source (srcDir is `app/`): `app/app.vue`, `app/assets/css/main.css`.
- `mockup/` — **not part of the Nuxt app.** Each file is a single standalone HTML design mockup; they are excluded from ESLint (`eslint.config.mjs` ignores `mockup/**`). Don't lint, typecheck, or "fix" them as app code.
- `mockup/CONTENT-SPEC.md` — source of truth for all site copy, nav/section skeleton, and design tokens (colors, VT323 font). When writing app content or mockup text, follow it instead of inventing copy. `mockup/final.html` is the chosen design direction.
- `public/` — served as-is.
- `dist` is a local symlink to `.output/public` (both gitignored build output). Don't commit or edit either.

## Toolchain quirks

- **Generated files:** `.nuxt/`, `.output/` are generated. Root `tsconfig.json` is only references into `.nuxt/*` — never edit it; typecheck config comes from `nuxt prepare` / the dev server.
- **ESLint:** `eslint.config.mjs` extends the generated `.nuxt/eslint.config.mjs` (`@nuxt/eslint` module). It only works after `nuxt prepare` has run.
- **Tailwind v4:** no Tailwind config file — CSS-first via `@import "tailwindcss"` in `app/assets/css/main.css`, wired through `@tailwindcss/vite` in `nuxt.config.ts`.
- **i18n:** `@nuxtjs/i18n` is enabled with locales `en` (default) and `it`. New pages/components should account for both locales.
- **Icons:** use `@nuxt/icon` (`<Icon name="...">`); do not inline SVGs unless asked. Note: `@nuxt/ui` is **not** installed, so there is no `UIcon`.

## Conventions observed

- Node 24 in CI; keep local work compatible.
- Commit messages so far follow Conventional Commits (`feat: ...`).
- Keep changes verifiable with `npm run check`; that is the only automated gate that exists.