# Contributing to LootBoxx

Thanks for taking the time to contribute. This guide covers the basic workflow.

## Getting set up

1. Fork the repo and clone your fork.
2. Install dependencies: `npm install` (Node.js 20.19+ or 22.12+).
3. Copy `.env.example` to `.env` and fill in the values from your own Supabase project.
4. Start the dev server: `npm run dev` (http://localhost:8080).

For backend work you will also need the [Supabase CLI](https://supabase.com/docs/guides/cli). See the README for applying migrations, deploying edge functions and setting secrets. Never use the production project for development.

## Making changes

1. Create a branch from `main`: `git checkout -b feat/short-description` (or `fix/...`, `docs/...`).
2. Keep changes focused. One feature or fix per pull request.
3. Follow the existing style: TypeScript, functional React components, Tailwind classes, shadcn/ui components from `src/components/ui`, and the `@/` import alias.
4. Database changes go in a new file in `supabase/migrations`. Do not edit migrations that have already been applied. Every new table needs Row Level Security policies.
5. Edge functions live in `supabase/functions/<name>/index.ts`. Read secrets with `Deno.env.get(...)` and add any new secret name to the README configuration table.
6. Game payout values belong in `src/config/payouts.ts`, not hard-coded inside engines.

## Before you open a pull request

```bash
npm run lint
npx vitest run
npm run build
```

Add or update tests in `src/**/*.test.tsx` when you change game logic or payouts.

## Commit messages

Use short, imperative messages, ideally with a type prefix:

```
feat: add daily streak bonus
fix: correct wheel prize rounding
docs: update configuration table
```

## Pull requests

- Fill in the pull request template.
- Describe what changed and how you tested it. Add screenshots for UI changes.
- Never commit `.env` files, API keys, service-role keys or real user data.

## Reporting bugs and requesting features

Open an issue using the bug report or feature request template. For security problems, please contact the maintainer privately instead of opening a public issue.
