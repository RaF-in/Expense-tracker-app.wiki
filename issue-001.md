# Issue 1: Task 00 — Scaffold monorepo, all 6 pods boot on k8s

**PR(s):** #27, #28, #29 · **Closed:** 2026-09-05 · [GitHub issue #1](https://github.com/RaF-in/Expense-tracker-app/issues/1)

One command brings up the entire system on Docker Desktop Kubernetes, with every service a
minimal "hello world" that proves its container runs: `core-api` and `ingestion-service` as
.NET Minimal APIs, `receipt-service` as FastAPI, `frontend` as a Vite+React SPA served by
nginx, plus Postgres and RabbitMQ. Deployment + ClusterIP Service manifests were added for all
four app workloads, a Makefile wired up `build`/`deploy`/`status`/`logs`/`teardown` targets, and
the README was rewritten with prerequisites and a verified boot path. No routing between
services, no database tables, no business logic, and no auth were in scope.

- [Requirements](REQ-1-scaffold-monorepo)
- [Architecture](ARCH-1-scaffold-monorepo)
- [Tasks](TASKS-1-scaffold-monorepo)
- [Code Review](CODE-REVIEW-PIPELINE-1-scaffold-monorepo)

**Outcome:** ✅ PASS — Task Completion, Code Quality, and Documentation checks all cleared with
zero High/Medium findings; two low-confidence Makefile shell-quoting observations were noted as
informational only. Live-cluster verification (six pods Running, `make build`/`make deploy`
happy and unhappy paths) was claimed done in the commit messages but not independently re-run
in review.
