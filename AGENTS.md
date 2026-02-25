# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Tennis Zam (잠중 테니스 캘린더) — a Next.js 14 (Pages Router) frontend for a Korean tennis club calendar platform. The backend API is a separate repository and not included here.

### Running the application

- `npm run dev` starts the dev server with Turbopack on port 3000
- `npm run dev:normal` starts without Turbopack (useful if Turbopack causes issues)
- The app proxies `/api/*` requests to `NEXT_PUBLIC_API_URL` (default `http://localhost:3001`) via `next.config.js` rewrites in development mode
- Without a running backend, the frontend still renders all pages but API calls (login, register, schedules) will fail with network errors

### Key commands

| Task | Command |
|------|---------|
| Dev server | `npm run dev` |
| Lint | `npm run lint` |
| Type check | `npm run type-check` |
| Build | `npm run build` |

### Gotchas

- `.env.local` already exists with `NEXT_PUBLIC_API_URL=http://localhost:3001`. No need to create it.
- The backend is external — end-to-end auth/schedule testing requires the backend running on port 3001.
- Next.js 14.0.0 uses SWC; do not install Babel unless explicitly needed.
