# Non-Functional Requirements

**Project:** Thuto Academy of Excellence Learning Management System (LMS)  
**Document:** Non-Functional Requirements (NFR)  
**Version:** 0.2  
**Status:** Requirements-owner approved working baseline; technical validation and formal SRS consolidation pending  
**Last updated:** 15 December 2026  
**Repository:** `Pahblo-420/thuto-academy-lms`

> This document defines measurable quality attributes and operational constraints for the LMS. It complements, and does not replace, the functional requirements in `functional-requirements.md` and the decisions in `requirements-discovery.md`. Targets that depend on hosting, architecture, budget, legal interpretation or operational capacity remain subject to verification before production commitments.

## 1. Purpose

The purpose of this document is to specify how well the LMS must operate, including its security, privacy, performance, availability, resilience, accessibility, compatibility, maintainability and scalability.

Functional requirements define the services and behaviours the LMS provides. These non-functional requirements define the quality conditions and constraints under which those services must operate.

## 2. Scope and context

The initial release is a responsive web-based LMS for Thuto Academy of Excellence, supporting supplementary teaching for Grades 10 and 11 Mathematics and Physical Sciences.

The MVP is primarily asynchronous and supports students, teachers, Academy Administrators and Platform Administrators. The system initially serves one institution, while preserving a reasonable architectural path to future institutional expansion.

The system handles personal information and student academic records, including information relating to learners who may be minors. Privacy, access control and secure handling are therefore foundational requirements, not optional enhancements.

## 3. Requirement conventions

Each requirement has:
- A stable identifier.
- A normative requirement statement using **shall**.
- A priority.
- Acceptance criteria that can be verified.
- A verification method.

### 3.1 Priority definitions

| Priority | Meaning |
|---|---|
| Must Have | Required for the MVP or necessary for safe and reliable operation. |
| Should Have | Important quality expectation; may be staged if a documented constraint requires it. |
| Could Have | Desirable improvement that is not essential to the initial release. |

### 3.2 Status definitions

- **Approved:** The Project Owner has approved the requirement or target.
- **Approved — validate:** The requirement is approved, but feasibility or the exact implementation must be verified through design and testing.
- **Policy dependent:** The requirement is accepted in principle, but a policy, legal or operational value remains to be decided.
- **Proposed:** A candidate requirement not yet approved.

Approval does not mean that a target has already been achieved. Verification evidence is required before release.

## 4. Performance and capacity

### NFR-PER-001 — Concurrent user capacity

- **Requirement:** The LMS shall support at least 50 concurrent active users under the defined normal operating conditions.
- **Priority:** Must Have
- **Status:** Approved — validate
- **Acceptance criteria:**
  - A representative load test simulates at least 50 concurrent authenticated users.
  - Simulated users can perform representative core activities, including signing in, opening dashboards, viewing courses and lessons, accessing assessments, and submitting ordinary requests.
  - No critical data-integrity or access-control failures occur.
  - Error rates and response times remain within the relevant requirements in this document.
  - The test records environment, dataset, workload profile, duration and results.
- **Verification:** Load testing and test-result review.

### NFR-PER-002 — Ordinary request response time

- **Requirement:** Under the defined normal operating load, at least 95% of ordinary LMS requests shall complete within 2 seconds.
- **Priority:** Must Have
- **Status:** Approved — validate
- **Acceptance criteria:**
  - The target is measured at the application boundary using a representative mix of ordinary requests.
  - At least 95% of measured requests complete within 2 seconds during the 50-concurrent-user test.
  - The measurement excludes the time required to transfer unusually large files and delays attributable to external services outside the LMS's control.
  - Excluded operations are identified rather than silently omitted from test reporting.
  - Both percentile response time and error rate are reported.
- **Verification:** Instrumented performance testing and load testing.

### NFR-PER-003 — Performance measurement conditions

- **Requirement:** Performance results shall be measured using documented and repeatable test conditions.
- **Priority:** Must Have
- **Status:** Approved — validate
- **Acceptance criteria:**
  - Test environment and resource configuration are recorded.
  - Test data volume, concurrent-user count, workload mix, test duration and network assumptions are recorded.
  - Results distinguish application processing time from external-service and network delays where practical.
  - Performance regressions are reviewed before release.
- **Verification:** Test-plan and performance-report inspection.

### NFR-PER-004 — Progressive delivery of large resources

- **Requirement:** The LMS shall deliver large learning resources progressively where the file format and delivery technology support it, rather than requiring the entire resource to be transferred before any usable content is presented.
- **Priority:** Should
- **Status:** Approved
- **Acceptance criteria:**
  - Supported large resources provide a loading or progress indication.
  - The interface remains responsive while resources load.
  - Failed or interrupted transfers produce a recoverable error state.
- **Verification:** Browser testing and network-throttling tests.

## 5. Availability and reliability

### NFR-AVL-001 — Monthly service availability

- **Requirement:** The production LMS shall target at least 99.5% availability per calendar month, excluding agreed planned maintenance windows.
- **Priority:** Must Have
- **Status:** Approved — validate
- **Acceptance criteria:**
  - Availability is measured using documented monitoring checks against the production service.
  - Planned maintenance is announced in advance and recorded.
  - Unplanned outages and monitoring gaps are recorded.
  - A monthly availability report is produced.
  - The calculation method and treatment of partial outages are documented before production.
- **Verification:** Uptime monitoring, incident records and monthly availability reports.

### NFR-AVL-002 — Service health monitoring

- **Requirement:** The system shall provide operational monitoring sufficient to detect service unavailability and significant failures.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Monitoring checks the availability of critical application entry points and dependencies where practical.
  - Significant failures generate an operational alert.
  - Monitoring records timestamps and incident duration.
  - Monitoring does not expose student data or secrets in alert messages.
- **Verification:** Monitoring configuration review and controlled alert tests.

### NFR-AVL-003 — Graceful handling of dependency failures

- **Requirement:** Failure of a non-critical external dependency shall not cause unrelated LMS functions to fail unnecessarily.
- **Priority:** Should
- **Status:** Approved
- **Acceptance criteria:**
  - External-service failures are handled with bounded timeouts and useful user-facing messages.
  - The application does not falsely report an operation as successful when the dependency failed.
  - Recoverable operations can be retried safely where appropriate.
  - Core account and academic data remain consistent.
- **Verification:** Integration and failure-injection testing.

## 6. Backup, recovery and disaster resilience

### NFR-REL-001 — Automated daily backups

- **Requirement:** The LMS shall perform automated backups of its persistent data at least once every 24 hours.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Automated backups run on a recurring schedule with no interval greater than 24 hours.
  - Backup completion and failure are logged.
  - Backup failures generate an alert for operational follow-up.
  - Backup coverage includes the database and required application-managed files, learning resources and student attachments.
  - Backups are stored separately from the primary application environment.
- **Verification:** Backup configuration and logs inspection.

### NFR-REL-002 — Backup protection

- **Requirement:** Backups shall be protected against unauthorised access, alteration and loss.
- **Priority:** Must Have
- **Status:** Approved — validate
- **Acceptance criteria:**
  - Backup data is encrypted.
  - Backup access is restricted to authorised operational identities.
  - Backup credentials and encryption keys are not stored with the backup data they protect.
  - Backup storage is logically or physically separated from the primary environment.
  - Backup retention and disposal follow an approved retention policy.
- **Verification:** Configuration review and security testing.

### NFR-REL-003 — Recovery Point Objective

- **Requirement:** The recovery design shall target a Recovery Point Objective (RPO) of no more than 24 hours.
- **Priority:** Must Have
- **Status:** Approved — validate
- **Acceptance criteria:**
  - Recovery procedures identify the latest recoverable backup and its data timestamp.
  - Restoration testing demonstrates a recovery point within the 24-hour target under the tested scenario.
  - Any gap or inability to meet the target is documented and escalated before production approval.
- **Verification:** Disaster-recovery exercises and restoration evidence.

### NFR-REL-004 — Recovery Time Objective

- **Requirement:** The recovery design shall target a Recovery Time Objective (RTO) of no more than 8 hours after a qualifying major service disruption.
- **Priority:** Must Have
- **Status:** Approved — validate
- **Acceptance criteria:**
  - A documented recovery procedure identifies responsibilities, dependencies and recovery steps.
  - A restoration exercise measures elapsed time from the defined incident start to restored service.
  - The test demonstrates restoration within 8 hours or records a remediation plan.
  - Data integrity is checked before restored service is declared operational.
- **Verification:** Timed recovery exercises and post-recovery validation.

### NFR-REL-005 — Restoration testing

- **Requirement:** Backup restoration shall be tested periodically and after material changes to backup or recovery mechanisms.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Restoration tests are recorded with date, scope, result and issues.
  - Tests verify that restored data is readable and internally consistent.
  - Failures result in corrective actions and a retest.
  - Test frequency is defined in the operational plan before production.
- **Verification:** Restoration-test records.

## 7. Security

### NFR-SEC-001 — Server-side authorization

- **Requirement:** The LMS shall enforce authorization on the server for every protected operation and resource.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Access decisions consider the authenticated user, active role, institution, course, group, enrolment state and resource permissions as applicable.
  - The system denies access by default when permission is absent.
  - Hiding a user-interface control is never the sole access-control mechanism.
  - Direct requests and manipulated identifiers cannot bypass authorization.
- **Verification:** Authorization tests, negative tests and security review.

### NFR-SEC-002 — Institutional and academic data isolation

- **Requirement:** The LMS shall prevent users from accessing institutional or academic information outside their authorised scope.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Students can access only their own private academic records and permitted current or historical course content.
  - Teachers can access only groups and records within their current authority unless separately authorised.
  - Academy Administrators are restricted to their institution.
  - Platform Administrator status does not automatically grant unrestricted access to student academic information.
  - Cross-institution and cross-group access attempts are rejected and relevant security events are logged.
- **Verification:** Role, tenant-boundary and object-level authorization testing.

### NFR-SEC-003 — Administrator multi-factor authentication

- **Requirement:** The LMS shall require multi-factor authentication (MFA) for administrator accounts.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Academy Administrator and Platform Administrator accounts cannot complete normal sign-in without satisfying the configured MFA requirement.
  - Recovery and MFA reset processes require controlled identity verification.
  - MFA enrolment, recovery and changes are auditable.
- **Verification:** Authentication tests and configuration review.

### NFR-SEC-004 — Teacher MFA support

- **Requirement:** The LMS shall support optional MFA for teacher accounts in the MVP.
- **Priority:** Should
- **Status:** Approved
- **Acceptance criteria:**
  - Teachers can enrol in and use a supported MFA method.
  - Teachers who have not enrolled can use the approved standard authentication flow.
  - Enrolled teachers must complete MFA during sign-in.
  - Recovery is controlled and auditable.
- **Verification:** Authentication and recovery tests.

### NFR-SEC-005 — Secure password storage

- **Requirement:** The LMS shall store passwords using a modern, purpose-built one-way password-hashing algorithm with an appropriate work factor and unique salt.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Passwords are never stored or logged in plaintext.
  - Passwords are not reversibly encrypted for later retrieval.
  - The selected algorithm and parameters are documented and reviewed against current security guidance.
  - Password verification uses the password-hashing library's supported verification mechanism.
- **Verification:** Code and configuration review; security testing.

### NFR-SEC-006 — Password and recovery controls

- **Requirement:** The LMS shall implement the approved password and account-recovery controls.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Minimum password length is 12 characters.
  - Long passphrases, password managers and password paste are supported.
  - New passwords are checked against commonly compromised passwords using an appropriate mechanism.
  - Password reset uses a time-limited, single-use mechanism sent to a verified address.
  - Authentication responses do not disclose whether an email address is registered.
  - Administrators cannot view or set a user's permanent password.
  - Arbitrary periodic password changes are not required without evidence of compromise.
  - A suspected or confirmed compromised password can be reset through the controlled recovery process.
- **Verification:** Authentication, recovery and security tests.

### NFR-SEC-007 — Authentication abuse resistance

- **Requirement:** The LMS shall limit repeated or automated authentication attempts and apply proportionate protections against credential attacks.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Rate limiting or equivalent controls protect authentication and recovery endpoints.
  - Suspicious repeated failures may trigger progressive delays or temporary restrictions.
  - Accounts are not permanently locked solely because of failed login attempts.
  - Controls avoid unnecessarily disclosing account existence.
  - Relevant security events are logged without recording credentials.
- **Verification:** Security testing and configuration review.

### NFR-SEC-008 — Session security

- **Requirement:** The LMS shall protect authenticated sessions throughout their lifecycle.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Session inactivity expiration is enforced according to a documented security policy.
  - Logout invalidates the relevant session.
  - Account deactivation revokes active sessions.
  - Users can review and terminate their active sessions, including other sessions, subject to the final session design.
  - Authorised administrators can revoke sessions within their authority.
  - Sensitive changes may require fresh authentication.
  - Session identifiers are protected against theft and misuse using appropriate browser and server controls.
- **Verification:** Session-management and security tests.

### NFR-SEC-009 — Secure transport

- **Requirement:** All production authentication and application traffic containing protected information shall be transmitted over HTTPS using TLS 1.2 or higher.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Production routes redirect or otherwise prevent insecure HTTP access to protected application functions.
  - TLS configuration disables obsolete protocol versions and weak configurations.
  - Cookies and session credentials use appropriate secure transport protections.
  - Mixed-content exposure of protected application data is prevented.
- **Verification:** TLS configuration review and transport-security scanning.

### NFR-SEC-010 — Encryption at rest

- **Requirement:** Databases, private file storage and backups containing protected information shall be encrypted at rest.
- **Priority:** Must Have
- **Status:** Approved — validate
- **Acceptance criteria:**
  - Encryption is enabled for each applicable storage service.
  - Backup encryption is independent of the primary storage protection.
  - Encryption keys are access-controlled and stored separately from the data they protect.
  - Key rotation, recovery and access procedures are documented during design.
- **Verification:** Infrastructure configuration review and security testing.

### NFR-SEC-011 — Secrets management

- **Requirement:** Application secrets, API keys, credentials and encryption keys shall be managed outside source code and public documentation.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - No live secrets or credentials are committed to the public repository.
  - Production secrets are provided through an appropriate protected configuration or secret-management mechanism.
  - Access to secrets is restricted and reviewed.
  - Exposed secrets can be rotated or revoked.
  - Example environment files contain placeholders only.
- **Verification:** Repository scanning and deployment-configuration review.

### NFR-SEC-012 — Audit-log protection

- **Requirement:** Audit records shall be protected against unauthorised access, alteration and deletion.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Audit access is restricted to authorised roles.
  - Ordinary users cannot alter or delete audit history.
  - Significant privileged access to audit records is itself traceable where practical.
  - Audit records do not contain passwords, tokens, secrets or unnecessary sensitive content.
  - Retention follows an approved policy.
- **Verification:** Permission tests and audit-storage review.

### NFR-SEC-013 — Secure file handling

- **Requirement:** Uploaded and downloadable files shall be handled using controls appropriate to their risk.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - File type and extension are validated.
  - Configurable file-size and file-count limits are enforced.
  - Prohibited or dangerous file types are rejected.
  - Safe server-generated filenames are used.
  - Malware scanning is used where practical.
  - Files are stored privately and access is checked before download.
  - Time-limited access links are used where appropriate.
  - Upload, replacement and deletion actions are auditable.
- **Verification:** Upload validation, access-control and file-security testing.

### NFR-SEC-014 — Secure development and dependency management

- **Requirement:** The project shall apply secure development practices to application code and third-party dependencies.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Dependencies are reviewed and kept within supported versions.
  - Known high-risk vulnerabilities are assessed and remediated before production.
  - Critical workflows receive automated tests and security-focused review.
  - Production and development configuration are separated.
  - Security-sensitive changes are reviewed before release.
- **Verification:** Dependency scanning, code review and release checklist.

## 8. Privacy and data protection

### NFR-PRI-001 — Data minimisation and purpose limitation

- **Requirement:** The LMS shall collect and process only personal information reasonably necessary for defined Academy educational and administrative purposes.
- **Priority:** Must Have
- **Status:** Approved — policy dependent
- **Acceptance criteria:**
  - Each personal-information field has a documented purpose and authorised user access.
  - Unnecessary fields are not collected by default.
  - Optional sensitive information is not made mandatory without a documented justification.
  - Uses outside the documented purpose require review and authorisation.
- **Verification:** Data inventory and privacy review.

### NFR-PRI-002 — South African privacy-law review

- **Requirement:** The LMS's personal-information processing and operational procedures shall be reviewed against applicable South African privacy and child-data obligations, including POPIA, before production use.
- **Priority:** Must Have
- **Status:** Approved — policy dependent
- **Acceptance criteria:**
  - The Academy's role and responsibilities and those of relevant service providers are documented.
  - Applicable lawful-processing, transparency, security, data-subject request and breach-response obligations are assessed.
  - Requirements relating to learners who are minors, consent and guardian authorisation are reviewed by an appropriately qualified person.
  - Outstanding legal or policy decisions are recorded and resolved before affected processing is enabled.
- **Verification:** Documented privacy/legal review and production-readiness sign-off.

### NFR-PRI-003 — Consent and guardian authorisation records

- **Requirement:** Where consent or guardian authorisation is required, the LMS or its controlled operating process shall retain evidence of the relevant authorisation.
- **Priority:** Must Have
- **Status:** Approved — policy dependent
- **Acceptance criteria:**
  - The required authorisation type and responsible person are defined by approved policy.
  - Evidence records the source, date, status and relevant update or withdrawal where applicable.
  - Access to authorisation records is restricted.
  - No unapproved consent age, workflow or legal assumption is hard-coded.
- **Verification:** Policy review and workflow testing.

### NFR-PRI-004 — Retention and lawful disposal

- **Requirement:** Personal information, academic records, files and audit records shall be retained and disposed of according to an approved retention schedule and applicable legal obligations.
- **Priority:** Must Have
- **Status:** Approved — policy dependent
- **Acceptance criteria:**
  - Retention periods and triggers are defined for relevant data categories before production.
  - The system supports controlled retention, deletion or anonymisation where authorised and lawful.
  - Ordinary account deactivation does not silently erase academic or audit history.
  - Removed enrolments do not preserve student access through an archived entitlement.
  - Disposal actions are controlled and recorded where required.
  - Backup retention and eventual disposal are addressed by the policy.
- **Verification:** Retention-policy review and data-lifecycle tests.

### NFR-PRI-005 — Privacy incident management

- **Requirement:** The Academy shall maintain a documented process for identifying, assessing, escalating and responding to personal-information breaches involving the LMS.
- **Priority:** Must Have
- **Status:** Approved — policy dependent
- **Acceptance criteria:**
  - The process identifies responsible roles and escalation paths.
  - Relevant technical events and investigation evidence can be preserved.
  - Notification and reporting duties are determined through legal and policy review.
  - Incident records avoid unnecessary duplication or exposure of affected personal information.
- **Verification:** Incident-process review and tabletop exercise.

### NFR-PRI-006 — Safe development and demonstration data

- **Requirement:** Development, testing, screenshots, public documentation and portfolio demonstrations shall use synthetic or appropriately anonymised data rather than identifiable real student records.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Public examples contain no real student credentials, contact details, submissions or identifiable academic records.
  - Test datasets are synthetic or demonstrably anonymised.
  - Repository reviews check for accidental disclosure of personal information.
- **Verification:** Repository and demonstration-content review.

## 9. Data integrity and consistency

### NFR-DAT-001 — Academic record integrity

- **Requirement:** The LMS shall preserve the accuracy, consistency and traceability of academic records throughout their lifecycle.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Submissions, attempts, grades, feedback, attendance and enrolment history are associated with the correct users and academic context.
  - Authorised corrections preserve required previous values and identify the actor, timestamp and reason.
  - A failed operation does not leave partially applied academic changes.
  - Referential and business-rule constraints are enforced at the appropriate application and data layers.
- **Verification:** Integration tests, data-integrity tests and audit review.

### NFR-DAT-002 — Reliable submission handling

- **Requirement:** Assignment and quiz submission operations shall avoid duplicate or ambiguous records when requests are retried or connectivity is interrupted.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - The system provides a clear saved, pending or failed state.
  - Retry handling does not create unintended duplicate submissions.
  - A student receives confirmation only after the submission has been accepted and recorded.
  - The latest successfully synchronised answers are preserved.
  - Assessment availability and attempt rules remain enforced during recovery.
- **Verification:** Integration, retry and network-interruption testing.

### NFR-DAT-003 — Version and history preservation

- **Requirement:** Changes to learning content, assessment content, grades and other versioned academic information shall preserve the history needed to interpret prior student activity.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Existing attempts remain associated with the question and assessment versions originally presented.
  - Resource and course version changes do not silently invalidate historical progress.
  - Original and corrected grades remain traceable.
  - Historical records remain subject to access and retention policies.
- **Verification:** Versioning and regression tests.

## 10. Connectivity and synchronisation

### NFR-CON-001 — Connection-state feedback

- **Requirement:** The LMS shall communicate relevant connectivity and synchronisation states to users.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Users can identify when connectivity is lost or restored.
  - Data-saving interfaces distinguish saved, pending and failed states.
  - Error messages explain whether the user should retry or seek support.
- **Verification:** Browser testing under network interruption.

### NFR-CON-002 — Safe retry and synchronisation

- **Requirement:** The LMS shall retry eligible synchronisation operations safely when connectivity returns.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Retry operations do not create duplicate submissions or conflicting academic records.
  - The system identifies data that failed to synchronise.
  - Successfully synchronised data is preserved.
  - Assessment deadlines and attempt limits are not silently extended or bypassed.
- **Verification:** Network interruption and concurrency testing.

### NFR-CON-003 — MVP offline boundary

- **Requirement:** The MVP shall not promise full offline course access or full offline synchronisation.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - The interface does not represent unavailable offline functionality as supported.
  - Any locally retained unsaved work is limited to explicitly designed and tested safe cases.
  - Server-side permissions and assessment availability remain authoritative.
- **Verification:** Functional and usability testing.

## 11. Accessibility and usability

### NFR-ACC-001 — Accessibility conformance target

- **Requirement:** The LMS shall target WCAG 2.2 Level AA for its user interface and core learning workflows.
- **Priority:** Must Have
- **Status:** Approved — validate
- **Acceptance criteria:**
  - Core student, teacher and administrator workflows are assessed against applicable WCAG 2.2 AA criteria.
  - Automated accessibility checks are supplemented by manual evaluation.
  - Known exceptions are documented with impact and remediation plans.
  - Accessibility regressions are considered during release testing.
- **Verification:** Automated accessibility scans, keyboard testing and manual accessibility review.

### NFR-ACC-002 — Keyboard accessibility

- **Requirement:** Core LMS workflows shall be operable using a keyboard without requiring a pointer.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Interactive controls are reachable in a logical order.
  - Focus is visible and not obscured.
  - Dialogs and menus manage focus appropriately.
  - Keyboard users can complete core account, learning and assessment workflows.
- **Verification:** Manual keyboard-only testing.

### NFR-ACC-003 — Accessible forms and feedback

- **Requirement:** Forms and interactive controls shall provide accessible labels, instructions and validation feedback.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Inputs have programmatically associated labels.
  - Required fields and validation errors are clearly identified.
  - Error messages explain how to correct the issue.
  - Status changes are communicated to assistive technologies where appropriate.
- **Verification:** Accessibility inspection and screen-reader testing.

### NFR-ACC-004 — Readability and visual accessibility

- **Requirement:** The LMS shall use readable typography, sufficient contrast and layouts that support users with different access needs.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Text and interface components meet applicable WCAG 2.2 AA contrast requirements.
  - Content can be resized without loss of essential functionality.
  - Colour is not the only means of communicating status or meaning.
  - Informative images have meaningful alternative text.
- **Verification:** Contrast analysis, zoom and responsive testing.

### NFR-ACC-005 — Recorded learning content accessibility

- **Requirement:** The LMS shall support accessible presentation of recorded learning content where captions or transcripts are available.
- **Priority:** Should Have
- **Status:** Approved
- **Acceptance criteria:**
  - Teachers can provide or link captions/transcripts where supported by the source.
  - The interface does not imply that all externally hosted videos automatically have accurate captions.
  - Missing captions or transcripts can be identified as a content-quality issue.
- **Verification:** Content-management and sample lesson review.

### NFR-USE-001 — Learnability and task clarity

- **Requirement:** Common LMS tasks shall use consistent navigation, terminology and feedback so users with varying technical experience can complete them.
- **Priority:** Should Have
- **Status:** Approved
- **Acceptance criteria:**
  - Common student, teacher and administrator tasks are evaluated through representative usability testing.
  - Navigation and action labels are consistent across relevant screens.
  - Destructive or consequential actions clearly communicate their effect and request confirmation where appropriate.
  - Users receive understandable success, warning and error feedback.
- **Verification:** Usability testing and interface review.

## 12. Browser, device and responsive compatibility

### NFR-CMP-001 — Browser support

- **Requirement:** The LMS shall support current mainstream browser versions, targeting the latest two stable major versions where practical.
- **Priority:** Must Have
- **Status:** Approved — validate
- **Acceptance criteria:**
  - Core workflows are tested on current supported versions of Chrome, Edge, Firefox and Safari.
  - Chrome on Android and Safari on iOS are included in mobile-browser testing.
  - Browser-specific failures affecting core workflows are documented and addressed before release.
  - The supported-browser matrix is reviewed before each major release.
- **Verification:** Cross-browser test execution.

### NFR-CMP-002 — Responsive layouts

- **Requirement:** The LMS shall provide usable layouts across mobile phones, tablets and desktop computers.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Core workflows remain usable at common mobile, tablet and desktop viewport sizes.
  - Content does not require horizontal scrolling except where inherently necessary, such as wide data tables.
  - Forms, navigation, dashboards and assessment interfaces adapt to smaller screens.
  - Touch targets and controls remain usable on touch devices.
- **Verification:** Responsive browser and device testing.

## 13. Language and localisation

### NFR-LNG-001 — MVP interface language

- **Requirement:** The MVP user interface shall be provided in English.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - System navigation, controls, validation and system-generated messages are available in English.
  - Learning materials may be authored in other languages.
  - User-generated learning content is not incorrectly restricted to English.
- **Verification:** Interface content review.

### NFR-LNG-002 — Future localisation readiness

- **Requirement:** User-interface text shall be structured so that additional interface languages can be introduced without rewriting core application logic.
- **Priority:** Should Have
- **Status:** Approved
- **Acceptance criteria:**
  - User-facing strings are not unnecessarily embedded throughout business logic.
  - Date, time and number presentation can be localised where appropriate.
  - English remains the only required MVP interface language.
- **Verification:** Code and architecture review.

## 14. Maintainability, testability and delivery quality

### NFR-MNT-001 — Modular architecture

- **Requirement:** The LMS shall use a modular architecture with clearly separated responsibilities.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Major application responsibilities have defined boundaries.
  - Business rules are not unnecessarily duplicated across interface and server layers.
  - Modules expose clear interfaces and minimise unintended coupling.
  - Architectural decisions are recorded where materially significant.
- **Verification:** Architecture and code review.

### NFR-MNT-002 — Automated testing

- **Requirement:** The project shall maintain automated tests appropriate to the risk and behaviour of the LMS.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Unit tests cover important business rules and calculations.
  - Integration tests cover persistence, authorization and critical service interactions.
  - End-to-end tests cover critical user journeys.
  - Regression tests cover corrected defects and consequential workflows.
  - Test data is synthetic or appropriately anonymised.
- **Verification:** Test-suite execution and coverage review.

### NFR-MNT-003 — Code quality and documentation

- **Requirement:** The project shall apply consistent code conventions and maintain documentation needed to understand, test and operate the system.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Naming, formatting and project structure conventions are documented.
  - Significant modules and non-obvious business rules are documented.
  - Setup, testing and deployment instructions are maintained.
  - Technical decisions with lasting architectural impact are recorded as Architecture Decision Records (ADRs).
- **Verification:** Code and documentation review.

### NFR-MNT-004 — Version control and change traceability

- **Requirement:** Application source code and public project documentation shall be maintained in version control with traceable changes.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Changes use meaningful commits.
  - Requirement identifiers remain stable and changes are traceable.
  - Credentials, private student information and security-sensitive operational details are excluded from public documentation.
  - Significant changes are reviewed before integration into the release branch.
- **Verification:** Repository and change-history review.

### NFR-MNT-005 — Environment separation

- **Requirement:** Development, staging and production environments shall be separated sufficiently to prevent unintended cross-environment access or data exposure.
- **Priority:** Must Have
- **Status:** Approved — validate
- **Acceptance criteria:**
  - Environment-specific configuration and credentials are isolated.
  - Production data is not copied into development or test environments without an approved and protected process.
  - Deployment to production is controlled.
  - Environment boundaries are documented.
- **Verification:** Deployment and configuration review.

### NFR-MNT-006 — Database migration and rollback

- **Requirement:** Database schema changes shall use controlled, versioned migrations and have a documented recovery approach.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Migrations are version-controlled and repeatable.
  - Migration execution is tested outside production before release.
  - Backup or rollback procedures are considered for changes that may affect existing data.
  - Failed migrations do not leave the production system in an undocumented state.
- **Verification:** Migration testing and deployment review.

### NFR-MNT-007 — Dependency maintenance

- **Requirement:** The project shall maintain an inventory of application dependencies and review them for support status and known security vulnerabilities.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Direct dependencies are identifiable and version controlled.
  - Unsupported or vulnerable dependencies are assessed.
  - Security updates are prioritised according to risk.
  - Dependency changes are covered by appropriate regression tests.
- **Verification:** Dependency audit and release review.

### NFR-MNT-008 — Deployment and rollback readiness

- **Requirement:** Production releases shall use a documented deployment process with a recovery or rollback approach appropriate to the change.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Deployment steps and required configuration are documented.
  - Critical environment variables and external dependencies are checked before release.
  - A failed release can be rolled back or recovered using a documented procedure.
  - Database changes are considered in the rollback plan.
- **Verification:** Staging deployment and rollback exercise.

## 15. Scalability and future expansion

### NFR-SCL-001 — Growth in Academy usage

- **Requirement:** The system architecture and data-storage approach shall support growth beyond the initial 50-concurrent-user target without requiring a complete redesign.
- **Priority:** Should Have
- **Status:** Approved
- **Acceptance criteria:**
  - Application and storage choices have a documented growth path.
  - Performance bottlenecks can be measured and investigated.
  - Capacity can be increased through configuration or planned architectural changes where feasible.
  - The MVP is not required to implement unneeded large-scale infrastructure in advance.
- **Verification:** Architecture review and capacity-planning assessment.

### NFR-SCL-002 — Future institutional expansion

- **Requirement:** The architecture shall preserve a feasible path to future multi-institution support while keeping the MVP focused on Thuto Academy.
- **Priority:** Should Have
- **Status:** Approved
- **Acceptance criteria:**
  - Institution ownership and data boundaries are represented consistently in the design.
  - Future institution isolation will be enforced at server and data layers.
  - Complex multi-tenant administration and self-service institution onboarding remain outside the MVP.
  - No future expansion assumption weakens current institution-level access controls.
- **Verification:** Architecture and data-model review.

## 16. Data portability and reporting quality

### NFR-PORT-001 — Export permission consistency

- **Requirement:** Exported reports and data shall enforce the same role, institution, group and record-level permissions as the corresponding in-application views.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - A user cannot export records they cannot access in the LMS.
  - Sensitive and bulk administrative exports are audited.
  - Export files contain only fields authorised for the requesting user.
  - Exported files do not unintentionally include unrelated students' information.
- **Verification:** Export authorization and privacy tests.

### NFR-PORT-002 — Import safety

- **Requirement:** Data imports shall validate proposed records and relationships before committing changes.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Import structure, required fields and permitted values are validated.
  - Potential duplicates and invalid relationships are identified.
  - An authorised administrator can preview proposed changes.
  - The system reports accepted, rejected and skipped records.
  - Existing academic records are not silently overwritten.
  - Import actions and outcomes are auditable.
- **Verification:** Import validation and negative testing.

## 17. Operational support and incident handling

### NFR-OPS-001 — Incident traceability

- **Requirement:** Operational incidents affecting the LMS shall be recorded with sufficient information to support investigation and resolution.
- **Priority:** Must Have
- **Status:** Approved
- **Acceptance criteria:**
  - Incidents can be assigned a severity of Critical, High, Medium or Low.
  - Status, timestamps, responsible staff and resolution notes are retained.
  - Significant incident actions are traceable.
  - Incident records do not expose unnecessary student information.
- **Verification:** Incident workflow and audit review.

### NFR-OPS-002 — Incident response targets

- **Requirement:** Incident response and resolution targets shall be defined in an operational policy before production support commitments are made.
- **Priority:** Should Have
- **Status:** Policy dependent
- **Acceptance criteria:**
  - Response and resolution expectations are defined for each severity.
  - The policy identifies responsible persons and escalation routes.
  - Targets are consistent with available operational capacity.
  - The system does not display unapproved service-level promises.
- **Verification:** Operational-policy review.

## 18. Constraints and policy dependencies

The following items remain open and must not be replaced with invented values:

1. Exact retention periods for student profiles, academic records, submissions, audit records, removed enrolments, replaced resources and backups.
2. Consent and guardian-authorisation procedures for learners who are minors.
3. Detailed POPIA assessment, legal responsibilities and relevant service-provider arrangements.
4. Personal-information breach response and notification procedures.
5. Exact session inactivity timeout and session lifetime values.
6. Supported MFA methods and detailed recovery procedures.
7. Maximum upload size, file count and permitted file types.
8. Backup retention period and final operational restoration-test frequency.
9. Incident response and resolution targets by severity.
10. Final hosting, database, file-storage, email and monitoring providers.
11. Budget and operational capacity needed to meet availability, performance and recovery targets.
12. Final performance-test dataset size, workload mix and network assumptions.
13. Exact supported browser/device matrix for release.
14. Accessibility evaluation process and treatment of any justified exceptions.

Where a requirement depends on one of these decisions, implementation must use an approved configurable policy or remain deferred until the dependency is resolved.

## 19. Verification and acceptance strategy

NFR verification will be incorporated into the project test strategy. Evidence should be retained for the following:

| Quality area | Primary verification evidence |
|---|---|
| Performance and capacity | Repeatable load and performance test reports |
| Availability | Monitoring history and monthly availability reports |
| Backups and recovery | Backup logs, integrity checks and timed restoration exercises |
| Security | Authentication, authorization, session, file and vulnerability tests |
| Privacy | Data inventory, privacy review, retention policy and incident procedure |
| Data integrity | Automated tests, migration tests and audit-history inspection |
| Connectivity | Network interruption, retry and synchronisation tests |
| Accessibility | Automated scans, keyboard checks and manual accessibility review |
| Compatibility | Cross-browser and responsive-device test results |
| Maintainability | Code review, automated test results, dependency audits and documentation |
| Scalability | Capacity assessment and architecture review |
| Operations | Incident workflow tests and approved operational policy |

A requirement is not considered verified merely because it is documented or implemented. The relevant test or review must produce evidence, and failures must be recorded and addressed.

## 20. Traceability

NFR identifiers must remain stable. The requirements traceability process will link each NFR to:

- The relevant discovery statement, quality expectation or business risk.
- Related functional requirements where applicable.
- User stories and use cases where they express user-visible quality constraints.
- Architecture decisions and implementation controls.
- Verification procedures and test cases.
- Verification evidence, defects and release status.

A requirement that changes must be updated through the project's change-control process. Retired identifiers must not be silently reused.

## 21. Approval and baseline status

The Project Owner has approved the NFR targets and controls recorded as approved in this working baseline, including the explicit launch targets for concurrent capacity, response time, availability, daily backups, recovery objectives and encryption.

Approval of a requirement does not establish that the target is technically achievable, legally sufficient or already satisfied. Requirements marked **Approved — validate** require technical evidence. Requirements marked **Policy dependent** require the relevant policy or specialist decision before affected production use.

This document forms the non-functional portion of the requirements baseline when consolidated with the approved functional requirements and the remaining requirements artefacts. Formal SRS consolidation and verification planning remain subsequent activities.

## 22. Change history

| Version | Date | Change |
|---|---|---|
| 0.1 | 15 December 2026 | Placeholder file created. |
| 0.2 | 15 December 2026 | Replaced placeholder with a structured NFR catalogue. Consolidated discovery quality expectations and the Project Owner-approved launch targets. Added stable identifiers, priorities, status labels, measurable acceptance criteria, verification methods, policy dependencies, traceability and baseline guidance. |
