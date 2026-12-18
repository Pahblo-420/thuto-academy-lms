# Testing Strategy and Test Plan

**Project:** Thuto Academy of Excellence Learning Management System (LMS)  
**Document ID:** QA-001  
**Version:** 0.1  
**Status:** Initial testing baseline — test cases, automation and execution evidence outstanding  
**Owner:** Project Owner, Thuto Academy of Excellence  
**Last updated:** 18 December 2026  
**Related documents:** [Software Requirements Specification](../02-requirements/software-requirements-specification.md) · [System Architecture](../03-system-design/system-architecture.md) · [Database Design](../03-system-design/database-design.md) · [API Design](../03-system-design/api-design.md) · [UI/UX Design](../03-system-design/ui-ux-design.md)

---

## 1. Purpose

This document defines how the Thuto Academy LMS will be tested throughout development and before release. It establishes testing levels, test types, environments, responsibilities, test data safeguards, defect handling, automation direction, release gates and traceability.

The objective is to detect defects early and provide evidence that the system satisfies its approved requirements, protects learner information, enforces permissions, preserves academic records and behaves reliably.

This is a testing plan, not evidence that tests have already been written, executed or passed. Test cases, automation, test reports and release approvals are future deliverables.

## 2. Scope

Testing covers the approved MVP for Grade 10 and Grade 11 Mathematics and Physical Sciences supplementary learning.

The testing scope includes:
- Identity, authentication, account lifecycle and session security.
- Role-based and contextual authorization.
- Student, teacher, course, group and enrolment management.
- Learning content and file handling.
- Assessments, attempts, submissions, grading and feedback.
- Learning progress and attendance.
- Announcements and notifications.
- Reporting and analytics.
- Administration, incidents and audit.
- API contracts and frontend workflows.
- Database integrity, transactions, migrations and recovery.
- Accessibility, responsive behaviour, performance and operational readiness.

Features explicitly excluded from the MVP remain outside the test scope unless separately approved. These include parent/guardian portals, live lessons, direct messaging, AI tutoring, native mobile applications, complex billing and payment processing, and official school progression decisions.

## 3. Testing objectives

1. Verify that approved functional requirements are implemented correctly.
2. Verify that non-functional requirements have measurable test evidence.
3. Confirm that users can perform permitted tasks and are blocked from prohibited tasks.
4. Confirm that student and academic data are isolated and protected.
5. Confirm that important operations preserve transactional consistency.
6. Verify that asynchronous jobs and notifications do not corrupt primary business operations.
7. Verify that errors, retries and recovery paths behave safely.
8. Verify that the user interface is responsive and accessible.
9. Identify regressions before changes reach production.
10. Provide a documented basis for release decisions.

## 4. Testing principles

- **Risk-based:** prioritise security, privacy, academic records, permissions and critical learning workflows.
- **Shift left:** test requirements, interfaces and module behaviour early rather than waiting for final integration.
- **Automation where repeatable:** automate stable, repeatable checks while retaining manual exploratory and usability testing.
- **Independent verification:** test expected outcomes rather than simply repeating implementation logic.
- **Realistic but synthetic data:** use fabricated learner and staff records in development and testing.
- **Fail safely:** authorization, validation and security checks must not silently fail open.
- **Traceability:** map test cases to requirements, use cases and API operations.
- **Repeatability:** document environment, test data, steps, expected results and observed results.
- **No false confidence:** passing a limited test suite does not prove the system is secure, compliant or defect-free.

## 5. Test levels

### 5.1 Unit testing

Tests small functions, classes and isolated business rules.

Examples:
- Enrolment lifecycle transition rules.
- Permission evaluation helpers.
- Assessment availability calculations.
- Grade and progress calculations.
- Input validation and data transformations.
- Notification formatting and job retry policies.

Backend direction: Pytest.  
Frontend direction: Vitest and React Testing Library.

Unit tests should be fast, deterministic and isolated from external services wherever practical.

### 5.2 Integration testing

Tests interactions between components and infrastructure boundaries.

Examples:
- FastAPI routes with application services and PostgreSQL.
- SQLAlchemy persistence and transaction behaviour.
- Cross-module interfaces.
- Outbox record creation and worker processing.
- File metadata and object-storage integration.
- Authentication/session persistence and revocation.
- Notification provider adapters.
- Database migration compatibility.

Use disposable or isolated test resources. Do not run destructive integration tests against production data.

### 5.3 API testing

Verifies the REST API contract and backend behaviour.

Coverage includes:
- Correct HTTP methods, status codes and response schemas.
- Authentication and authorization.
- Input validation and error responses.
- Pagination, filtering and sorting.
- Idempotency and concurrency controls.
- Rate limiting.
- CORS and CSRF behaviour.
- File upload/download authorization.
- Versioning and OpenAPI consistency.

API tests must verify both allowed and denied access paths.

### 5.4 Frontend component testing

Tests React components and user interactions.

Examples:
- Form validation and error display.
- Role-aware navigation.
- Loading, empty, success and error states.
- Assessment save/submit feedback.
- Permission-aware action presentation.
- Responsive component behaviour where practical.

A hidden or disabled frontend control is not proof that the backend endpoint is protected.

### 5.5 End-to-end testing

Tests complete user journeys through the browser and API.

Priority journeys:
- Student invitation acceptance and account activation.
- Student sign-in and course access.
- Lesson and resource access.
- Assessment attempt and submission.
- Teacher assessment creation and publication.
- Teacher submission review, grading and result release.
- Administrator student invitation and enrolment.
- Group transfer.
- Account deactivation and session revocation.
- Announcement creation and delivery-state handling.
- Audit event creation and authorised review.

Frontend E2E direction: Playwright.

### 5.6 Acceptance testing

Confirms that the system supports the approved business requirements and is suitable for the intended Academy workflows.

The Project Owner reviews demonstrated workflows against the SRS and acceptance criteria. Acceptance does not replace security, accessibility, performance or technical testing.

## 6. Test types and coverage

### 6.1 Functional testing

Verify each approved functional requirement and relevant use case, including:
- Valid, invalid, boundary and incomplete inputs.
- Correct state transitions.
- Correct role and ownership scope.
- Correct success and failure feedback.
- Persistence and retrieval of expected records.

### 6.2 Authorization and security testing

High-priority checks include:
- Unauthenticated requests cannot access protected resources.
- Users cannot access another user's private records without explicit permission.
- Teachers cannot access courses, groups or learners outside their authorized scope.
- Academy and Platform Administrator permissions remain distinct.
- Direct API calls cannot bypass frontend restrictions.
- Role changes and permission revocation take effect as specified.
- Session expiry, logout, password reset and account deactivation revoke access correctly.
- MFA and recovery workflows enforce their configured controls.
- Rate limiting and lockout behaviour resist abuse without creating avoidable denial-of-service conditions.
- Sensitive values are not exposed in logs, URLs, error responses or public pages.
- File access checks apply to both upload and download paths.
- Audit events are produced for required privileged and sensitive operations.

Security testing must be performed only against environments and accounts the project is authorised to test. Any external penetration test requires explicit scope and permission.

### 6.3 Privacy testing

Verify:
- Data minimisation in screens, API responses and exports.
- Role- and context-based access to learner information.
- Safe authentication and recovery messages.
- No real learner information in test fixtures, logs or screenshots.
- Retention, archival and removal behaviours match approved policy.
- Export and report permissions are enforced.
- Shared-device logout and session behaviour are understandable.

This testing does not by itself establish POPIA compliance. Policies and legal obligations require separate qualified review.

### 6.4 Database and data-integrity testing

Verify:
- Constraints, uniqueness and relationships.
- Required fields and valid state transitions.
- Transaction commit and rollback.
- Atomicity of critical multi-step operations.
- Row-level locking or optimistic concurrency where designed.
- Outbox record creation in the same transaction as the originating operation.
- Idempotent processing of duplicate event delivery.
- Migration upgrade and rollback strategy in non-production environments.
- Backup restoration and data consistency.

Special attention is required for enrolment changes, group transfers, assessment submissions, grade release, account deactivation and audit records.

### 6.5 Background-job and resilience testing

Verify:
- Jobs are durably recorded before execution.
- Worker interruption does not silently lose committed work.
- Retry and backoff behaviour is bounded and observable.
- Duplicate delivery does not duplicate business effects.
- Failed jobs are visible and can be safely investigated.
- Recovery and replay require the approved permissions and safeguards.
- Notification or other secondary failures do not undo a successfully committed primary operation.
- Required synchronous validation failures prevent the primary operation.

### 6.6 File and malware-handling testing

Verify:
- File size and type restrictions.
- Ownership and resource authorization.
- Upload integrity and metadata validation.
- Quarantine behaviour for files awaiting scans.
- Files are not downloadable before required security checks succeed.
- Scanner unavailability fails safely.
- Expired or revoked access prevents downloads.
- Presigned URLs, if used, have appropriately limited scope and lifetime.
- Retention and deletion workflows respect legal holds and category rules.

Use harmless test files and approved security test samples only. Never use live malware in ordinary development or testing.

### 6.7 Performance and load testing

The SRS includes provisional targets:
- 50 concurrent users.
- 95% of ordinary requests under 2 seconds.
- 99.5% monthly availability.

Testing should measure:
- Response-time distributions, including p50, p95 and p99.
- Throughput and error rates.
- Database query latency and connection usage.
- Worker queue delay and processing time.
- Resource consumption.
- Behaviour under expected concurrency and controlled overload.

Performance tests must use a production-like non-production environment and synthetic data. Results must record test configuration and limitations. A short load test cannot establish a monthly availability percentage.

### 6.8 Accessibility testing

The design target is WCAG 2.2 Level AA.

Testing includes:
- Automated accessibility checks.
- Keyboard-only navigation.
- Focus visibility and focus order.
- Labels, instructions and error announcements.
- Contrast and text resizing.
- Screen-reader review of critical workflows.
- Accessible authentication and assessment interactions.

Automated checks alone do not prove WCAG conformance.

### 6.9 Responsive and browser testing

Verify core workflows on representative:
- Narrow mobile screens.
- Tablet-sized screens.
- Desktop-sized screens.

Test supported browsers selected for the release. The exact browser/version support matrix must be documented before release. Check layout overflow, navigation, forms, tables, assessment controls and file workflows.

### 6.10 Usability testing

Use task-based testing to determine whether representative users can:
- Find a course and lesson.
- Understand assessment instructions and status.
- Submit work and confirm the result.
- Create and grade an assessment as a teacher.
- Invite and enrol a learner as an administrator.

Use synthetic accounts and data by default. Participation must be voluntary and age-appropriate, with appropriate safeguards for minors.

## 7. Requirements-based test coverage

Every test case should have one or more traceability references.

| Requirement area | Primary test coverage |
|---|---|
| Identity and access | Unit, API, integration, security, E2E |
| Student management | Unit, API, integration, authorization, E2E |
| Courses and content | Unit, API, integration, file security, E2E |
| Enrolment and groups | Unit, integration, concurrency, authorization, E2E |
| Assessments | Unit, API, integration, E2E, usability |
| Submissions and grading | Unit, integration, transaction, authorization, E2E |
| Progress and attendance | Unit, API, data integrity, authorization |
| Announcements and notifications | Integration, worker resilience, E2E |
| Reporting and analytics | API, authorization, data accuracy, performance |
| Administration and audit | Security, authorization, integration, audit verification |
| Non-functional requirements | Performance, accessibility, privacy, resilience, responsive testing |

The detailed test-case catalogue must map individual test cases to the SRS requirement IDs, use-case IDs and relevant API endpoints.

## 8. Test environments

### 8.1 Local development

Purpose:
- Fast developer feedback.
- Unit and selected integration tests.
- Local frontend/backend development.

Characteristics:
- Local PostgreSQL or isolated test database.
- Synthetic fixtures.
- Local object-storage and service substitutes where appropriate.
- No production credentials or real student data.

### 8.2 Continuous integration environment

Purpose:
- Automated checks on commits and pull requests.

Expected checks:
- Formatting and linting.
- Type checking.
- Unit tests.
- Selected integration tests.
- Frontend component tests.
- Build verification.
- Dependency and security checks supported by the selected tooling.

CI must not expose secrets in logs or make production changes as part of ordinary pull-request validation.

### 8.3 Staging/test environment

Purpose:
- Integrated workflow testing.
- Acceptance testing.
- Browser, accessibility and performance checks.
- Release-candidate verification.

Staging should be production-like where feasible but use separate accounts, databases, storage and secrets. Use synthetic data.

### 8.4 Production

Production is not a routine test environment. Only approved smoke checks and monitoring are permitted after release. Do not run destructive, load, fuzzing or penetration tests against production without explicit authorization, a defined plan and safeguards.

## 9. Test data management

- Use synthetic student, teacher, administrator, course and assessment records.
- Do not copy production personal information into development or test environments.
- Keep fixtures reproducible and version-controlled where safe.
- Exclude passwords, tokens, secrets and real personal data from source control.
- Use dedicated test accounts for each role and authorization boundary.
- Include boundary and invalid-state fixtures.
- Reset test data through controlled scripts or isolated databases.
- Ensure test data cleanup does not affect shared or production resources.
- Document any exceptional use of non-synthetic data, including authorization, purpose, access restrictions and disposal.

## 10. Automation strategy and tooling

The approved technology direction suggests the following testing tools:

| Area | Proposed tool | Purpose |
|---|---|---|
| Python backend | Pytest | Unit and integration tests |
| API | Pytest with FastAPI test client / HTTP client | Route and API behaviour |
| Frontend | Vitest | Unit/component test runner |
| React UI | React Testing Library | User-focused component tests |
| Browser workflows | Playwright | End-to-end tests |
| Static checks | Ruff and TypeScript tooling | Linting and type checks |
| CI | GitHub Actions | Automated validation pipeline |
| API exploration | Bruno or Postman | Manual API investigation during development |
| Load testing | Tool to be selected | Controlled performance testing |
| Accessibility | Automated checker plus manual review | Accessibility verification |
| Dependency security | Repository/CI-supported scanners | Dependency and code risk checks |

These are proposed tools aligned with the selected stack, not a claim that they are installed or configured. Prefer free and open-source options where practical. Reassess free-tier limits and tool maintenance before adoption.

### 10.1 Automation priorities

Automate first:
1. Authentication and authorization boundaries.
2. Critical enrolment and group-transfer rules.
3. Assessment submission and grading rules.
4. Database constraints and transaction behaviour.
5. API validation and response contracts.
6. Core student and teacher journeys.
7. Regression tests for fixed defects.

Manual testing remains necessary for exploratory behaviour, usability, visual review, accessibility and selected security assessments.

## 11. CI quality gates

A proposed pull-request pipeline should run:
1. Formatting and lint checks.
2. Backend unit tests.
3. Backend integration tests using isolated dependencies.
4. Frontend type checks and tests.
5. Build checks for frontend and backend packaging.
6. Dependency/security checks available in the chosen setup.
7. Relevant migration validation.

A pull request should not be merged when required checks fail. Any exceptional bypass must be explicitly authorised, justified, recorded and followed by corrective work.

The exact CI workflow and required status checks will be defined during implementation.

## 12. Defect management

### 12.1 Defect severity

| Severity | Meaning | Example |
|---|---|---|
| Critical | Severe security/privacy exposure, widespread outage, or irreversible corruption of important academic records | Cross-student data exposure; corrupted grading records |
| High | Major core workflow unavailable or materially incorrect with no acceptable workaround | Learners cannot submit assessments |
| Medium | Limited functionality is incorrect or impaired, with a reasonable workaround | A report filter fails |
| Low | Minor visual, wording or low-impact usability issue | Small alignment inconsistency |

Severity describes impact, not the order in which a defect happened to be reported.

### 12.2 Defect lifecycle

1. New — issue reported.
2. Triaged — impact, severity and reproducibility assessed.
3. Assigned — owner identified.
4. In progress — investigation/fix underway.
5. Ready for retest — fix available in a test environment.
6. Verified — expected behaviour confirmed.
7. Closed — evidence and resolution recorded.
8. Reopened — issue persists or recurs.

### 12.3 Defect report contents

Each defect should record:
- Unique identifier.
- Summary and affected module.
- Environment/build/version.
- Preconditions and synthetic test account/role.
- Reproduction steps.
- Expected result.
- Actual result.
- Severity and priority.
- Evidence with sensitive information removed.
- Related requirement and test-case IDs.
- Assigned owner and status.
- Fix version and retest result.

Do not include passwords, session tokens, secrets or unnecessary personal information in defect reports.

## 13. Test execution and evidence

For each test execution, record:
- Test case ID and version.
- Requirement/use-case references.
- Build or commit tested.
- Environment and configuration.
- Test data/role used.
- Execution date.
- Expected and actual result.
- Pass, fail, blocked or not run status.
- Evidence location.
- Defect references where applicable.
- Tester/reviewer.

A test marked blocked or not run must not be reported as passed.

## 14. Release testing and exit criteria

A release candidate should not be approved until the following are addressed:

### 14.1 Functional and regression
- All release-critical requirements have mapped test cases.
- Critical user journeys pass.
- Regression tests for previously fixed high-impact defects pass.
- No unresolved Critical or High severity defects remain unless an explicitly documented risk decision is made by the authorised Project Owner.

### 14.2 Security and privacy
- Authentication and authorization tests pass.
- Cross-user and cross-role access checks pass.
- Sensitive file access checks pass.
- Required audit events are verified.
- No known unresolved critical security/privacy issue remains.
- Security and privacy limitations are documented.

### 14.3 Data integrity and resilience
- Critical transaction and rollback tests pass.
- Migration checks pass.
- Outbox and worker retry/idempotency tests pass.
- Backup restoration has been demonstrated in a non-production environment.
- Recovery procedures and measured results are documented.

### 14.4 Non-functional
- Performance results are recorded against the approved targets.
- Accessibility and responsive checks are completed for core workflows.
- Operational health checks and alerting are verified.
- Any unmet target is explicitly documented with a mitigation and decision.

### 14.5 Approval
- Test summary and known-defect list are available.
- Release notes and rollback plan are prepared.
- Staging smoke checks pass.
- Project Owner gives explicit production release approval.

A release must not be described as fully tested or compliant when relevant testing has not been completed.

## 15. Roles and responsibilities

| Role | Testing responsibility |
|---|---|
| Project Owner | Approves acceptance criteria, reviews results and authorises release |
| Developer | Writes and runs unit, integration and component tests; fixes defects |
| Reviewer | Reviews test quality, changes and evidence |
| Tester/QA role | Plans and executes independent functional, exploratory and regression tests where available |
| Security reviewer | Reviews security risks and performs or coordinates authorised security testing |
| Academy representative | Validates real-world workflows and usability where appropriate |

In a small project, one person may perform more than one role. Important release decisions should still be based on recorded evidence and explicit approval.

## 16. Risks and limitations

| Risk | Potential impact | Planned response |
|---|---|---|
| Limited time and personnel | Incomplete coverage | Prioritise high-risk requirements and critical journeys |
| Free-tier infrastructure limits | Inconsistent or constrained test environments | Validate quotas early and document limitations |
| Environment differs from production | Defects escape staging | Keep configuration representative and document differences |
| Inadequate synthetic data | Edge cases missed | Maintain realistic, varied fixtures |
| Over-reliance on automation | Usability/accessibility issues missed | Include manual exploratory and accessibility review |
| Third-party service instability | Flaky tests | Use controlled substitutes for most tests; verify real integrations separately |
| Insufficient security expertise | Vulnerabilities missed | Obtain qualified review for high-risk areas before launch |
| Unverified backup process | Recovery failure | Perform and record restoration exercises |
| Unmeasured performance targets | Unproven capacity | Conduct controlled load tests and record results |

## 17. Open testing decisions and validation register

| ID | Item | Required next step |
|---|---|---|
| QA-01 | Detailed test-case catalogue | Create test cases linked to SRS FR/NFR and use-case IDs |
| QA-02 | Browser support matrix | Select browsers and versions for release |
| QA-03 | Load-testing tool | Evaluate a maintained free/open-source option |
| QA-04 | Security review scope | Define authorised security testing and reviewer |
| QA-05 | Accessibility tooling | Select automated checks and manual review approach |
| QA-06 | Test environment | Confirm free-tier feasibility and isolation |
| QA-07 | CI pipeline | Define GitHub Actions jobs and required checks |
| QA-08 | Test coverage policy | Set sensible coverage expectations without treating a percentage as proof of quality |
| QA-09 | Backup restoration | Define and execute a repeatable restore test |
| QA-10 | Release evidence | Define test report format and evidence storage |
| QA-11 | Performance profile | Define representative user actions and workload mix |
| QA-12 | Test ownership | Confirm who performs development, QA and security reviews |

## 18. Approval and change control

This document establishes the initial testing approach for the approved MVP. It is not evidence that test cases, tools, environments or release gates have been implemented.

Changes to testing scope must remain aligned with the approved SRS and system design. New features require approved requirements and corresponding test coverage.

The Project Owner retains final authority for acceptance and production release. Technical, security, privacy and performance claims must be supported by appropriate evidence.

---

## Appendix A — Initial critical end-to-end scenarios

The following scenarios should become the first end-to-end test cases:

1. An invited student activates an account and signs in.
2. A student can access an enrolled course but cannot access an unrelated learner's private data.
3. A student opens an available lesson and authorised resource.
4. A student completes and submits an assessment and receives a confirmed submission status.
5. A teacher creates and publishes an assessment within an assigned course.
6. A teacher grades a submission and releases feedback to the correct learner.
7. An administrator invites a student and enrols that student in a course.
8. An authorised user transfers a learner between groups without creating inconsistent membership.
9. An administrator deactivates an account; sessions are revoked and academic records remain preserved.
10. A notification failure does not undo a successfully committed primary operation.
11. Duplicate asynchronous event delivery does not duplicate the business effect.
12. An unauthorised user cannot access restricted reports, audit records or files by directly calling the API.

## Appendix B — Suggested test-case template

| Field | Description |
|---|---|
| Test case ID | Unique identifier, e.g. TC-AUTH-001 |
| Title | Short description |
| Requirement references | SRS FR/NFR IDs and use-case IDs |
| Preconditions | Required account, role, records and state |
| Test data | Synthetic data required |
| Steps | Ordered actions |
| Expected result | Observable expected behaviour |
| Actual result | Recorded during execution |
| Status | Pass / Fail / Blocked / Not run |
| Environment/build | Exact version and environment |
| Evidence | Safe screenshot, log reference or report |
| Defect reference | Linked defect if failed |

## Appendix C — Related project documents

- [Software Requirements Specification](../02-requirements/software-requirements-specification.md)
- [System Architecture](../03-system-design/system-architecture.md)
- [Database Design](../03-system-design/database-design.md)
- [API Design](../03-system-design/api-design.md)
- [UI/UX Design](../03-system-design/ui-ux-design.md)
