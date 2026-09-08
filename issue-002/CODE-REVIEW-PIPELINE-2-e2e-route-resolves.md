# Review Report

## Metadata

| Field | Value |
|-------|-------|
| **Review Mode** | Pipeline: ARCH-2-e2e-route-resolves |
| **Target** | specs/architecture/ARCH-2-e2e-route-resolves.md (Tasks T1-T3, branch `feat/2/e2e-route-resolves` vs `main`) |
| **Date** | 2026-09-08 |
| **Tech Stack** | ASP.NET Core Minimal API (C#), React + Vite + TypeScript (react-router-dom v6), Kubernetes (Ingress) |
| **Checks Run** | task-completion, code-quality, security, react-patterns, migration |
| **Checks Skipped** | test-coverage (checklist/ui verification, no automated tests by design), performance (trivial endpoint, ARCH rates non-issue), error-handling (ARCH explicitly scopes down: "no retry, no error boundary"; folded into task-completion), documentation (covered by task-completion checklist evidence), config-dependencies (single new dep, folded into code-quality), typescript-strictness (folded into code-quality), runtime-behavior / async-patterns (no complex async or shared mutable state), database-patterns (no DB touched), accessibility (folded into react-patterns), requirement-coverage (no automated test corpus exists to trace against) |
| **Files Changed** | 17 |
| **Lines Changed** | +698 / -13 |

## Review Process

- [x] Preflight checks passed
- [x] Diff gathered (17 files, +698/-13)
- [x] Tech stack detected: ASP.NET Core Minimal API, React/Vite/TypeScript, Kubernetes Ingress
- [x] Context read (no CLAUDE.md in repo; ARCH-2, TASKS-2, and linked context/2.md read)
- [x] Triage proposed and developer confirmed
- [x] 5 checks dispatched: task-completion, code-quality, security, react-patterns, migration
- [x] Results collected and deduplicated
- [x] Report compiled
- [x] Verdict determined
- [x] Report saved to specs/reviews/

## Verdict: ✅ PASS

All three tasks (T1 core-api health+CORS, T2 Ingress+first-run docs, T3 frontend app shell) are fully implemented and traced cleanly back to REQs R1-R6 and ARCH decisions A1-A8. No must-fix or should-fix findings across any of the five checks — code quality, security posture, React patterns, and API/infra migration risk are all clean. The only items outstanding are inherent to a plumbing task with `checklist`/`ui` verification mode: live-cluster and browser confirmation that no static review can substitute for.

### Finding Counts

| Category | 🔴 | 🟠 | 🟡 | 💭 | ⚠️ |
|----------|-----|-----|-----|-----|-----|
| task-completion | 0 | 0 | 0 | 1 | 11 |
| code-quality | 0 | 0 | 0 | 1 | 0 |
| security | 0 | 0 | 0 | 1 | 0 |
| react-patterns | 0 | 0 | 0 | 1 | 0 |
| migration | 0 | 0 | 0 | 0 | 0 |
| **Total** | **0** | **0** | **0** | **4** | **11** |

## Task Completion

**REQs:** 6/6 verified (5 by static code evidence, all with a manual UI/browser component flagged where applicable)

| REQ | Status | Evidence |
|-----|--------|----------|
| R1 | ✅ Verified (code); ⚠️ Manual for live routing | `k8s/ingress.yaml`: `/api` → `core-api:80`, `/` → `frontend:80`, `ingressClassName: nginx`, no `host:`. |
| R2 | ✅ Verified | `Program.cs:21-26` — `MapGet("/api/health", ...)` returns `{status, timestamp, version}` matching spec exactly. |
| R3 | ✅ Verified | `Program.cs:5-13` — `AddCors` literal allowlist (`http://localhost`, `http://localhost:5173`), no wildcard. Live curl checks ⚠️ Manual. |
| R4 | ✅ Verified | `App.tsx` routes + `NavBar.tsx` links + `theme.css` dark vars. Click-through/no-reload behavior ⚠️ Manual. |
| R5 | ✅ Verified | `Dashboard.tsx:8-26` fetches on mount, renders success/failure states. Visual confirmation ⚠️ Manual. |
| R6 | ✅ Verified | `Expenses.tsx`/`Settings.tsx` render "Coming soon" only — no auth/DB/forms anywhere in diff. |

**Change Footprint Adherence:** ✅ All New/Modified files match ARCH's Change Footprint exactly. `frontend/package-lock.json` changed as an expected side effect of the `react-router-dom` dependency add (not scope drift). All "Must NOT modify" files (`core-api.csproj`, `k8s/core-api.yaml`, `k8s/frontend.yaml`, `Makefile`, `frontend/nginx.conf`) confirmed untouched.

**Scope Boundaries:** ✅ Respected — no Tailwind/shadcn, no TanStack Query, no auth/DB/real data, no `host:`/TLS on Ingress, no ADR-008 edit, no logging on `/api/health`, no retry/error-boundary on Dashboard fetch.

**ARCH Decisions:** ✅ A1-A8 all followed as documented.

**💭 Low:** `App.tsx` adds a `<Route path="/" element={<Navigate to="/dashboard" replace />} />` redirect not explicitly named in ARCH/TASKS — reasonable in-scope UX default, not a scope violation, not worth a standalone finding.

**⚠️ Manual (11 items — expected for `checklist`/`ui` verification mode, not a deficiency):**
1. `dotnet build` exits 0 (T1 checklist #1)
2. Live curl confirms `/api/health` response shape (T1 checklist #2)
3. Live curl confirms CORS allows `http://localhost` (T1 checklist #3)
4. Live curl confirms CORS allows `http://localhost:5173` (T1 checklist #4)
5. Live curl confirms CORS rejects untrusted origin (T1 checklist #5)
6. `kubectl apply -f k8s/ingress.yaml` exits 0 (T2 checklist #1)
7. `curl http://localhost/api/health` reachable through Ingress (T2 checklist #2)
8. `curl http://localhost/` reachable through Ingress (T2 checklist #3)
9. Client-side nav + DevTools Network shows no full-page reload (T3 checklist #2)
10. Hard refresh on `/expenses`/`/settings` doesn't 404 (T3 checklist #6)
11. Host-run `npm run dev` + Vite proxy resolves `/api/health` with no CORS error in console (T3 checklist #7)

## Code Quality & Conventions

**Result:** ✅ No findings.

**Files reviewed:** `services/core-api/src/Program.cs`, `frontend/src/App.tsx`, `Layout.tsx`, `NavBar.tsx`, `main.tsx`, `Dashboard.tsx`, `Expenses.tsx`, `Settings.tsx`, `theme.css`, `vite.config.ts`, `package.json`, `k8s/ingress.yaml`.

Small, well-scoped changeset — each file has a single clear responsibility, and every design choice traces directly to a documented ARCH decision (A1-A8). Middleware ordering in `Program.cs` (AddCors → Build → UseCors → MapGet) is correct; `Dashboard.tsx` uses a typed `Status` union instead of magic strings and guards against state-after-unmount with a cleanup flag; `k8s/ingress.yaml` labels follow the existing `core-api.yaml`/`frontend.yaml` convention.

**💭 Low:** `frontend/src/pages/Expenses.tsx` and `Settings.tsx` are byte-for-byte identical in structure (only heading text differs) — a textbook `<Placeholder title="..." />` extraction candidate, but only 2 occurrences (below the 3+ DRY threshold) and both are explicitly scoped as throwaway stubs. Worth extracting only if a third placeholder page appears.

## Security

**Result:** ✅ No blocking findings.

**Files reviewed:** `Program.cs`, `k8s/ingress.yaml`, `vite.config.ts`.

CORS policy correctly scoped: explicit origin allowlist, no wildcard, no origin reflection, `AllowCredentials()` not called. `/api/health` leaks nothing beyond `{status, timestamp, version}` — no stack traces, no internal paths. Ingress routes only to the two declared backends, no unintended path exposure. No TLS/host field is intentional (local-dev-only, per ARCH scope).

**💭 Low:** `Program.cs:7-12` combines the origin allowlist with `AllowAnyHeader()`/`AllowAnyMethod()`. Harmless today since the API only exposes `GET /` and `GET /api/health` (no state-changing routes yet), but worth narrowing once mutation endpoints are added. Not a finding against this changeset.

## React / Next.js Patterns

**Result:** ✅ No High/Critical findings.

**Files reviewed:** `App.tsx`, `Layout.tsx`, `NavBar.tsx`, `main.tsx`, `Dashboard.tsx`, `Expenses.tsx`, `Settings.tsx`.

Hooks rules, dependency arrays, and the fetch failure path are all handled correctly — `Dashboard.tsx`'s effect has no external deps (`[]` is correct), and both non-ok responses and network errors land in `.catch()` with no unhandled rejection or escaping console error.

**💭 Low:** `Dashboard.tsx:11-21` uses a `cancelled` boolean to suppress `setState` after unmount but doesn't cancel the in-flight `fetch` itself (no `AbortController`). Common, legitimate lightweight pattern; negligible impact for a health-check endpoint. Minor cleanliness suggestion, not a required fix.

## Migration & Breaking Changes

**Result:** ✅ No findings.

**Files reviewed:** `Program.cs`, `k8s/ingress.yaml`, `k8s/core-api.yaml`, `k8s/frontend.yaml`, `vite.config.ts`, `README.md`.

`GET /` root route is byte-identical to before. `k8s/core-api.yaml` and `k8s/frontend.yaml` are unmodified — confirmed via diff-stat, only `k8s/ingress.yaml` is new. New `/api/health` contract is additive-only with no existing consumers. README's pre-existing port-forward verification path is explicitly retained (reworded, not removed) alongside the new Ingress-based verification section. First Ingress in the repo, so no prior consumer to break.

## Manual Checks Required

- [ ] `dotnet build` from `services/core-api/` exits 0
- [ ] `curl -s localhost:8080/api/health` returns expected shape
- [ ] `curl -sI -H "Origin: http://localhost" localhost:8080/api/health` includes `Access-Control-Allow-Origin: http://localhost`
- [ ] `curl -sI -H "Origin: http://localhost:5173" localhost:8080/api/health` includes matching CORS header
- [ ] `curl -sI -H "Origin: http://evil.example" localhost:8080/api/health` has no `Access-Control-Allow-Origin` header
- [ ] `kubectl apply -f k8s/ingress.yaml` succeeds after `ingress-nginx` install
- [ ] `curl http://localhost/api/health` and `curl -sI http://localhost/` both work through the Ingress
- [ ] Browser click-through NavBar links — DevTools Network shows no full-page reload
- [ ] Hard refresh on `/expenses` and `/settings` doesn't 404
- [ ] `npm run dev` + Vite proxy resolves `/api/health` with no CORS error in console

## Prioritized Action Items

### Must Fix (🔴 Critical / 🟠 High)
None.

### Should Address (🟡 Medium)
None.

### Nice to Have (💭 Low)
- Extract `Expenses.tsx`/`Settings.tsx` into a shared `<Placeholder title="..." />` component if a third placeholder page is added (code-quality).
- Narrow CORS `AllowAnyHeader()`/`AllowAnyMethod()` to actual needs once mutation endpoints exist (security).
- Consider an `AbortController` in `Dashboard.tsx`'s fetch effect for stricter cleanup (react-patterns).

---
*Generated by Review — 2026-09-08*
