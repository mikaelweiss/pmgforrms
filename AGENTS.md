# Strive Planner marketing site

SvelteKit + Tailwind marketing site for Strive Planner, an iOS app for intentional living aimed at returned missionaries. Dev environment comes from the Nix flake (`.envrc` uses `use flake`); dependencies are locked with pnpm.

- `pnpm dev`, `pnpm build`, `pnpm check` (svelte-check), `pnpm lint` (Prettier + ESLint), `pnpm format`.
- No test framework; `pnpm check` and `pnpm lint` are the quality gates.
