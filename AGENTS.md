# AGENTS Guidelines for the current repository

## General
Before starting any task, read `../.github/.agents/AGENTS.md` if it exists and follow its instructions.
If and only if `../.github/.agents/AGENTS.md` does not exist, read `../.agents/AGENTS.md` if it exists and follow its instructions.

## Project
- Next.js 16 (App Router) / React 19 / TypeScript / Tailwind CSS 4 service that searches, starts and stops GitHub Codespaces via protected `POST` route handlers under `src/app/api/codespaces/`; the web UI is a test client for the same API. Node.js version in `.nvmrc`. Deployed on Vercel by `.github/workflows/deploy.yml`.
- Next.js has breaking changes compared to older versions: before changing Next.js-specific code, read the matching guide in `node_modules/next/dist/docs/`.
- BFF rule: only server code (`src/app/api/`, `src/server/`) calls the GitHub API; the browser calls only this app's own route handlers (`src/services/codespaceClient.ts`).
- Keep the API contract (request body `{ key, query }`, response shapes, HTTP statuses) backward-compatible; external callers depend on it. Update README.md "API Contract" when it changes.
- Every route handler authorizes via `parseAndAuthorizeCodespaceRequest` (`src/server/requestAuth.ts`); keep the constant-time secret comparison.
- Secrets (`GITHUB_PAT`, `CODESPACE_CTRL_SECRET`) are server-side environment variables only. Never put secrets in `NEXT_PUBLIC_*` variables, committed `.env.*` files or logs.
- When adding or renaming environment variables, update README.md (Local Development) and, for production secrets, `.github/workflows/vercel-init.yml`.

## Verification
- Install: npm ci
- Lint: npm run lint
- Build: npm run build
- Manual check of route handlers: npm run dev with `.env.local`, then `POST` to http://localhost:3000/api/codespaces/search; avoid start/stop on Codespaces in use.
- Report checks actually run and any failures.
