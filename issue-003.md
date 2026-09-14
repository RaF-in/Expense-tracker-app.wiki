# Issue 3: Task 02 — Auth0 integration, all routes protected

**PR(s):** #31 · **Closed:** 2026-09-14 · [GitHub issue #3](https://github.com/RaF-in/Expense-tracker-app/issues/3)

Introduced user authentication end to end: the React SPA sends unauthenticated visitors to
Auth0 to log in, carries the resulting access token on every API call, and the .NET Core API
validates that token before serving anything beyond its health check. Identity lives entirely
in Auth0 (ADR-002) — no user table, no password handling, no session store. The security floor
this task establishes is the project's working rule from here on: **no endpoint is born
unprotected**, enforced by an authorization fallback policy with exactly two greppable
`.AllowAnonymous()` exceptions (`/` and `/api/health`).

What shipped: Auth0 tenant (SPA app, registered API audience, database + Google connections —
GitHub dropped by developer decision, refresh token rotation, Post-Login Action adding
namespaced claims to the access token), a reproducible setup runbook
(`docs/auth0-setup-runbook.md`), runtime SPA configuration via a container-start entrypoint
rendering `config.js` from Secret env vars (one image in every environment), `Auth0Provider`
with a three-state `ProtectedRoute` gate wrapping all routes, a public login-error screen, an
authenticated fetch hook (`useApi`) with proactive token refresh, initials avatar and logout in
the NavBar, JWT Bearer validation in the Core API (offline, eager JWKS fetch,
`MapInboundClaims = false`, 30s clock skew), and a protected `GET /api/me` returning `sub`,
`email`, `name`. No database, no transactions — account linking and service-to-service auth
are deferred to #4 and #5 respectively.

- [Requirements](REQ-3-auth0-integration-all-routes-protected)
- [Architecture](ARCH-3-auth0-integration-all-routes-protected)
- [Tasks](TASKS-3-auth0-integration-all-routes-protected)
- [Code Review](CODE-REVIEW-PIPELINE-3-auth0-integration-all-routes-protected)

**Outcome:** ⚠️ PASS WITH FINDINGS — all 17 functional and 5 non-functional requirements trace
to code, all safety-critical spec items (JWT validation, `FallbackPolicy`, CORS ordering,
clock skew, provider nesting, redirect-in-`useEffect`) independently verified correct, no
security boundary issue. One High finding (uncaught `loginWithRedirect()` in `useApi.ts` — a
silent-hang failure mode) plus three Medium cleanliness/scope items; no Critical findings.
