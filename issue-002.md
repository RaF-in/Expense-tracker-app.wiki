# Issue 2: Task 01 — End-to-end route resolves (frontend → core API)

**PR(s):** #30 · **Closed:** 2026-09-08 · [GitHub issue #2](https://github.com/RaF-in/Expense-tracker-app/issues/2)

Wired the first real network path through the cluster: browser → Ingress → frontend or
core-api, on the same origin. Installed `ingress-nginx` as the cluster's ingress controller (a
one-time, documented manual step), added a standard `networking.k8s.io/Ingress` routing
`/api/*` to `core-api` and `/*` to `frontend`, gave `core-api` a `GET /api/health` endpoint plus
a CORS allowlist, and turned the frontend from a single inline component into a routed app
shell (NavBar + 3 placeholder pages) that fetches `/api/health` on the Dashboard route and
displays connection status. No new services, no persistence, no auth — plumbing only.

- [Requirements](2)
- [Architecture](ARCH-2-e2e-route-resolves)
- [Tasks](TASKS-2-e2e-route-resolves)
- [Code Review](CODE-REVIEW-PIPELINE-2-e2e-route-resolves)

**Outcome:** ✅ PASS — Task Completion, Code Quality, Security, React Patterns, and Migration
checks all cleared with zero Critical/High/Medium findings; three low-confidence nice-to-haves
noted (placeholder-page extraction, CORS header/method narrowing for future mutation routes,
`AbortController` on the Dashboard fetch). Ten items requiring a live cluster or browser
(build, curl/CORS checks, Ingress routing, click-through nav, hard refresh, Vite dev proxy)
were flagged for manual verification, as expected for `checklist`/`ui` verification mode.
