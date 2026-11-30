# Attendance NFC — Frontend

Admin panel and self-service portal for an NFC-based attendance and access system.

## Live site

https://d20em3kkh01r05.cloudfront.net/

## Tech stack

- **React** with **TypeScript**, built using **Vite**
- **Tailwind CSS** for styling
- **React Router** for client-side routing
- Deployed as a static site via **S3** and **CloudFront**

## Project structure

```
src/
├── main.tsx              Entry point
├── App.tsx                Route definitions
├── routes/
│   ├── userLogin.tsx       Login page
│   ├── adminDashboard.tsx  Admin hub
│   ├── viewUser.tsx        Admin's view of a single user
│   ├── viewProfile.tsx     Self-service profile view
│   └── ...                 Create/list pages for users, classrooms, enrollments, room access, schedule
├── components/             Reusable UI pieces
└── auth/
    ├── authToken.ts         In-memory access token store
    ├── csrfToken.ts          Reads the CSRF cookie
    └── fetchWithAuth.ts      Fetch wrapper: attaches the access token, auto-refreshes on a 401, retries once
```

## Authentication model

- The access token is held in memory only (not localStorage), cleared on page refresh by design. `fetchWithAuth` transparently calls `/refresh` and retries the original request if a call comes back with an expired token, so this is invisible during normal use.
- The refresh token itself is never touched by frontend code — it lives in an httpOnly cookie the browser manages automatically and sends with `credentials: "include"`.
- `/refresh` and `/logout` additionally require an `X-CSRF-Token` header, read from a separate, readable `csrfToken` cookie set at login.
- Every authenticated request should go through `fetchWithAuth`, not a plain `fetch` call, to get this behavior for free.

## Environment variables

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Base URL of the backend API |

Set in a local `.env.local` for development. In CI, this is injected at build time, since Vite bakes `VITE_`-prefixed variables directly into the compiled output — meaning it is not treated as a secret and should never hold sensitive values.

## Local development

```bash
npm install
npm run dev
```

Requires the backend running locally (or `VITE_API_URL` pointed at a deployed instance) and CORS on the backend configured to allow the local dev origin.

## Build

```bash
npm run build       # outputs to dist/
npm run type-check
npm run lint
```

## Deployment

Static files are synced to an S3 bucket and served through CloudFront, which provides HTTPS and handles client-side routing by returning `index.html` for any unmatched path (required for React Router, since routes like `/admin/users/:id` don't correspond to real files in the bucket). GitHub Actions builds and deploys automatically on every push to `main`, authenticating to AWS via OIDC. The CloudFront cache is invalidated after each deploy so changes are visible immediately.
