# Next.js App Router Boilerplate

A starter built on **Next.js 16 + App Router** with **TypeScript**, **Tailwind CSS v4**, **shadcn/ui**, and quality tooling out of the box.

## What's included

- Next.js 16 App Router with server/client component examples
- React 19 + TypeScript strict mode
- Tailwind CSS v4 + `prettier-plugin-tailwindcss`
- shadcn/ui (Radix-based) components
- ESLint 9 flat config + import sorting + Prettier
- Husky + lint-staged pre-commit checks
- CI workflow for lint, typecheck, and build
- Sample API route: `GET /api/health`
- Agentation visual feedback toolbar in development

## Tech stack

Versions below reflect the committed [npm lockfile](package-lock.json).

| Area            | Packages                                                                                     |
| --------------- | -------------------------------------------------------------------------------------------- |
| Framework       | Next.js 16.5.1 with the App Router                                                           |
| React           | React and React DOM 19.2.4                                                                   |
| Language        | TypeScript 5.9.3 in strict mode                                                              |
| UI              | Tailwind CSS 4.2.2, shadcn CLI 4.24.1, Radix UI 1.8.4, Lucide React 1.91.0                   |
| Quality         | ESLint 9.39.5, `eslint-config-next` 16.5.1, Prettier 3.10.2, Husky 9.1.7, lint-staged 17.7.0 |
| Visual feedback | Agentation 3.1.2 in development                                                              |

## Prerequisites

- Use Node.js **24.11.1**, pinned in [`.nvmrc`](.nvmrc). Run `nvm install && nvm use` if you use nvm.
- The locked version of lint-staged requires Node.js **22.22.1 or later**.
- Use npm for installs in this repository. `npm ci` installs the locked dependencies.

### Use This As a Template

You can bootstrap a new project using this repository as a Next.js template.

> Note: Run these commands in an empty folder (or use a new folder name instead of `.`).

**npm**

```bash
npx create-next-app@latest . -e https://github.com/tunicalabs-media/nextjs-boilerplate
```

**yarn**

```bash
yarn create next-app . -e https://github.com/tunicalabs-media/nextjs-boilerplate
```

**pnpm**

```bash
pnpm create next-app . -e https://github.com/tunicalabs-media/nextjs-boilerplate
```

**bun**

```bash
bunx create-next-app@latest . -e https://github.com/tunicalabs-media/nextjs-boilerplate
```

### Installation

1. Clone the repository
2. Install dependencies:

```bash
npm ci
```

`npm ci` uses the committed lockfile and the repository’s `.npmrc` (`legacy-peer-deps=true`). The `prepare` script installs Husky Git hooks.

### Development

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view your application.

## Example routes

| Route         | Purpose                                                                     |
| ------------- | --------------------------------------------------------------------------- |
| `/`           | Boilerplate landing page                                                    |
| `/dashboard`  | Server Component fetching six demo posts from JSONPlaceholder               |
| `/examples`   | Client Component with a counter, media-query hook, and client-side fetching |
| `/api/health` | JSON health response with status, timestamp, and process uptime             |

The dashboard and client examples depend on JSONPlaceholder. The dashboard currently has no data fallback, so an unavailable API can fail rendering or prerendering during a build. The root layout also loads Google fonts through `next/font/google`, which requires network access during a build.

## Environment configuration

Local development works with the defaults in `src/constants.ts`. To override them, create `.env.local` at the repository root:

```dotenv
NEXT_PUBLIC_APP_NAME="Next.js Boilerplate"
NEXT_PUBLIC_APP_URL=http://localhost:3000
API_BASE_URL=http://localhost:3000
```

| Variable               | Current use                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------- |
| `NEXT_PUBLIC_APP_NAME` | Exports `APP_NAME`; not yet connected to the layout metadata                       |
| `NEXT_PUBLIC_APP_URL`  | Exports `APP_URL`; not yet connected to the layout metadata                        |
| `API_BASE_URL`         | Base URL for the `apiFetcher` helper; does not change the JSONPlaceholder demo URL |

The root layout currently hardcodes its metadata URL and branding. Setting these environment variables alone does not update that metadata.

## Available scripts

- `npm run dev` — start development server
- `npm run build` — create production build
- `npm run start` — start production server
- `npm run lint` — run ESLint
- `npm run lint:fix` — run ESLint and apply safe fixes
- `npm run typecheck` — run TypeScript type checks
- `npm run format` — format with Prettier
- `npm run format:check` — verify formatting only
- `npm run prepare` — install Husky Git hooks (also runs during dependency installation)

## Project structure

```text
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   └── health/route.ts     # Route Handler example
│   │   ├── dashboard/             # Server example and loading UI
│   │   ├── examples/              # Client example and route metadata layout
│   │   ├── error.tsx               # Segment error boundary
│   │   ├── global-error.tsx        # Root-level error UI
│   │   ├── loading.tsx             # Route loading UI
│   │   ├── not-found.tsx           # 404 UI
│   │   ├── layout.tsx              # Root layout
│   │   └── page.tsx                # Landing page
│   ├── components/
│   │   ├── shared/                 # App-level shared UI
│   │   └── ui/                     # shadcn/ui components
│   ├── constants.ts               # Environment defaults and breakpoints
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   └── types/
├── public/                         # Static assets
└── components.json                 # shadcn/ui configuration
```

## Development conventions in this boilerplate

- Use the `@/*` import alias from `tsconfig.json`
- Prefer Server Components by default; add `'use client'` only when needed
- Keep API endpoints in `src/app/**/route.ts`
- Keep shared UI in `src/components`, domain logic in `src/services`/`src/lib`
- Ensure code passes lint, typecheck, and build before merging

Before changing fetching, metadata, ISR, or API integration, follow [the fetch-pattern skill](.agents/skills/fetch-pattern/SKILL.md). Its reference describes the target architecture for new data-layer work; the current demo uses `src/services/api.ts` and `src/lib/fetcher.ts`.

## Critical guardrails

- Do not keep placeholder production values (for example `example.com`) in metadata/config.
- Avoid build-time fragility from external demo APIs; use resilient fallbacks for non-critical demo data.
- Keep environment branching in centralized config/constants instead of page-level ad hoc logic.
- Keep `AGENTS.md`, `.cursor/rules`, and `.github/copilot-instructions.md` aligned when standards change.

## Agent skills included

This boilerplate includes project-level skills under `.agents/skills` to help coding agents follow your standards consistently:

- `next-best-practices` - Next.js 16 implementation guidance and pitfalls
- `frontend-implementation` - feature delivery workflow for this repo structure
- `component-quality-check` - UI/component accessibility and consistency checklist
- `api-and-data-patterns` - server/client data boundaries and route-handler patterns
- `fetch-pattern` - required fetch/metadata/ISR conventions for data-layer work

Tip: ask your coding agent to "use the `frontend-implementation` skill" (or another skill by name) before making changes.

## Agent defaults and enforcement

This repo includes default instruction files so major coding agents follow project rules automatically:

- `AGENTS.md` - primary cross-agent rulebook (Codex/Cursor and other AGENTS-aware tools)
- `.cursor/rules/*.mdc` - always-on Cursor rules
- `.github/copilot-instructions.md` - GitHub Copilot repository instructions
- `CLAUDE.md` - delegates to `AGENTS.md`

Important: each tool decides how strongly it follows repository instructions, but this setup gives the best available default coverage.

## API example

- `GET /api/health` returns JSON:
  - `status`
  - `timestamp`
  - `uptime`

## Git hooks and CI

- Pre-commit runs the full TypeScript check, then lint-staged.
- lint-staged applies ESLint fixes and Prettier to staged JavaScript/TypeScript files, and Prettier to staged JSON, Markdown, and CSS files.
- The [Quality Gate workflow](.github/workflows/quality-gate.yml) runs `npm ci` and the following checks on pull requests targeting `main` or `develop`:
  1. Lint
  2. Typecheck
  3. Build

The workflow currently uses Node.js 20, which is below lint-staged's minimum. lint-staged runs in the local pre-commit hook.

## Recommended workflow

1. Create a feature branch
2. Build feature in `src/`
3. Run `npm run lint && npm run typecheck && npm run build`
4. Commit (hooks run automatically)
5. Open PR

## Deployment

Build and run with a Node.js deployment or a Next.js hosting provider. This repository does not include a Dockerfile or standalone-output configuration.

- Build: `npm run build`
- Start: `npm run start`

Before deploying, replace the `https://example.com` metadata base in `src/app/layout.tsx` with environment-driven configuration, update the branding, and add or replace the referenced `/opengraph-image.png` (currently absent from `public/`). Provide a fallback or replace the external demo data dependency as appropriate.

Agentation is rendered only when `NODE_ENV` is `development`.

## Helpful references

- [Next.js App Router docs](https://nextjs.org/docs/app)
- [Next.js project structure](https://nextjs.org/docs/app/getting-started/project-structure)
- [Next.js v16 upgrade notes](https://nextjs.org/docs/app/guides/upgrading/version-16)
- [Tailwind CSS docs](https://tailwindcss.com/docs)
- [shadcn/ui docs](https://ui.shadcn.com/docs)
- [ESLint docs](https://eslint.org/docs/latest/)
- [Prettier docs](https://prettier.io/docs/en/)
