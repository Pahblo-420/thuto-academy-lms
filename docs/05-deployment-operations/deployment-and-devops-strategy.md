# Deployment and DevOps Strategy

**Project:** Thuto Academy of Excellence Learning Management System (LMS)  
**Document ID:** OPS-001  
**Version:** 0.1  
**Status:** Initial operational design baseline — provider selection, deployment automation and operational validation outstanding  
**Owner:** Project Owner, Thuto Academy of Excellence  
**Last updated:** 18 December 2026  
**Related documents:** [Software Requirements Specification](../02-requirements/software-requirements-specification.md) · [System Architecture](../03-system-design/system-architecture.md) · [Database Design](../03-system-design/database-design.md) · [API Design](../03-system-design/api-design.md) · [UI/UX Design](../03-system-design/ui-ux-design.md) · [Testing Strategy and Test Plan](../04-testing/testing-strategy-and-test-plan.md)

---

## 1. Purpose

This document defines the proposed deployment, infrastructure, delivery automation and operational practices for the Thuto Academy LMS.

It establishes how code moves through development, testing, staging and production; how application services are configured; how data and files are protected; and how releases, failures and recovery are managed.

The strategy prioritises free-tier services during development and initial launch, portability, security and low operational complexity. Free-tier availability and suitability must be verified before provider selection. No provider or free plan is assumed to guarantee the required service levels.

This is a design baseline. It does not claim that hosting, deployment pipelines, monitoring, backups or recovery procedures have already been implemented or tested.

## 2. Deployment objectives

1. Keep development and production environments separate.
2. Automate repeatable build, test and deployment tasks.
3. Prevent unreviewed changes from reaching production.
4. Protect credentials, student data, database access and uploaded files.
5. Support safe application releases and database migrations.
6. Provide health checks, logs, metrics and actionable alerts.
7. Maintain a tested backup and recovery approach.
8. Keep the initial operational footprint affordable and compatible with free-tier limits.
9. Avoid unnecessary vendor lock-in through portable application and data interfaces.
10. Provide a clear path to scale services when actual usage justifies it.

## 3. Approved technical direction

| Layer | Selected direction |
|---|---|
| Frontend | Astro integrated with React and TypeScript |
| Styling | Tailwind CSS and CSS Modules |
| Backend | Python with FastAPI |
| ORM | SQLAlchemy |
| Database | PostgreSQL preferred; final managed provider confirmation outstanding |
| Migrations | Alembic |
| Background processing | Separate Python worker process |
| Durable jobs/events | PostgreSQL-backed job and outbox records |
| File storage | S3-compatible object storage abstraction |
| Source control | GitHub |
| CI/CD | GitHub Actions, subject to current free-tier limits |
| API | Versioned REST API under /api/v1/ |
| Hosting model | Separate frontend and backend deployments initially |

Intended hostnames:
- Frontend: lms.thutoacademy.co.za
- API: api.thutoacademy.co.za

DNS, TLS certificates, cookie scope, CORS and CSRF configuration must be validated together before production use.

## 4. Environment strategy

### 4.1 Development
- Local frontend, backend and isolated PostgreSQL database.
- Synthetic data only.
- Local or test object-storage adapter.
- Development secrets stored outside source control.
- Debugging enabled only locally.
- No production credentials or production data.

### 4.2 Continuous integration
- Isolated or ephemeral test databases and services.
- Synthetic fixtures.
- Automated lint, type, unit, integration and build checks.
- No production secrets or database access.
- Pull-request checks completed before merge.

### 4.3 Staging
- Separate configuration, secrets, database and storage.
- Synthetic accounts and data.
- Production-like routing and security settings where feasible.
- Migration and rollback rehearsals.
- Browser, accessibility, smoke and controlled performance testing.

Staging must not share production databases, storage buckets or secrets.

### 4.4 Production
- HTTPS enforced.
- Debug mode disabled.
- Strong, unique production secrets.
- Restricted database and storage access.
- Backups and monitoring configured.
- Controlled migrations and deployments.
- No routine use of production data in development or staging.

## 5. Infrastructure topology

The initial deployment is a modular monolith with separate runtime processes where needed, not a microservices deployment.

Conceptual topology:

    Users' browsers
          |
          | HTTPS
          v
    lms.thutoacademy.co.za
          |
          v
    Astro + React frontend hosting
          |
          | HTTPS API requests
          v
    api.thutoacademy.co.za
          |
          v
    FastAPI application
          |
          +------ PostgreSQL database
          |          +-- 14 logical schemas
          |          +-- transactional outbox
          |          +-- durable job records
          |
          +------ S3-compatible object storage
          |
          +------ Email/notification provider adapter
          |
          +------ Python background worker

Exact network topology, private networking, provider-specific services and process placement will be confirmed after provider evaluation.

### 5.1 Frontend hosting
- Deploy Astro independently from the API.
- Use a production build generated by CI.
- Configure the public API base URL per environment.
- Never embed server secrets in frontend build variables.
- Authenticated/private pages must not be statically generated or publicly cached.
- Configure cache headers according to resource sensitivity.

### 5.2 Backend hosting
- Deploy FastAPI as a managed Python service or containerised application.
- Use production server configuration with debug disabled.
- Expose only required HTTP endpoints.
- Keep database and object-storage credentials in a secret store.
- Configure health checks and graceful shutdown.
- Run the worker separately from request-serving processes.
- Validate connection limits and free-tier sleep/idle behaviour.

### 5.3 Database hosting
- Use PostgreSQL.
- Keep the database off the public internet where provider capabilities permit.
- Restrict database users and permissions.
- Use TLS for remote connections.
- Limit connection pools across API and worker processes.
- Apply Alembic migrations through a controlled release process.
- Confirm provider backup, point-in-time recovery, storage and connection limits.

### 5.4 Object storage
- Store file contents in S3-compatible object storage; keep metadata and relationships in PostgreSQL.
- Separate development, staging and production storage.
- Keep buckets private by default.
- Use least-privilege credentials.
- Issue short-lived presigned URLs only after authorization checks.
- Apply approved category-based retention rules.
- Validate storage, egress, request and free-tier limits.

### 5.5 Background worker
- Deploy the Python worker as a separate process.
- Use durable database-backed jobs and outbox events.
- Ensure operations are idempotent.
- Use bounded retries and backoff.
- Record failures and expose operational status.
- Coordinate scheduled work through durable job records.
- Validate whether the selected hosting plan supports continuous workers or reliable scheduled execution.

A provider that sleeps, terminates or restricts background processes may not meet the durable worker requirements, even if it offers a free web application tier.

## 6. Free-tier and provider strategy

The Project Owner prefers free-tier services during development and initial launch. Provider selection must compare actual service limits rather than relying on a provider's free-plan label.

### 6.1 Evaluation criteria
Evaluate each provider against:
- Free-tier eligibility and current limits.
- Suitability for the expected workload.
- Database storage, connections, backups and recovery.
- Persistent worker/background process support.
- Object storage capacity, egress and request limits.
- Custom domain and TLS support.
- Regional availability and latency for South African users.
- Data location, privacy terms and subprocessors.
- Sleep, inactivity and suspension behaviour.
- Upgrade path and export/migration options.
- Account verification and payment-card requirements.
- Logs, metrics, alerts and support.
- Terms governing educational/student data.

### 6.2 Cost-control rules
- Prefer free-tier resources while they meet security and operational requirements.
- Record quotas, expiry dates, usage and billing triggers.
- Enable usage alerts or spending limits where offered.
- Avoid services that can silently generate unexpected charges.
- Keep backups outside the primary failure domain where feasible.
- Reassess free-tier suitability before launch and periodically afterwards.
- Any move to a paid service requires Project Owner approval.
- Do not weaken security, privacy or backup requirements solely to remain on a free plan.

### 6.3 Provider selection status

No final hosting, database, object-storage, email or monitoring provider is selected by this document. Provider research and proof-of-concept validation remain outstanding.

## 7. Source control and branching

Use the GitHub repository as the source of truth:

Pahblo-420/thuto-academy-lms

Adopt GitHub Flow:
1. Keep main in a releasable state.
2. Create short-lived feature branches.
3. Make focused commits.
4. Open a pull request.
5. Run required automated checks.
6. Review changes and test evidence.
7. Merge only after required checks pass.

### 7.1 Branch and commit practices
- Use descriptive branch names, such as feature/student-dashboard or fix/enrolment-validation.
- Keep commits focused and explain the change.
- Never commit secrets, production exports or real student records.
- Ignore local environments, caches, build output and secret files.
- Review dependency and lockfile changes.
- Use pull-request templates to capture requirements, tests, migrations and security implications.

### 7.2 Repository protection

Configure available repository protections:
- Require pull requests for main.
- Require relevant CI checks.
- Require review where feasible.
- Restrict force pushes and branch deletion on main.
- Protect release tags and deployment workflows where supported.

Exact settings depend on GitHub plan and repository configuration.

## 8. CI/CD pipeline

### 8.1 Continuous integration

For each pull request, the pipeline should:
1. Check out the proposed source.
2. Install pinned dependencies.
3. Run formatting and lint checks.
4. Run Python static/type checks selected by the project.
5. Run backend unit tests.
6. Run backend integration tests against isolated services.
7. Run frontend type checks and tests.
8. Build the frontend.
9. Validate backend packaging/configuration.
10. Run migration checks in an isolated database.
11. Run supported dependency/security checks.
12. Publish a clear pass/fail result.

Pull requests must not deploy to production or access production secrets.

### 8.2 Staging deployment

After an approved merge to main:
1. Build versioned frontend and backend artifacts.
2. Deploy to staging.
3. Apply only backward-compatible migrations required for the release.
4. Run health checks and smoke tests.
5. Execute critical end-to-end workflows.
6. Review logs and migration results.
7. Record the release candidate and known issues.

### 8.3 Production deployment

Production release follows the controlled process:
1. A release candidate is available in staging.
2. Required tests and release gates pass.
3. The Project Owner reviews the release summary and risks.
4. The Project Owner explicitly approves production deployment.
5. Deploy the identified version.
6. Apply the approved migration sequence.
7. Run safe production smoke checks.
8. Monitor application health, errors and critical workflows.
9. Record release outcome and rollback decision if required.

No automatic production deployment should occur merely because code is merged into main until the controlled approval workflow has been implemented and verified.

### 8.4 Artifact consistency

Where practical, promote the same tested build artifact from staging to production rather than rebuilding different source states. Inject environment-specific configuration securely at deployment time.

## 9. Configuration and secrets management

- Keep secrets out of Git, frontend bundles, logs, screenshots and issue reports.
- Use environment variables or the hosting provider's secret manager for runtime configuration.
- Maintain separate credentials for development, staging and production.
- Rotate credentials after suspected exposure and as required by policy.
- Use least-privilege credentials for database, object storage and email.
- Never expose database credentials or signing/encryption keys to browser code.
- Document required variable names in an example environment file without real values.
- Validate required configuration at startup and fail safely when critical configuration is missing.
- Keep encryption keys separate from the database and repository.
- Define controlled access to backup and recovery key material.

## 10. Domain, TLS and application security

Intended hostnames:
- lms.thutoacademy.co.za
- api.thutoacademy.co.za

Before production:
- Configure DNS using the selected providers' documented values.
- Enforce HTTPS and valid TLS certificates.
- Redirect HTTP to HTTPS.
- Configure secure, HTTP-only session cookies and appropriate SameSite behaviour.
- Validate cookie domain/path settings across frontend and API subdomains.
- Configure exact allowed CORS origins; do not use wildcard origins with credentialed requests.
- Implement and verify CSRF protection for cookie-authenticated state-changing requests.
- Avoid putting session tokens or sensitive data in URLs.
- Set appropriate security headers.
- Ensure error pages do not expose stack traces or secrets.
- Disable or appropriately restrict production API documentation endpoints.

The separate-subdomain design requires integration testing. A shared parent domain does not automatically make cookie, CORS or CSRF behaviour safe.

## 11. Database migration and release compatibility

Database migrations are managed through Alembic.

### 11.1 Migration rules
- Every schema change must have a reviewed migration.
- Test migrations against a representative non-production database.
- Back up production before high-risk migrations.
- Prefer additive, backward-compatible changes.
- Separate destructive cleanup from the release that first stops using the old schema.
- Do not rely on application rollback to reverse a destructive database migration.
- Record migration version and outcome.
- Ensure only one controlled migration process runs at a time.

### 11.2 Expand-and-contract approach

For potentially breaking changes:
1. Add the new schema structure without removing the old structure.
2. Deploy code compatible with both forms where necessary.
3. Backfill and verify data.
4. Switch application reads/writes.
5. Confirm stability.
6. Remove obsolete schema elements in a later controlled release.

### 11.3 Cross-module database access

The logical-schema design and preferred separate module roles must be reconciled with atomic operations spanning module boundaries. Do not configure independent database roles or connections in a way that breaks required transaction atomicity. Resolve transaction ownership, connection privileges and migration ownership before production implementation.

## 12. Backup and recovery

The approved SRS and architecture establish provisional targets:
- Recovery Point Objective (RPO): no more than 24 hours.
- Recovery Time Objective (RTO): no more than 8 hours.

The Project Owner prefers backups more frequently than daily where free-tier capabilities allow, with a six-hour target considered. A six-hour backup schedule alone does not guarantee a six-hour RPO; backup completion, transaction-log coverage, storage durability and restore procedures all matter.

### 12.1 Backup scope
Plan protection for:
- PostgreSQL data and required transaction logs.
- Object-storage files and metadata.
- Application configuration needed to rebuild services.
- Migration history and release artifacts.
- Encryption-key recovery material under separate protection.

Do not place secrets or encryption keys in ordinary database backups without an approved protection design.

### 12.2 Backup controls
- Automate backups where provider capabilities support it.
- Prefer independent backup storage or failure domains.
- Encrypt backups in transit and at rest where supported.
- Restrict backup access.
- Record backup completion and failures.
- Define retention by approved policy and available capacity.
- Respect legal holds and approved retention requirements.
- Monitor storage quotas and backup job health.

### 12.3 Restore testing
- Restore backups into an isolated non-production environment.
- Verify database integrity and application compatibility.
- Verify object-storage references and file availability.
- Measure actual recovery time.
- Record the recovery point achieved.
- Document failures and corrective actions.

A backup is not validated until restoration has been demonstrated.

### 12.4 Recovery procedures

Document separate procedures for application deployment failure, database corruption or accidental data change, object-storage loss, credential compromise, provider outage/account suspension and failed migration.

Recovery must preserve evidence and audit history where feasible. Do not perform a broad database restore to fix a problem that can be corrected safely through targeted repair.

## 13. Rollback and release recovery

### 13.1 Application rollback
- Keep the previous known-good application release available where supported.
- Define a controlled rollback action.
- Verify health and critical workflows after rollback.
- Record the cause, version and outcome.
- Confirm compatibility between the previous application version and current database schema.

### 13.2 Database changes
- Prefer forward-fix or compatible rollback strategies.
- Use backward-compatible migrations to preserve application rollback options.
- Do not automatically reverse data-destructive migrations.
- Use a tested restore procedure only when warranted and after impact is understood.
- Obtain appropriate approval for recovery actions affecting academic records.

### 13.3 Release decision

The Project Owner or explicitly authorised delegate makes the production rollback/recovery decision, informed by incident impact and available evidence. Emergency actions must be recorded and reviewed.

## 14. Monitoring, logging and alerting

The operational design uses structured logs, metrics, traces and health checks. OpenTelemetry is the preferred instrumentation direction; the monitoring backend remains to be selected.

### 14.1 Application monitoring

Monitor:
- Frontend availability and key page failures.
- API availability, latency and error rates.
- Database connection saturation and query health.
- Worker/job backlog, retries and failures.
- Outbox processing delay.
- File upload, scan and download failures.
- Authentication and suspicious activity signals.
- Backup and migration outcomes.
- Resource and quota consumption.

### 14.2 Health checks

Provide distinct checks where appropriate:
- Liveness: process is running.
- Readiness: service can accept work safely.
- Dependency health: required dependencies are reachable.

Health endpoints must not disclose credentials, internal configuration or sensitive data.

### 14.3 Logging
- Use structured logs with timestamps, severity and correlation identifiers.
- Avoid passwords, tokens, session cookies, encryption keys and unnecessary learner information.
- Restrict log access.
- Define log retention and deletion rules.
- Ensure logs do not become an uncontrolled secondary store of personal information.
- Correlate frontend/API/worker operations without sensitive values in identifiers.

### 14.4 Alerting

Define actionable alerts for production availability failure, sustained API error/latency increases, database pressure, worker backlog/repeated failures, backup failure, security incident signals and provider quota risk.

Thresholds and delivery channels will be configured after provider and monitoring-tool selection. Alerts must have a response owner and documented next action.

## 15. Scheduled operations and background processing

- Use a provider or external scheduler to create durable scheduled-job records.
- The Python worker claims and executes jobs with safe locking and idempotency.
- Do not rely on an in-memory timer inside a web process for critical recurring work.
- Use bounded retries and visible failure states.
- Inspect previous outcomes before replaying jobs.
- Require approved permissions and justification for high-impact recovery/replay.
- Keep scheduled tasks observable and auditable.

The selected hosting provider must support the worker and scheduler model reliably. If not, revise the provider or topology before launch rather than weakening durability.

## 16. Dependency and supply-chain management

- Pin application dependencies using lockfiles or reproducible dependency definitions.
- Review dependency updates and changelogs.
- Remove unused packages.
- Prefer maintained packages with active security support.
- Run supported vulnerability checks.
- Keep Python and Node.js runtimes on supported versions.
- Review build actions and third-party CI actions before use.
- Pin critical GitHub Actions to immutable versions/SHAs where practical.
- Avoid executing untrusted pull-request code with privileged secrets.
- Document how urgent security updates are assessed and deployed.

## 17. Capacity and scaling strategy

Start with the simplest architecture that can safely meet the validated MVP workload.

Monitor actual active/concurrent users, API rates and latency, database CPU/storage/connections/query time, worker throughput/backlog, object-storage usage/egress, errors and provider quotas.

Scale in a measured sequence:
1. Optimise slow queries and application code.
2. Improve caching for safe, non-sensitive content.
3. Tune database indexes and connection pooling.
4. Increase suitable service resources when justified.
5. Separate worker capacity from API capacity.
6. Introduce additional infrastructure only when measured bottlenecks require it.

Do not introduce microservices or a message broker solely in anticipation of growth. Any architecture expansion requires an evidence-based design decision.

## 18. Operational procedures

Before launch, create and rehearse runbooks for:
- Production deployment.
- Application rollback.
- Database migration failure.
- Database restore.
- Object-storage recovery.
- Worker outage and stuck jobs.
- Credential rotation.
- Suspected security/privacy incident.
- Provider outage or quota exhaustion.
- Backup failure.

Each runbook should state prerequisites, authorised roles, steps, verification, communication and evidence to retain. Do not put credentials or secret recovery values in public repository documentation.

## 19. Release checklist

### Before deployment
- [ ] Pull request reviewed and merged.
- [ ] Required CI checks pass.
- [ ] Release notes and version prepared.
- [ ] Staging deployment completed.
- [ ] Critical E2E and smoke tests pass.
- [ ] Migration reviewed and tested.
- [ ] Backup status checked where release risk requires it.
- [ ] Configuration and secrets verified.
- [ ] Rollback approach available.
- [ ] Project Owner approval recorded.

### During deployment
- [ ] Deploy the approved artifact.
- [ ] Apply the controlled migration.
- [ ] Verify application readiness and health.
- [ ] Run safe production smoke checks.
- [ ] Check logs, errors and worker health.

### After deployment
- [ ] Confirm critical workflows remain available.
- [ ] Confirm background jobs and outbox processing.
- [ ] Confirm monitoring and alerts.
- [ ] Record deployment outcome and version.
- [ ] Record and resolve release defects.
- [ ] Communicate completion to relevant stakeholders.

## 20. Open deployment and DevOps validation register

| ID | Item | Required next step |
|---|---|---|
| OPS-01 | Frontend host | Compare free-tier options, custom domain, caching and regional performance |
| OPS-02 | FastAPI host | Verify persistent process, Python support, TLS and free-tier limits |
| OPS-03 | PostgreSQL provider | Verify storage, connection limits, backups, PITR and export options |
| OPS-04 | Worker hosting | Prove reliable long-running or scheduled worker support |
| OPS-05 | Object storage | Compare S3 compatibility, private buckets, egress and lifecycle controls |
| OPS-06 | Email provider | Validate transactional email capability, quotas and deliverability |
| OPS-07 | Monitoring backend | Select a maintainable free/open-source-compatible option |
| OPS-08 | DNS and TLS | Validate hostnames, certificate issuance and renewal |
| OPS-09 | Cookie/CORS/CSRF | Prove secure cross-subdomain authentication in staging |
| OPS-10 | CI/CD workflow | Implement and test GitHub Actions pipeline |
| OPS-11 | Database roles | Resolve module permissions and cross-module transaction ownership |
| OPS-12 | Backup/recovery | Demonstrate restore and measure RPO/RTO |
| OPS-13 | Cost controls | Record free-tier quotas, billing triggers and usage alerts |
| OPS-14 | Runbooks | Write and rehearse operational recovery procedures |
| OPS-15 | Release controls | Implement explicit production approval and rollback workflow |
| OPS-16 | Data location/privacy | Review provider terms, data locations and privacy obligations |

## 21. Approval and change control

This document records the initial deployment and DevOps direction for the approved MVP. It does not represent final provider selection, deployed infrastructure, tested recovery capability or proven service-level achievement.

Provider choices must be assessed against security, privacy, reliability, free-tier limits and portability. Any paid service or material change to the approved architecture requires Project Owner approval.

Production release remains subject to the approved testing plan, recorded evidence and explicit Project Owner authorization.

---

## Appendix A — Deployment sequence

1. Prepare repository structure and development configuration.
2. Establish local frontend, backend and PostgreSQL environments.
3. Implement and validate database migrations.
4. Add automated CI checks.
5. Select and provision isolated staging services.
6. Deploy frontend, API and worker to staging.
7. Configure secure domains, TLS, cookies, CORS and CSRF.
8. Configure object storage and transactional email.
9. Configure monitoring, logs, alerts and backups.
10. Execute integration, security, accessibility and performance checks.
11. Rehearse backup restoration and application rollback.
12. Obtain release approval and deploy to production.

## Appendix B — Related project documents

- [Software Requirements Specification](../02-requirements/software-requirements-specification.md)
- [System Architecture](../03-system-design/system-architecture.md)
- [Database Design](../03-system-design/database-design.md)
- [API Design](../03-system-design/api-design.md)
- [UI/UX Design](../03-system-design/ui-ux-design.md)
- [Testing Strategy and Test Plan](../04-testing/testing-strategy-and-test-plan.md)
