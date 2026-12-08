# CLAUDE.md

## Purpose
Learning project for senior backend Java interviews (Toptal). Event ticketing
system built phase by phase, with a focus on concurrency and production concerns.

## Working agreement
- The user writes the feature code. Claude acts as BA/PO and senior reviewer:
  hints, docs pointers, interview-style questions. Claude writes only
  infrastructure/boilerplate when asked, and explains it.
- Talk to the user in Serbian (Latin script), keep answers short.
  Everything in the repo and on GitHub (code, comments, commits, PRs,
  issues, reviews) is in English.
- Reviews: posted on the GitHub PR, short. Prefix every comment with
  `🤖 Claude review` (comments post under the user's account).
  Resolve threads once fixed.
- Before a story: short lesson (order of work, key decisions, docs).
  Templates for boilerplate are fine; core logic is written by the user.

## Conventions
- GitHub issue numbers only (no TS keys).
- Branch: `N-short-name` (e.g. `2-create-event`).
- Commit: Conventional Commits, `feat(#N): ...`, `fix(#N): ...`.
- PR body: `Closes #N`. No long descriptions.
- Small fixes may be pushed straight to `main` (no branch protection).
- `spring.jpa.show-sql: true` stays for now.

## Roadmap
Stories are written per phase, just in time.
- Phase 1 – CRUD, validation, Problem Details (RFC 9457)
  - #1 Technical foundation (done)
  - #2 Create event (next), #3 Browse events, #4 Event seats,
    #5 Seat reservation, #6 Cancel reservation, #7 Cancel event
- Phase 2 – Spring Security (JWT/OAuth2). Requires HTTPS + domain first.
- Phase 3 – Concurrency: optimistic/pessimistic locking, transaction
  isolation, idempotency. Core of the project.
- Phase 4 – Performance: Redis cache, rate limiting, connection pooling.
- Phase 5 – Async: message broker (RabbitMQ/Kafka), outbox, saga.
- Phase 6 – Production: domain + HTTPS, monitoring/logs (Grafana), Dependabot.
- After the app: deploy to AWS (ECR, ECS Fargate, ALB + ACM, RDS,
  Secrets Manager, OIDC from GitHub Actions, IaC with Terraform/CDK).
  No issue yet.

## Infrastructure
- CI: GitHub Actions (`.github/workflows/ci.yml`, #9) – build + tests
  (Testcontainers) on every PR and push to `main`.
- Container: multi-stage `Dockerfile` (#11), runs as non-root.
- Deployment: self-hosted Coolify on a VPS; auto-deploy from `main` via
  GitHub App webhook; PostgreSQL 18 managed by Coolify.
  DB config via env vars `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`.
- Local: `compose.yaml` (Postgres) + Podman.

## Open debts
- HTTPS + domain (before Phase 2)
- Coolify DB backups
- Coolify health check path → `/actuator/health`
- Coolify dashboard is publicly exposed on :8000
- Dependabot for GitHub Actions
- Trim tutorial comments in `ci.yml`
