# System Architecture Document

**Project:** Thuto Academy of Excellence Learning Management System (LMS)  
**Document ID:** SAD-001  
**Version:** 0.1  
**Status:** Approved architectural direction — technical validation and detailed design outstanding  
**Owner:** Project Owner, Thuto Academy of Excellence  
**Last updated:** 18 December 2026

---

## Document control

| Item | Value |
|---|---|
| Document purpose | Describe the proposed logical and deployment architecture of the LMS |
| Authority | Project Owner |
| Related baseline | Approved Software Requirements Specification (SRS), version 1.0 |
| Repository | `Pahblo-420/thuto-academy-lms` |
| Approval meaning | The Project Owner has approved the architectural direction and decisions captured during Phase 3 discussions |
| Outstanding work | Detailed design, compatibility checks, provider/library selection, implementation and verification |

> **Status note:** Approval of this architecture direction does not claim that hosting-provider capabilities, free-tier limits, security controls, performance targets or recovery objectives have already been demonstrated. Items requiring validation are explicitly identified below.

## 1. Introduction

### 1.1 Purpose

This document describes the high-level architecture for the Thuto Academy of Excellence LMS. It establishes the system's principal components, logical modules, technology direction, communication patterns, data boundaries, security approach, file handling, background processing, deployment model and operational safeguards.

It provides the architectural foundation for the subsequent database, API, UI/UX and implementation designs.

### 1.2 Scope

The architecture supports the approved LMS MVP for supplementary education, initially serving Grades 10–11 Mathematics and Physical Sciences.

The system supports student and teacher accounts, Academy and platform administration, courses, enrolments and groups, learning content, assessments, submissions, grading, progress, attendance, announcements, notifications, reporting, imports and exports, audit and support workflows.

The architecture does not add features excluded from the approved MVP. In particular, it does not introduce a parent portal, native mobile applications, live lessons, direct messaging, an AI tutor or complex billing.

### 1.3 Architectural principles

1. **Requirements traceability:** Architecture must support the approved SRS and its functional and non-functional requirements.
2. **Modular monolith first:** Begin with one cohesive backend application and strong internal module boundaries rather than independently deployed microservices.
3. **Clear ownership:** Each module owns its business rules and data structures.
4. **Least privilege:** Users, modules, processes and infrastructure receive only the access they require.
5. **Secure by default:** Protected resources remain inaccessible unless identity and authorization can be verified.
6. **Durable business operations:** Important business changes and their corresponding outbox records are committed atomically.
7. **Resilience without false success:** Failed secondary work can be retried, but the system must never report an uncommitted operation as successful.
8. **Portable and cost-conscious:** Prefer open standards, open-source technologies and provider-neutral interfaces. Use free tiers during development and initial launch where practical.
9. **Privacy and data minimisation:** Protect student and staff information; do not place credentials or real student records in public documentation or test environments.
10. **Incremental evolution:** Permit components to be separated or scaled later when justified by evidence.

## 2. Architecture drivers and constraints

### 2.1 Requirements drivers

The design is driven by the approved SRS, including:

- Role-based access combined with contextual authorization.
- Strong separation of institutional data and permissions.
- Course, group and enrolment lifecycle rules.
- Assessment integrity, submission history and grading controls.
- Auditability of significant administrative and academic actions.
- Privacy requests, consent records where appropriate, and category-specific retention.
- Accessible, responsive interfaces targeting WCAG 2.2 AA.
- A target of 50 concurrent users and 95% of ordinary requests within two seconds.
- A monthly availability target of 99.5%.
- Daily backups, with approved recovery targets of RPO no greater than 24 hours and RTO no greater than 8 hours.

These are approved requirements, not claims of achieved performance or service levels. They must be validated against the chosen hosting and storage providers.

### 2.2 Cost and portability constraints

- Development and initial launch should use free-tier services where feasible.
- Paid services may be considered later only where growth or demonstrated operational needs justify them and the Project Owner approves.
- No service should be assumed to be free indefinitely.
- Provider limits, quotas, inactivity policies, backup features, egress charges and worker-runtime restrictions must be checked before deployment.
- Avoid unnecessary provider-specific dependencies.

### 2.3 Operating environments

Three separate environments are required:

| Environment | Purpose | Data policy |
|---|---|---|
| Development | Local implementation and debugging | Synthetic or anonymised data only |
| Testing | Automated and manual verification | No real student personal data |
| Production | Live Academy service | Protected real records and production credentials |

Each environment must use separate configuration and credentials. Production data and secrets must not be copied into development or testing.

## 3. Architecture overview

### 3.1 Architectural style

The initial system will use a **modular monolith**.

The backend is one deployable FastAPI application containing separately organised logical modules. Modules communicate through defined in-process interfaces and events. The initial design uses one relational database deployment with separate logical schemas for module data ownership.

This approach reduces initial operational complexity while retaining clear boundaries that can support later extraction of selected components if justified.

### 3.2 High-level logical view

The system is organised into the following layers:

1. **Users and clients:** Students, teachers, Academy Administrators and Platform Administrators access the LMS through a web browser.
2. **Web frontend:** Astro provides page structure, routing and public/static content; React provides interactive application experiences.
3. **API and application layer:** FastAPI exposes versioned REST endpoints, performs authentication and request handling, and coordinates application use cases.
4. **Domain modules:** Fourteen logical modules own their respective business rules and data.
5. **Persistence:** PostgreSQL stores structured records, module schemas, durable job records and outbox events.
6. **Object storage:** An S3-compatible service stores uploaded files; PostgreSQL stores file metadata and references.
7. **Background processing:** A separate Python worker process performs durable asynchronous work.
8. **Operations and security:** CI/CD, monitoring, logging, backups, audit and incident processes support the application.

### 3.3 Conceptual component diagram

```mermaid
flowchart TB
    U[Students, Teachers and Administrators]
    FE[Astro + React + TypeScript Frontend]
    API[FastAPI REST API]
    MOD[14 Logical Backend Modules]
    DB[(PostgreSQL: 14 logical schemas)]
    OBJ[(S3-compatible Object Storage)]
    JOB[Python Background Worker]
    OUT[Transactional Outbox and Durable Jobs]
    OBS[Logs, Metrics, Traces and Alerts]

    U --> FE
    FE -->|HTTPS, secure session| API
    API --> MOD
    MOD --> DB
    MOD --> OBJ
    MOD --> OUT
    OUT --> JOB
    JOB --> DB
    JOB --> OBJ
    API --> OBS
    JOB --> OBS
```

This is a logical view. It does not prescribe final network topology, provider products or physical server counts.

## 4. Technology architecture

| Area | Selected direction | Status and notes |
|---|---|---|
| Frontend framework | Astro | Selected |
| Interactive UI | React | Selected |
| Frontend language | TypeScript | Selected |
| Styling | Tailwind CSS and CSS Modules | Selected |
| Local UI state | React state, reducers, Context and custom hooks | Selected |
| Server state | TanStack Query | Selected |
| Forms and validation | React Hook Form and Zod | Selected |
| Backend language | Python | Confirmed preference |
| Backend framework | FastAPI | Selected |
| ORM | SQLAlchemy | Selected |
| Database | PostgreSQL | Preferred; final product/provider and deployment validation remain outstanding |
| Database migrations | Alembic | Selected |
| Password hashing | Argon2id | Selected |
| Frontend testing | Vitest, React Testing Library and Playwright | Selected |
| CI/CD | GitHub Actions | Selected; free-tier limits to be checked |
| Background jobs | Established PostgreSQL-backed Python job library | Direction selected; library not yet selected |
| Object storage | S3-compatible object storage | Selected abstraction; provider not yet selected |
| Observability | OpenTelemetry and open-source monitoring/logging tools where feasible | Direction selected; exact stack/provider to validate |

Technology versions, supported runtime versions and exact provider products will be pinned during implementation planning and dependency selection.

## 5. Logical module architecture

The backend contains fourteen logical modules. The modules are separate areas of responsibility within the initial monolithic deployment.

| No. | Module | Primary responsibility |
|---:|---|---|
| 1 | Identity & Access | Authentication, sessions, roles, permissions and authorization interfaces |
| 2 | Student Management | Student profiles, student identifiers and student account-related records |
| 3 | Course Management | Subjects, courses, academic structures and course configuration |
| 4 | Enrolment & Groups | Enrolments, group membership, transfers and enrolment lifecycle |
| 5 | Learning Content | Learning resources, content metadata and content organisation |
| 6 | Assessment | Assessments, question banks, questions and assessment configuration |
| 7 | Submissions & Grading | Attempts, submissions, grading, feedback, extensions and appeals |
| 8 | Learning Progress | Progress records, learning goals and interventions |
| 9 | Attendance | Attendance records and attendance workflows |
| 10 | Announcements | Announcement creation, targeting and publication |
| 11 | Notifications | Notification generation, delivery tracking and retry coordination |
| 12 | Reporting & Analytics | Academic and operational reporting, analytics and exports |
| 13 | Administration | Platform and Academy configuration, operational administration and controlled workflows |
| 14 | Audit | Protected audit records and audit-query interfaces |

### 5.1 Module ownership

Each module owns its tables, validation rules and business operations. Other modules must not directly modify another module's data.

Cross-module interactions use documented interfaces and events. Selective database foreign keys may be used where referential integrity requires them, but they must not become an excuse for uncontrolled cross-module writes or tightly coupled migrations.

The detailed database design will identify ownership of every table and relationship.

### 5.2 Business operation ownership

A significant business operation has one owning module responsible for coordinating it.

For example, Enrolment & Groups owns a student group transfer and commits its authoritative enrolment/group changes in one transaction. Other modules respond to the resulting event where necessary.

Failure of a secondary activity, such as notification delivery, must not undo a successfully committed primary operation.

## 6. Module communication and transaction patterns

### 6.1 Synchronous communication

Modules use in-process interfaces for operations requiring an immediate result, including:

- Authorization decisions.
- Required business-rule validation.
- Enrolment and access checks.
- Submission acceptance checks.
- Other validations that must succeed before a command can be accepted.

If a required validation or authorization check cannot be completed, the operation fails safely. The system must not claim that a protected operation or submission was accepted.

### 6.2 Asynchronous communication

Events and background jobs handle work that can safely occur after the primary transaction commits, including:

- Notifications and email delivery.
- Report generation.
- Scheduled retention processing.
- Non-critical analytics updates.
- Other retryable secondary work.

Lightweight, non-critical tasks may use FastAPI background facilities only when losing the task during process shutdown is acceptable. Durable work must be persisted and processed by the dedicated Python worker.

### 6.3 Transactional outbox

Important business events use the transactional outbox pattern:

1. The owning module performs its business change.
2. The corresponding outbox event is written in the same database transaction.
3. Both are committed together or both are rolled back.
4. A worker reads pending outbox events and delivers them to handlers.
5. Handlers are idempotent because delivery may occur more than once.
6. Failed events are retried and eventually escalated for controlled recovery.

The delivery guarantee is **at least once**, not exactly once.

### 6.4 Failure handling

- Atomic operations roll back fully when a required step fails before commit.
- Secondary asynchronous failures do not reverse an already committed primary operation.
- Durable jobs and events use bounded retries and backoff.
- Repeated failures become visible for authorized administrative recovery.
- Retry and deliberate replay are distinct operations and require appropriate permissions.
- Recovery actions are audited and must not create duplicate submissions, grades, transfers or other business effects.
- Circuit breakers protect the application from repeated calls to failing dependencies. Shared state is required if multiple application instances are used.

Exact retry limits, backoff values, circuit-breaker thresholds and job lease durations are detailed-design decisions.

## 7. Database architecture

### 7.1 Logical structure

The selected direction is one PostgreSQL database deployment with fourteen logical schemas, one for each backend module:

- `identity_access`
- `student_management`
- `course_management`
- `enrolment_groups`
- `learning_content`
- `assessment`
- `submissions_grading`
- `learning_progress`
- `attendance`
- `announcements`
- `notifications`
- `reporting_analytics`
- `administration`
- `audit`

The schema names are proposed identifiers and may be refined consistently during database implementation.

### 7.2 Data access and integrity

- SQLAlchemy provides application persistence.
- Alembic manages version-controlled schema migrations.
- PostgreSQL constraints enforce structural integrity.
- FastAPI application services enforce business rules.
- Cross-schema foreign keys are selective and documented.
- Cross-module writes are prohibited except through the owning module's interfaces.
- Database transactions protect operations requiring atomic consistency.
- Pessimistic row-level locking is used for critical enrolment/group transfer operations where concurrent changes could violate business rules.
- Optimistic concurrency may be used for suitable ordinary updates.

### 7.3 Database permission design — validation required

A preference was selected for separate PostgreSQL roles/accounts per module with limited schema permissions and a separate privileged migration account.

This must be reconciled with the requirement for atomic transactions that may involve multiple modules. Separate connection pools or sessions can create separate database connections and prevent a single transaction from covering all required writes.

The detailed design must choose a safe implementation that preserves both least privilege and required transaction boundaries. Options to evaluate include carefully scoped application database roles, connection-role management, and transaction ownership. No implementation should be assumed until this compatibility issue is resolved and tested.

### 7.4 Environments and migrations

Development, testing and production use separate databases and credentials. Migrations are reviewed and tested before production deployment. Production schema creation must not be performed automatically at application startup.

## 8. Authentication, authorization and security architecture

### 8.1 Authentication

The initial authentication model uses verified email addresses and passwords.

- Passwords are hashed using Argon2id.
- Password reset uses secure, single-use recovery tokens.
- Login and recovery endpoints are rate-limited.
- Temporary progressive lockout controls protect accounts while avoiding easy account-denial abuse.
- MFA uses authenticator applications based on TOTP.
- MFA is mandatory for administrators and optional for teachers; it is not mandatory for students in the MVP.
- MFA recovery uses one-time recovery codes and controlled administrator-assisted recovery.
- Password reset and administrator MFA reset revoke existing sessions as defined by the approved requirements.

### 8.2 Session management

The browser application initially uses secure server-managed sessions rather than requiring browser-managed bearer tokens.

Session protections include:

- Secure, HTTP-only cookies.
- HTTPS.
- Appropriate SameSite settings.
- CSRF protection for state-changing requests.
- Inactivity expiry and maximum session lifetime.
- Reauthentication for sensitive actions where required.
- Stricter controls for administrator sessions.
- Immediate session revocation on relevant account or security changes.

Exact timeout values and cookie settings will be specified and tested in detailed security design.

### 8.3 Authorization

Authorization combines role-based access control (RBAC) with contextual checks.

Roles establish general permissions. Contextual checks consider factors such as:

- Active role.
- Academy or institutional boundary.
- Teacher assignment to a group.
- Student membership and enrolment state.
- Resource ownership and scope.
- Workflow state and operation sensitivity.

Identity & Access exposes a centralized in-process authorization interface. Each module remains responsible for enforcing its own business rules and protecting its own data. Authorization fails closed when a required decision cannot be verified.

Multiple roles may be assigned to an account. Switching the active role does not bypass contextual authorization. Role and permission changes take effect immediately, and protected operations recheck authorization before committing where necessary.

### 8.4 Administrative safeguards

Sensitive actions use dedicated permissions, mandatory reasons where specified, audit records and risk-based review. These include MFA recovery, permission grants, retention-policy changes, exceptional event recovery and access to sensitive records.

The system protects the last active Academy Administrator from ordinary removal or deactivation.

### 8.5 Audit and security monitoring

The Audit module stores application-level business and security audit records. Audit records are immutable through ordinary application workflows; corrections are recorded as new events.

Database activity monitoring provides additional visibility into privileged access and infrastructure-level activity.

Application-level immutability alone does not guarantee protection against a privileged database or infrastructure administrator. Tamper-evident or separately protected audit storage must be evaluated in detailed security design.

Suspicious activity generates appropriately scoped alerts. Formal security incidents have controlled lifecycles, assigned responsibility, investigation records and audited closure.

### 8.6 Privacy and data protection

The architecture supports personal-data access, correction and deletion requests, consent records where consent is an appropriate lawful basis, guardian-authority records where legally required, and category-specific retention policies.

Deletion workflows must consider legal and academic retention obligations, legal holds and approved disposal rules. The system must not assume that every processing activity relies on consent or that every deletion request requires immediate erasure.

POPIA interpretation, retention periods, children's information requirements, guardian authority, consent wording and statutory response deadlines require appropriate legal/policy validation. This document does not claim legal compliance merely by describing technical controls.

## 9. API architecture

### 9.1 API style and versioning

The backend exposes a REST API using JSON for ordinary request and response payloads.

The initial API prefix is `/api/v1/`. Backward-compatible enhancements remain within the current version. Breaking API changes require a new major API version, such as `/api/v2/`.

API versioning is separate from application release versioning.

### 9.2 API conventions

The API uses consistent conventions for:

- Success and error response structures.
- Validation errors.
- Pagination and filtering.
- Date/time formats and status values.
- Request/correlation identifiers.
- Authentication and authorization failures.
- Rate-limit responses.
- Safe error messages that do not expose internal secrets or implementation details.

FastAPI's OpenAPI documentation endpoints (`/docs`, `/redoc` and `/openapi.json`) are enabled in development and testing and disabled in production by default.

### 9.3 API security

The frontend communicates with the API over HTTPS. The deployment uses a narrowly configured CORS policy, credentialed requests only where required, secure cookies and CSRF protection. Rate limits are layered by endpoint, user, IP and operation sensitivity, using shared state if multiple API instances are deployed.

Exact origins, headers, cookie domains, CSRF mechanism and limits will be defined during API and security design.

## 10. Frontend architecture

### 10.1 Astro and React integration

Astro provides the web application's page structure, routing, layouts and suitable static or server-rendered content. React components provide rich interactivity for areas such as:

- Dashboards.
- Assessments and question interactions.
- Submission workflows.
- Grading interfaces.
- Forms and data tables.
- Progress and reporting views.

Astro and React form one integrated frontend architecture, not two independent user-facing applications.

### 10.2 Public and protected content

Public informational pages may be statically generated where appropriate.

Authenticated LMS pages and private student, teacher or administrative information must be dynamically protected. Private responses must not be included in public static output or publicly shared caches. Server-side authorization remains authoritative regardless of frontend routing or visibility.

### 10.3 Frontend engineering

- TypeScript is used for application code.
- Tailwind CSS provides common styling utilities and shared design tokens.
- CSS Modules support complex component-specific styles.
- React built-in state tools manage local UI state.
- TanStack Query manages server state and cache invalidation.
- React Hook Form and Zod support client-side form handling and validation.
- The backend independently validates all submitted data.
- Shared UI components and feature-specific components follow a hybrid feature-based organisation.

Accessibility is built into component development, targeting WCAG 2.2 AA.

## 11. File and object-storage architecture

### 11.1 Storage model

Object storage holds file contents. PostgreSQL stores file metadata, ownership attribution, version references, storage keys, scan status, retention state and resource relationships.

The application uses an S3-compatible abstraction to reduce provider lock-in.

### 11.2 Upload flow

Uploads use a hybrid approach:

- Small files pass through FastAPI.
- Larger files may use short-lived presigned upload URLs after FastAPI authorizes the operation.
- The backend verifies the uploaded object before recording it as accepted.
- Both paths enforce file size, allowed type, ownership, integrity and applicable security checks.
- Randomized storage identifiers are used rather than exposing predictable internal paths.

The threshold between upload methods is a detailed-design setting.

### 11.3 Malware scanning and quarantine

Files are not available to other users until required security scanning succeeds.

- Small files are scanned during the upload process.
- Larger files are placed in quarantine for background scanning.
- Files that pass are marked available.
- Files that fail remain blocked and are escalated appropriately.
- Scanner unavailability fails safely; unscanned files are not made available.

The file lifecycle includes states such as Quarantined, Scanning, Available, Rejected and Scan Failed. Exact state transitions and scanner/provider selection remain to be designed.

### 11.4 Downloads

Downloads use a hybrid approach:

- Backend-mediated streaming for particularly sensitive files.
- Short-lived presigned download URLs for ordinary authorized files.

FastAPI checks current authorization before issuing or streaming a download. A presigned URL is a temporary bearer capability and must have a carefully controlled lifetime. Direct URLs must not bypass the system's access policy.

### 11.5 File versions, ownership and permissions

Version history and retention depend on file category. Course materials, assessment-related files and academic submissions preserve relevant historical versions. Temporary files follow shorter category-specific rules.

Files are institutional assets of Thuto Academy, with uploader attribution and resource relationships retained. Deactivating an uploader must not remove institutional files.

Files inherit permissions from their parent resource by default. Additional restrictions apply to sensitive files. Revocation of access to a parent resource must revoke inherited access to its files.

### 11.6 File limits and retention

Authorized administrators can configure category-specific upload limits within platform-wide maximums. Changes require appropriate permission, justification and audit.

Routine temporary files may be deleted automatically after approved retention periods. Important academic and administrative records require the prescribed review process before disposal. Legal holds and restrictions prevent deletion. Disposal outcomes and failures are logged.

## 12. Background processing architecture

### 12.1 Worker deployment

A dedicated Python worker processes durable jobs. Initially it may run in the same hosting environment as FastAPI, but it runs as a separate process with independent health monitoring. The design allows independent deployment and scaling later.

### 12.2 Job persistence and library

The selected direction is an established Python job library backed by PostgreSQL. The exact library has not yet been selected. It must be evaluated for persistence, scheduling, retries, concurrency control, worker recovery, observability and compatibility with the intended hosting environment.

A separate message broker is not required initially unless evidence shows it is necessary.

### 12.3 Priority and fair scheduling

Jobs use priority categories with fair scheduling so urgent work receives timely processing without starving lower-priority work.

Provisional examples include security escalation, assessment processing, notifications, report generation and routine cleanup. Exact priority assignments and scheduling policy will be set during implementation design.

### 12.4 Recovery and idempotency

Workers use persistent job state, controlled retries, backoff and recovery of interrupted work. A worker crash must not automatically be interpreted as proof that a job did not complete.

Before repeating a consequential operation, the worker checks recorded outcomes and uses idempotency controls to prevent duplicate effects. Jobs exceeding retry limits are escalated for authorized review.

## 13. Deployment and infrastructure architecture

### 13.1 Initial deployment topology

The selected logical deployment uses separate frontend and API deployments under a unified domain:

- `lms.thutoacademy.co.za` — Astro frontend.
- `api.thutoacademy.co.za` — FastAPI backend.

The PostgreSQL database and object storage are private service dependencies and must not be exposed as public application endpoints.

The Python worker initially runs separately as a process in the same hosting environment where feasible. The exact provider topology depends on verified free-tier support.

### 13.2 Environment separation

Each environment has its own database, credentials, secrets and configuration. Production is isolated from development and testing. Real student data must not be used in development or testing.

### 13.3 CI/CD and release process

GitHub Actions is the selected CI/CD platform, subject to free-tier and runner limits.

The workflow includes applicable formatting, linting, type checks, tests, security checks and build verification. GitHub Flow is used with short-lived branches and pull requests. Automated checks are combined with Project Owner review.

Production releases are controlled:

1. Merge an approved change.
2. Deploy to the test environment.
3. Verify relevant checks and health.
4. Obtain explicit Project Owner approval for production.
5. Deploy to production.
6. Run post-deployment health checks.
7. Record the release and recovery information.

Semantic Versioning is used for application releases. API versioning remains independent.

### 13.4 Rollback

Application rollback should restore a known-good application release where possible. Database changes should favour backward-compatible migrations. An application deployment failure must not automatically trigger a full database restore. Database recovery must be selected carefully to avoid losing valid academic records or audit history.

## 14. Reliability, monitoring, backup and recovery

### 14.1 Observability

The system adopts an open-standards and open-source-first observability direction, including structured application logs, metrics, distributed traces, error tracking, health checks and operational/security alerts.

OpenTelemetry is the preferred instrumentation direction. Exact metrics, dashboards and monitoring products will be selected after provider and resource validation.

Logs must not contain passwords, session tokens, recovery codes or unnecessary sensitive student information.

### 14.2 Health and failure monitoring

The API, worker, database connectivity, object-storage integration and critical dependencies require appropriate health and readiness checks. Alerts must distinguish service availability from background queue health and delayed processing.

### 14.3 Backup strategy

The selected backup direction includes:

- Automated daily backups.
- More frequent backups, targeting six-hour intervals where free-tier capabilities allow.
- Point-in-time recovery/WAL archiving where supported.
- Pre-migration and pre-release backups.
- Backup integrity checks.
- Periodic restoration tests.
- An independent backup copy where a suitable free option is available.

Backup storage must be protected separately from ordinary application access.

### 14.4 Recovery targets and validation

The approved SRS targets are:

- **RPO:** no more than 24 hours.
- **RTO:** no more than 8 hours.

Six-hour backup scheduling alone does not guarantee a six-hour RPO. Actual recovery capability depends on backup completion, WAL/PITR availability, storage retention, provider limits and tested restoration procedures.

The selected free-tier infrastructure must be evaluated against the approved RPO, RTO and availability targets. Any gap must be documented transparently and presented to the Project Owner; the system must not claim these targets are achieved before evidence exists.

### 14.5 Operational recovery

Durable event and job failures support automated retries, controlled replay and administrative recovery with granular permissions. High-impact recovery uses the previously selected approval safeguards, emergency justification and post-recovery review. Overdue reviews are escalated automatically where the supporting scheduler and notification services are operational.

## 15. Security architecture summary

The system applies defence in depth across:

- HTTPS for application traffic.
- Secure session cookies and CSRF protection.
- Password hashing with Argon2id.
- TOTP-based MFA for administrators.
- Hybrid RBAC and contextual authorization.
- Fail-closed authorization and required validation.
- Layered rate limiting and progressive lockout.
- Least-privilege application and database access.
- Application-managed encryption for selected sensitive fields, in addition to provider/database encryption at rest.
- Protected environment-based secrets initially, with an abstraction for future KMS integration.
- Safe file upload, quarantine and scanning.
- Immutable-through-application audit records and database activity monitoring.
- Security alerts and incident management.
- Separate production credentials and data.
- Protected backups and tested restoration.

Field-level encryption choices, key rotation, key recovery and tamper-evident audit storage require detailed security design. Encryption keys must not be stored in the same database as the encrypted data or committed to the repository.

## 16. Key architecture decisions

The following table records the selected architectural direction. It is a summary, not a substitute for the detailed decisions captured in this document and prior project discussions.

| Decision area | Selected direction |
|---|---|
| Overall style | Modular monolith |
| Module boundaries | Fourteen logical modules with explicit ownership |
| Module communication | Synchronous in-process interfaces plus asynchronous events |
| Important events | Transactional outbox and at-least-once delivery |
| Backend | Python and FastAPI |
| ORM and migrations | SQLAlchemy and Alembic |
| Database | PostgreSQL preferred; final confirmation/provider validation outstanding |
| Database layout | One database deployment with fourteen logical schemas |
| API | Versioned REST API under `/api/v1/` |
| Authentication | Email/password and secure server-managed browser sessions |
| Authorization | Hybrid RBAC and contextual authorization |
| MFA | TOTP authenticator applications for administrators; optional for teachers |
| Frontend | Astro + React + TypeScript |
| Frontend state | React built-in local state and TanStack Query server state |
| Frontend validation | React Hook Form and Zod, with backend validation |
| File storage | S3-compatible object storage with metadata in PostgreSQL |
| Upload/download | Hybrid flows with authorization checks |
| Malware scanning | Quarantine and hybrid scanning before availability |
| Background work | Dedicated Python worker and PostgreSQL-backed job library |
| Job scheduling | Priority queues with fair scheduling |
| Deployment | Separate frontend and API deployments under a unified domain |
| CI/CD | GitHub Actions and controlled production releases |
| Infrastructure policy | Free-tier first; paid services require justification and approval |
| Observability | Open standards and open-source-first |
| Backup | Daily plus more frequent backups where supported; PITR where available |

## 17. Technical validation register

The following are validation tasks, not reasons to reopen every approved architectural choice.

| ID | Validation item | Required evidence |
|---|---|---|
| TV-001 | PostgreSQL product and free-tier hosting | Confirm provider, limits, backups, connection limits, inactivity and data location |
| TV-002 | Database role model and atomic transactions | Demonstrate least privilege without breaking required cross-module transaction boundaries |
| TV-003 | PostgreSQL-backed job library | Confirm durable persistence, retry, scheduling, concurrency and interrupted-job recovery |
| TV-004 | Free-tier worker hosting | Confirm continuous execution, restart behaviour, scheduler support and resource quotas |
| TV-005 | Frontend/API session arrangement | Test secure cross-subdomain cookies, CORS, CSRF, session revocation and browser behaviour |
| TV-006 | Object-storage provider | Confirm S3 compatibility, presigned URLs, lifecycle policies, quotas, egress and cost limits |
| TV-007 | Malware scanning | Select scanner and verify quarantine, file-type handling, failure behaviour and resource requirements |
| TV-008 | Backup and recovery | Demonstrate backup integrity and restore within approved RPO/RTO targets |
| TV-009 | Observability stack | Confirm resource footprint, retention, alert delivery and free-tier suitability |
| TV-010 | Security and privacy controls | Verify implementation and obtain appropriate legal/policy review for POPIA-related obligations |
| TV-011 | Performance and availability | Test the approved concurrency, response-time and availability targets in a representative environment |
| TV-012 | Audit protection | Evaluate tamper-evident or separately protected audit storage against the threat model |

## 18. Risks and architectural trade-offs

1. **Single application deployment:** A modular monolith is simpler initially, but poor module boundaries can create coupling. Enforce module interfaces and ownership in code review and tests.
2. **Shared database:** One database reduces operational overhead but requires disciplined schema permissions, migration ownership and transaction design.
3. **Free-tier limitations:** Free providers may sleep, restrict background execution, limit backups or change quotas. Verify capabilities and disclose gaps.
4. **Presigned URLs:** A URL is a temporary bearer capability. Keep expiry short, avoid logging it and never treat it as a replacement for authorization at issuance.
5. **Asynchronous delivery:** At-least-once processing can produce repeated deliveries. Handlers must be idempotent and consequential outcomes must be checked before retry.
6. **Central authorization:** A shared authorization interface promotes consistency but must avoid circular module dependencies and excessive coupling.
7. **Field-level encryption:** It improves protection for selected fields but affects searching, indexing, key rotation and recovery. Select fields only after data classification.
8. **Operational complexity:** Monitoring, workers, scanning and recovery require resources and maintenance. Introduce only the capabilities needed for the approved MVP and verify free-tier feasibility.

## 19. Security, privacy and documentation boundaries

This document is intended for project and portfolio review. It must not contain production secrets, credentials, private keys, actual student records, personal contact information of students or staff, or security-sensitive operational values.

Public project documentation describes architecture and controls without disclosing exploitable implementation details. Real operational runbooks and sensitive configuration must be access-controlled separately.

## 20. Traceability and related documents

This architecture is derived from the approved requirements baseline:

- `docs/02-requirements/software-requirements-specification.md`
- `docs/02-requirements/functional-requirements.md`
- `docs/02-requirements/non-functional-requirements.md`
- `docs/02-requirements/requirements-discovery.md`
- `docs/02-requirements/user-stories.md`
- `docs/02-requirements/use-case-model.md`

It will be refined by the following Phase 3 deliverables:

- `docs/03-system-design/database-design.md`
- `docs/03-system-design/erd.md`
- `docs/03-system-design/api-design.md`
- `docs/03-system-design/ui-ux-design.md`

The detailed designs must remain consistent with this architecture and the approved SRS. Any material change to the approved requirements or architectural direction must follow project change control.

## 21. Approval and change history

### 21.1 Architectural direction approval

| Approval item | Status |
|---|---|
| Overall modular-monolith direction | Approved by Project Owner |
| Frontend and backend technology direction | Approved by Project Owner |
| Logical module boundaries and ownership direction | Approved by Project Owner |
| Database architecture direction | Approved by Project Owner, with technical validation outstanding |
| API, authentication and authorization direction | Approved by Project Owner |
| File and background-processing direction | Approved by Project Owner |
| Deployment, CI/CD and operational direction | Approved by Project Owner, with provider feasibility outstanding |
| Detailed design and implementation verification | Outstanding |

**Approval statement:** The Project Owner has approved the architectural direction consolidated in this document. Approval does not waive the technical validation tasks listed in Section 17, nor does it assert that implementation, testing, legal review or operational targets have been completed.

### 21.2 Change history

| Version | Date | Description |
|---|---|---|
| 0.1 | 18 December 2026 | Initial consolidated System Architecture Document recording the Project Owner-approved architectural direction and outstanding validation tasks. |
