# Workflow: Production Release

Use this checklist to prepare a release. Actual deployment requires explicit user authorization and suitable tools.

## 1. Release scope

- Confirm included changes and acceptance criteria.
- Review open defects and known limitations.
- Confirm compatibility with supported clients and services.

## 2. Code and build

- Review the final diff and repository status.
- Run relevant tests, linting, type checks, and production build.
- Confirm dependency and lockfile consistency.
- Review licenses and dependency/security alerts where available.

## 3. Configuration and secrets

- Document required environment variable names and safe example values.
- Store real secrets in an approved secret manager.
- Verify production configuration without printing secret values.
- Confirm debug mode and verbose error output are disabled in production.

## 4. Data and migrations

- Review migration order, locking, runtime, and backward compatibility.
- Confirm backups and recovery procedures.
- Prefer expand-and-contract migrations for zero-downtime changes.
- Define rollback or forward-fix strategy.
- Never run destructive migrations without explicit authorization and verified recovery planning.

## 5. Security and operations

- Verify authentication and authorization on sensitive operations.
- Check rate limits, CORS, cookie, TLS, and network settings as relevant.
- Confirm logs and metrics are useful and avoid sensitive data.
- Define health checks and alerting for critical dependencies.

## 6. Release execution

Before deployment, present the target environment, exact action, expected impact, and rollback plan. Obtain explicit approval. Execute only through authorized tools.

## 7. Post-release verification

- Check health endpoints and key user journeys.
- Monitor errors, latency, resource use, and dependency failures.
- Confirm migrations and background jobs completed.
- Roll back or pause rollout if agreed thresholds are breached.

## 8. Release handoff

Record version/commit, deployment status, checks performed, known issues, monitoring window, and follow-up tasks. Never report deployment success unless the deployment tool confirms it and post-release checks support the claim.
