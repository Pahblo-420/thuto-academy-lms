# Implementation Roadmap and Development Work Breakdown Structure

**Project:** Thuto Academy of Excellence Learning Management System  
**Document ID:** THUTO-IMPL-ROADMAP-001  
**Version:** 1.0  
**Status:** Approved planning baseline  
**Owner:** Project Owner / Lead Developer  
**Last updated:** 18 December 2026

---

## 1. Purpose

This document turns the approved requirements and system-design baselines into a practical, dependency-aware implementation sequence. It identifies the major work packages, expected outputs, dependencies and acceptance criteria so development can proceed in small, verifiable increments.

This is a roadmap, not a fixed calendar schedule. Dates and effort estimates will be added only after the available development time and actual task complexity are known.

## 2. Planning baseline

Implementation must remain traceable to these approved project documents:

- [Software Requirements Specification](../02-requirements/software-requirements-specification.md)
- [System Architecture](../03-system-design/system-architecture.md)
- [Database Design](../03-system-design/database-design.md)
- [API Design](../03-system-design/api-design.md)
- [UI/UX Design](../03-system-design/ui-ux-design.md)
- [Testing Strategy and Test Plan](../04-testing/testing-strategy-and-test-plan.md)
- [Deployment and DevOps Strategy](../05-deployment-operations/deployment-and-devops-strategy.md)
- [Security and Privacy Plan](../06-security-privacy/security-and-privacy-plan.md)

The approved direction is a modular monolith with a Python/FastAPI backend, SQLAlchemy, PostgreSQL, Alembic, and an Astro + React + TypeScript frontend. The frontend uses Tailwind CSS, React Hook Form, Zod and TanStack Query. GitHub Actions is the planned CI platform.

These are architectural choices, not proof that every library, host or provider has been validated. Open validation items in the design documents remain open until tested and recorded.

## 3. Scope and delivery principles

### 3.1 MVP scope

The first release supports supplementary learning for Grades 10 and 11 Mathematics and Physical Sciences. It will implement the approved MVP requirements for identity and access, student and teacher administration, courses, enrolments and groups, learning content, assessments, submissions and grading, progress, attendance, announcements, notifications, reporting, administration and audit.

The MVP exclusions in the SRS remain excluded unless formally approved through change control. In particular, do not quietly expand scope to include native mobile applications, live lessons, an AI tutor, parent portal, direct messaging, WhatsApp messaging or complex billing.

### 3.2 Delivery principles

1. **Build in vertical slices.** Each increment should connect the user interface, API, business rules and persistence for a small usable capability.
2. **Keep module boundaries.** Modules own their rules and data; other modules use defined application interfaces.
3. **Prove critical assumptions early.** Free-tier hosting, database capabilities, secure cross-subdomain sessions, background processing, object storage and backups must be tested before production depends on them.
4. **Security and privacy are continuous work.** Authorization, data minimisation, audit and safe handling of student information are part of each feature, not a final add-on.
5. **Automate repeatable checks.** Add tests and CI checks as the relevant code is introduced.
6. **Prefer free tiers during development and initial launch.** Any paid service or material cost requires explicit review and approval before adoption.
7. **Keep public project documentation safe.** Never commit credentials, tokens, private student information, real assessment submissions or operational secrets.
8. **Learn by doing.** The Project Owner performs the implementation tasks. Guidance should explain the next task, why it matters, how to approach it and how to verify it; the assistant should not silently take over the user's coding work.

## 4. Delivery milestones

| Milestone | Outcome | Exit condition |
|---|---|---|
| M0 — Readiness | Repository and local development workflow are ready | Application skeletons run locally; documented setup is repeatable |
| M1 — Technical foundation | Frontend, backend, database and CI foundations work together | Health checks, first migration and automated checks pass |
| M2 — Secure identity | Users can authenticate and receive appropriate permissions | Authentication, session lifecycle and authorization tests pass |
| M3 — Core academic setup | Academy staff can manage students, courses, groups and enrolments | Core workflows pass API and UI tests |
| M4 — Learning delivery | Teachers can publish content and assessments; students can access assigned learning | Access rules and learning workflows pass end-to-end tests |
| M5 — Academic operations | Submissions, grading, progress and attendance work | Academic records are consistent, permission-checked and auditable |
| M6 — Communication and oversight | Announcements, notifications, reporting and administration work | Delivery, access control and audit behaviour are verified |
| M7 — Release readiness | Security, accessibility, performance, recovery and operational checks are complete | All release gates are satisfied and outstanding risks are accepted |
| M8 — Controlled launch | MVP is deployed and monitored | Production smoke tests pass; rollback and incident procedures are available |

Milestones are outcome-based. Work may be reorganised when evidence shows a safer or simpler dependency order, while preserving scope and traceability.

## 5. Work breakdown structure

Each work package has a unique ID. The listed dependencies are logical prerequisites, not necessarily separate calendar phases.

### WP-00 — Project and repository readiness

**Tasks**
- 00.1 Review repository structure, branch protection and contribution workflow.
- 00.2 Establish a short-lived feature-branch and pull-request workflow.
- 00.3 Confirm documentation index and links between requirements, design, implementation and tests.
- 00.4 Establish issue labels or a lightweight task board for work-package tracking.
- 00.5 Add safe example environment configuration and ensure secret files are ignored.
- 00.6 Record decisions and changes to the approved baseline.

**Deliverables:** Working repository workflow, implementation task board, updated documentation index and safe configuration template.

**Dependencies:** None.

**Acceptance criteria:** A small documentation-only branch can be created, reviewed, merged and traced to a task; no secrets or personal student data are committed.

### WP-01 — Local development environment

**Tasks**
- 01.1 Install and verify the required language runtimes and package managers.
- 01.2 Establish the Python virtual environment and dependency management approach.
- 01.3 Establish the frontend package-management and development commands.
- 01.4 Configure local PostgreSQL for development and testing.
- 01.5 Define environment-variable loading and validation.
- 01.6 Document setup, startup, shutdown and common troubleshooting steps.

**Deliverables:** Repeatable local development setup and developer README.

**Dependencies:** WP-00.

**Acceptance criteria:** The Project Owner can follow the documented instructions on the development machine and start both application skeletons and the local database without relying on undocumented steps.

### WP-02 — Backend application foundation

**Tasks**
- 02.1 Create the FastAPI application package and configuration structure.
- 02.2 Establish modular boundaries and shared application conventions.
- 02.3 Add request validation, standard response/error handling and API version prefix.
- 02.4 Add health and readiness endpoints without exposing sensitive configuration.
- 02.5 Configure structured logging with sensitive-data redaction.
- 02.6 Add initial unit and API test structure.
- 02.7 Generate and inspect the development OpenAPI document.

**Deliverables:** Running FastAPI service, API conventions and initial automated tests.

**Dependencies:** WP-01.

**Acceptance criteria:** The service starts locally; health endpoints behave correctly; invalid requests return the documented error format; tests run from a documented command; development API documentation is available.

### WP-03 — Database foundation and migrations

**Tasks**
- 03.1 Configure SQLAlchemy database connectivity and session lifecycle.
- 03.2 Configure Alembic and establish migration conventions.
- 03.3 Create the initial logical schema and module ownership structure.
- 03.4 Implement common identifiers, timestamps and agreed shared conventions.
- 03.5 Establish transaction boundaries and test rollback behaviour.
- 03.6 Validate the proposed database-role strategy against cross-module transactions before applying it.
- 03.7 Add database integrity and migration tests.

**Deliverables:** Versioned database migrations, SQLAlchemy foundation and verified transaction patterns.

**Dependencies:** WP-01, WP-02.

**Acceptance criteria:** A clean database can be created from migrations; migrations can be applied in order; rollback and constraint behaviour are tested; the selected connection and role strategy does not accidentally break required atomic operations.

### WP-04 — Frontend application foundation

**Tasks**
- 04.1 Create the Astro application with React and TypeScript integration.
- 04.2 Configure Tailwind CSS and CSS Modules.
- 04.3 Establish shared layouts, navigation, typography and design tokens from the UI/UX baseline.
- 04.4 Establish feature-based component and page organisation.
- 04.5 Configure TanStack Query, React Hook Form and Zod where appropriate.
- 04.6 Establish frontend error, loading, empty and access-denied states.
- 04.7 Configure Vitest and React Testing Library.
- 04.8 Add responsive and accessibility checks to the development workflow.

**Deliverables:** Running frontend skeleton, reusable design foundation and frontend test setup.

**Dependencies:** WP-01.

**Acceptance criteria:** Astro pages render; a React interactive component works; TypeScript and frontend tests pass; layouts are responsive; authenticated/private routes are not statically generated or publicly cached.

### WP-05 — CI and quality automation

**Tasks**
- 05.1 Add GitHub Actions workflows for backend checks.
- 05.2 Add frontend build, type-check and test workflows.
- 05.3 Add formatting and lint checks.
- 05.4 Add migration validation against a disposable test database where feasible.
- 05.5 Require successful checks before merging implementation pull requests.
- 05.6 Document CI limitations, especially free-tier usage constraints.

**Deliverables:** Automated pull-request quality checks.

**Dependencies:** WP-02, WP-03, WP-04.

**Acceptance criteria:** A deliberately failing check blocks a successful CI result; a clean change passes; workflow logs do not expose secrets.

### WP-06 — Identity, authentication and session management

**Tasks**
- 06.1 Implement user identity and account status models.
- 06.2 Implement secure password hashing using the approved Argon2id direction.
- 06.3 Implement login, logout and server-managed session lifecycle.
- 06.4 Implement verified-email and account activation flows.
- 06.5 Implement password reset with session revocation.
- 06.6 Implement invitation acceptance and expiry/revocation behaviour.
- 06.7 Implement TOTP MFA for administrators and the approved teacher option.
- 06.8 Implement recovery codes and controlled administrator-assisted recovery.
- 06.9 Validate secure cookie, HTTPS, SameSite, CSRF and cross-subdomain behaviour in the intended deployment topology.
- 06.10 Add rate limiting, progressive lockout and suspicious-activity audit events.

**Deliverables:** Secure account and session workflows.

**Dependencies:** WP-02, WP-03, WP-05.

**Acceptance criteria:** Authentication and recovery tests pass; sessions can be revoked; expired or revoked invitations cannot be used; privileged MFA requirements are enforced; sensitive authentication data is not logged; browser security behaviour is tested in a realistic environment.

### WP-07 — Authorization and role administration

**Tasks**
- 07.1 Implement role templates and permission definitions.
- 07.2 Implement the centralized in-process authorization interface.
- 07.3 Implement contextual authorization checks for resource ownership and relationships.
- 07.4 Implement multiple roles and explicit role switching.
- 07.5 Implement temporary and permanent permission grants.
- 07.6 Implement immediate permission and role revocation.
- 07.7 Protect the last active Academy Admin account.
- 07.8 Add authorization-denial and privileged-action audit events.

**Deliverables:** Central authorization service and role/permission workflows.

**Dependencies:** WP-06.

**Acceptance criteria:** Tests cover allowed and denied access for each role and important context; missing authorization information fails closed; changing or revoking a grant takes effect immediately.

### WP-08 — Student and teacher management

**Tasks**
- 08.1 Implement student and teacher profiles using data-minimisation principles.
- 08.2 Implement controlled student and teacher invitations.
- 08.3 Implement student-number uniqueness and duplicate-account investigation workflow.
- 08.4 Implement profile self-service for permitted fields.
- 08.5 Implement controlled email-change and sensitive-profile-change workflows.
- 08.6 Implement activation, deactivation and reactivation with reason and audit.
- 08.7 Implement search, filtering and pagination with permission checks.

**Deliverables:** Student and teacher administration workflows.

**Dependencies:** WP-07.

**Acceptance criteria:** Authorized staff can manage accounts; users can update only permitted fields; deactivation revokes sessions without erasing academic history; duplicate accounts are not automatically merged.

### WP-09 — Course and group management

**Tasks**
- 09.1 Implement course and course-version foundations.
- 09.2 Implement course creation, editing, publishing and archival rules.
- 09.3 Implement teacher-course assignments.
- 09.4 Implement learning groups and membership.
- 09.5 Implement enrolment creation and status transitions.
- 09.6 Implement transfer between groups with transactional consistency and appropriate locking.
- 09.7 Implement removal semantics that revoke the course association/access without deleting the student's account or unrelated academic records.
- 09.8 Add audit and notification events for relevant changes.

**Deliverables:** Course, group and enrolment workflows.

**Dependencies:** WP-08.

**Acceptance criteria:** Enrolment and transfer rules match the SRS; unauthorized users cannot alter membership; concurrent changes do not create inconsistent membership; removal revokes the relevant access.

### WP-10 — Learning content and file handling

**Tasks**
- 10.1 Implement course content structure and ordering.
- 10.2 Implement content creation, editing, publication and version handling.
- 10.3 Implement file metadata and ownership relationships.
- 10.4 Validate the S3-compatible storage provider and free-tier suitability.
- 10.5 Implement authorized upload and download flows.
- 10.6 Implement file type, size, ownership and integrity validation.
- 10.7 Implement quarantine and malware-scan workflow; deny access until scanning succeeds.
- 10.8 Implement category-based retention and legal-hold protections.
- 10.9 Test inherited resource permissions and revocation behaviour.

**Deliverables:** Published learning content and controlled file workflows.

**Dependencies:** WP-09; storage and scanning provider decisions must be validated before production use.

**Acceptance criteria:** Students can access only content available to their active enrolments; unauthorized file access is denied; quarantined or unscanned files are unavailable; deletion and retention follow approved category rules.

### WP-11 — Assessment and submission workflows

**Tasks**
- 11.1 Implement assessment creation and configuration.
- 11.2 Implement publication, availability windows and access rules.
- 11.3 Implement student submission creation and permitted updates.
- 11.4 Implement submission attachment handling through WP-10.
- 11.5 Implement submission status and deadline handling.
- 11.6 Implement grading, feedback and controlled grade changes.
- 11.7 Implement relevant audit and notification events.
- 11.8 Test assessment access and submission integrity.

**Deliverables:** Assessment, submission and grading workflows.

**Dependencies:** WP-09, WP-10.

**Acceptance criteria:** Students can submit only eligible assessments; teachers can grade only authorized submissions; grade changes are traceable; tests cover deadline and access boundaries.

### WP-12 — Learning progress and attendance

**Tasks**
- 12.1 Implement progress records and approved progress calculations.
- 12.2 Implement student-facing progress views.
- 12.3 Implement attendance sessions and attendance records.
- 12.4 Implement authorized attendance capture and correction.
- 12.5 Implement history and audit for material changes.
- 12.6 Validate consistency between course, enrolment and progress records.

**Deliverables:** Progress and attendance capabilities.

**Dependencies:** WP-09, WP-11 where assessment data is used.

**Acceptance criteria:** Progress and attendance are derived from valid records; access is restricted to authorized users; corrections are auditable; no unsupported academic progression decision is made by the LMS.

### WP-13 — Announcements and notifications

**Tasks**
- 13.1 Implement announcement creation, targeting and publication.
- 13.2 Implement in-app notification records and read status.
- 13.3 Validate the email delivery provider and free-tier limits before integration.
- 13.4 Implement notification preferences and delivery outcomes where required.
- 13.5 Implement durable background jobs and the transactional outbox processing loop.
- 13.6 Select and validate the Python job library and worker deployment approach.
- 13.7 Implement retries, idempotent handlers, failure escalation and authorized recovery.
- 13.8 Ensure a secondary notification failure does not undo a successful primary business operation.

**Deliverables:** Announcements, in-app notifications and durable asynchronous processing.

**Dependencies:** WP-02, WP-03, WP-07; feature-specific events depend on their owning modules.

**Acceptance criteria:** Outbox records are committed with their primary transaction; repeated event delivery does not duplicate effects; failures are observable and recoverable; notification failures do not reverse completed enrolments or other primary actions.

### WP-14 — Reporting, administration and audit

**Tasks**
- 14.1 Implement the approved operational and academic reports.
- 14.2 Enforce report-level and row-level access restrictions.
- 14.3 Implement administration settings and controlled configuration changes.
- 14.4 Implement audit event creation and protected audit viewing.
- 14.5 Ensure audit access is itself logged.
- 14.6 Implement incident and suspicious-activity management workflows.
- 14.7 Evaluate tamper-evident or separately protected audit storage.
- 14.8 Add export controls and privacy safeguards where exports are approved.

**Deliverables:** Reporting, administration and audit capabilities.

**Dependencies:** WP-07 and the relevant completed feature modules.

**Acceptance criteria:** Reports show only data the requesting user is permitted to see; privileged changes and audit access are recorded; ordinary application workflows cannot alter prior audit entries.

### WP-15 — Frontend feature integration

**Tasks**
- 15.1 Implement authentication and account screens.
- 15.2 Implement role-appropriate dashboards and navigation.
- 15.3 Implement student and teacher management screens.
- 15.4 Implement courses, groups and enrolment screens.
- 15.5 Implement learning content and assessment screens.
- 15.6 Implement submission, grading, progress and attendance screens.
- 15.7 Implement announcements, notifications, reports and administration screens.
- 15.8 Implement consistent loading, empty, validation, error and permission-denied states.
- 15.9 Verify responsive layouts and WCAG 2.2 AA requirements.

**Deliverables:** Integrated user interfaces for approved MVP workflows.

**Dependencies:** WP-04 and the relevant backend work packages. Frontend work may proceed against documented API contracts and synthetic data while endpoints are being built.

**Acceptance criteria:** Each supported workflow is usable on supported screen sizes; forms provide understandable validation; private data is not exposed through static output or public caches; keyboard and accessibility checks pass for the agreed scope.

### WP-16 — Integration and end-to-end verification

**Tasks**
- 16.1 Integrate module interfaces and verify transaction boundaries.
- 16.2 Verify outbox, worker and failure-recovery behaviour.
- 16.3 Execute critical end-to-end scenarios from the test plan.
- 16.4 Test role and contextual access across module boundaries.
- 16.5 Test concurrency-sensitive enrolment and grading operations.
- 16.6 Test file access, quarantine and retention behaviour.
- 16.7 Test account deactivation, enrolment removal and session revocation.
- 16.8 Resolve defects and maintain requirement-to-test traceability.

**Deliverables:** Integrated MVP candidate and test evidence.

**Dependencies:** Relevant feature work packages WP-06 through WP-15.

**Acceptance criteria:** Critical end-to-end scenarios pass; no unresolved critical or high-severity defects remain without explicit documented risk acceptance; requirement coverage is recorded.

### WP-17 — Security, privacy, accessibility and performance validation

**Tasks**
- 17.1 Review authentication, authorization and session security.
- 17.2 Test common web/API vulnerabilities and input handling.
- 17.3 Review secrets, dependencies and build artefacts.
- 17.4 Verify data minimisation, logging redaction and retention controls.
- 17.5 Conduct accessibility checks against WCAG 2.2 AA.
- 17.6 Run performance tests against the approved targets and document actual results.
- 17.7 Validate backup, restore and recovery procedures.
- 17.8 Complete a privacy/legal review appropriate to the Academy's actual operations; do not claim POPIA compliance without adequate assessment.
- 17.9 Review provider terms, data location, subprocessors, security controls and free-tier limitations.

**Deliverables:** Security/privacy review record, accessibility results, performance evidence and recovery test record.

**Dependencies:** Integrated MVP candidate; WP-16.

**Acceptance criteria:** Required release checks pass or have documented, authorized risk acceptance; performance targets are measured rather than assumed; backup restoration is demonstrated; unresolved legal or provider risks are explicitly escalated.

### WP-18 — Staging, production readiness and launch

**Tasks**
- 18.1 Select and validate hosting, database, email, storage, scanning and monitoring providers.
- 18.2 Configure separate staging and production environments.
- 18.3 Configure domains, HTTPS, CORS, cookies and CSRF protections.
- 18.4 Configure production secrets outside source control.
- 18.5 Establish migration, backup, restore and rollback procedures.
- 18.6 Configure monitoring, alerting, health checks and operational runbooks.
- 18.7 Deploy to staging and complete release verification.
- 18.8 Obtain Project Owner approval for production release.
- 18.9 Deploy the approved release and run production smoke tests.
- 18.10 Monitor the initial release and record issues and lessons learned.

**Deliverables:** Staging environment, production deployment, release record and operational runbooks.

**Dependencies:** WP-05, WP-16, WP-17; provider validation must be complete.

**Acceptance criteria:** Release checklist is signed off; production smoke tests pass; backups and recovery procedures are usable; monitoring and incident ownership are clear; rollback is available; Project Owner explicitly authorizes launch.

## 6. Recommended implementation sequence

The work packages above are grouped by responsibility. The practical build order should use vertical slices:

1. Complete WP-00 and WP-01: repository and local setup.
2. Build WP-02, WP-03 and WP-04 foundations in parallel where practical.
3. Add WP-05 CI as soon as the backend and frontend skeletons exist.
4. Complete the first secure vertical slice: WP-06 authentication, WP-07 authorization and a minimal authenticated frontend flow.
5. Deliver one small end-to-end academic workflow using WP-08 and WP-09: create/manage a student, create a course/group and enrol the student.
6. Add WP-10 learning content, then WP-11 assessment and submission.
7. Add WP-12 progress and attendance.
8. Add WP-13 durable notifications and background processing, then WP-14 reporting, administration and audit.
9. Complete remaining WP-15 screens alongside the corresponding backend slices rather than postponing all frontend integration.
10. Execute WP-16 and WP-17 continuously, with a final release pass.
11. Complete WP-18 only after provider, security, recovery and operational gates have been satisfied.

A thin, working slice should be demonstrated before expanding each module. Do not build all database tables, all API endpoints or all screens in isolation and leave integration until the end.

## 7. Definition of done

A work item is complete only when all applicable conditions are met:

- The implementation matches an approved requirement and design decision.
- Authorization and contextual access rules are enforced on the backend.
- Input validation and safe error handling are present.
- Relevant unit, integration or UI tests are added and pass.
- Database changes are represented by reviewed Alembic migrations.
- Logs and audit events are appropriate and do not expose sensitive data.
- Loading, empty, error and permission-denied user states are handled where applicable.
- Accessibility and responsive behaviour are considered for user-facing changes.
- Documentation and traceability references are updated.
- CI checks pass and the change has been reviewed before merging.
- No secret, real student record or private operational value is committed.

Not every task needs every test type; the test plan determines the appropriate evidence.

## 8. Release gates

A production release must not proceed solely because the application builds.

| Gate | Required evidence |
|---|---|
| Requirements | MVP scope and acceptance criteria are traceable |
| Functionality | Critical workflows pass end-to-end tests |
| Authorization | Role and contextual access tests pass |
| Data integrity | Migrations, constraints and critical transactions are verified |
| Security and privacy | Security review, data handling and provider risks are reviewed |
| Files | Upload, download, quarantine and access revocation are verified |
| Operations | Monitoring, incident runbooks and support ownership are ready |
| Recovery | Backup restoration and rollback procedures are tested |
| Performance | Actual measurements are compared with approved targets |
| Accessibility | Agreed WCAG 2.2 AA checks are completed |
| Approval | Project Owner authorizes the specific release |

Any failed gate must be fixed or handled through an explicit, documented risk-acceptance decision by the appropriate project authority. Legal, privacy or security obligations must not be waived merely to meet a target date.

## 9. Technical validation register

The following items remain open until evidence is recorded:

| ID | Validation item | Required evidence / decision |
|---|---|---|
| V-01 | PostgreSQL provider and free-tier suitability | Limits, backups, data location, connection limits and terms reviewed |
| V-02 | Database roles and module transactions | Tested strategy that preserves required atomic operations |
| V-03 | Secure sessions across frontend/API subdomains | Browser-level cookie, CSRF, CORS and revocation tests |
| V-04 | Durable Python job library | Maintained library, retry/locking semantics and compatibility verified |
| V-05 | Worker hosting | Reliable execution and restart behaviour within provider limits |
| V-06 | Object storage | S3 compatibility, access controls, egress and cost limits checked |
| V-07 | Malware scanning | Scanner availability, quarantine and fail-closed behaviour tested |
| V-08 | Email delivery | Sender verification, deliverability, privacy and free-tier limits checked |
| V-09 | Backups and recovery | Actual restore test and measured recovery objectives recorded |
| V-10 | Audit protection | Threat model and tamper-evidence/separation approach documented |
| V-11 | Observability | Useful logs, metrics, traces and alerts available without sensitive data |
| V-12 | Performance | Load-test evidence against SRS targets |
| V-13 | Privacy/legal review | Applicable obligations, notices, retention and provider processing reviewed |
| V-14 | Dependency and supply-chain controls | Automated and manual review process established |

A validation item is not closed by selecting a product name alone. Record the test, evidence, decision, date and any remaining limitation.

## 10. Risk management

| Risk | Potential effect | Treatment |
|---|---|---|
| Free-tier limits change or are insufficient | Service interruption or unexpected cost | Validate limits early; retain provider portability; require approval for paid changes |
| Cross-subdomain session complexity | Authentication or security defects | Prototype and test browser behaviour before relying on the topology |
| Database role design conflicts with atomic workflows | Broken transactions or excessive privileges | Test transaction and privilege model before enforcing separate roles |
| Worker or scheduler sleeps/stops on free hosting | Delayed or lost background work | Persist jobs in PostgreSQL; monitor worker health; test restart and recovery |
| File scanning/storage provider unavailable | Unsafe or inaccessible files | Quarantine, fail closed and validate provider availability |
| Scope grows beyond MVP | Delayed delivery and unfinished core workflows | Use SRS scope and formal change control |
| Building modules in isolation | Late integration failures | Deliver vertical slices and integrate continuously |
| Student data exposed in logs or public assets | Privacy and trust impact | Synthetic data, redaction, access tests and release review |
| One-person development capacity is limited | Unrealistic schedule and burnout | Prioritise the next small deliverable; estimate only after hands-on experience |

## 11. Change control and traceability

- The SRS remains the functional scope baseline.
- The system-design documents remain the technical direction baseline.
- A change that affects scope, security, privacy, data model, architecture or cost must be documented before implementation.
- Record the affected requirement IDs, design sections, work-package IDs and tests.
- Update the relevant source document and this roadmap when an approved change affects delivery order or acceptance criteria.
- Do not silently reinterpret an approved exclusion as an MVP feature.

## 12. Immediate next development activity

The first implementation activity is **WP-00: Project and repository readiness**, followed by **WP-01: Local development environment**.

Start with a small, verifiable task: inspect the repository structure and confirm that the project README explains the current setup and document locations. Then create or update the task board to track WP-00 and WP-01. Do not begin implementing business features before the local development workflow and foundational application structure are understood.

The Project Owner should complete each task and report the result or any error. Guidance should then address the next concrete step, with verification before moving forward.

---

## 13. Approval and status

This roadmap records the approved implementation direction and sequence. It does not certify that the software has been built, that provider choices have been validated, or that production readiness has been achieved.

**Status:** Approved planning baseline  
**Implementation status:** Not started  
**Next work package:** WP-00 — Project and repository readiness  
**Next milestone:** M0 — Readiness
