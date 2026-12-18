# Project Security and Privacy Plan

**Project:** Thuto Academy of Excellence Learning Management System (LMS)  
**Document ID:** SEC-001  
**Version:** 0.1  
**Status:** Initial security and privacy design baseline — implementation, legal review and operational validation outstanding  
**Owner:** Project Owner, Thuto Academy of Excellence  
**Last updated:** 18 December 2026  
**Related documents:** [Software Requirements Specification](../02-requirements/software-requirements-specification.md) · [System Architecture](../03-system-design/system-architecture.md) · [Database Design](../03-system-design/database-design.md) · [API Design](../03-system-design/api-design.md) · [Testing Strategy and Test Plan](../04-testing/testing-strategy-and-test-plan.md) · [Deployment and DevOps Strategy](../05-deployment-operations/deployment-and-devops-strategy.md)

---

## 1. Purpose

This document establishes the security and privacy direction for the Thuto Academy LMS. It identifies the information that must be protected, the controls expected across the application lifecycle, the responsibilities for handling personal information, and the approach to security incidents.

The LMS will process information relating to learners, educators, administrators and Academy operations. The design must therefore prioritise confidentiality, integrity, availability, accountability and appropriate use of personal information.

This is a design baseline, not evidence that the application is secure, legally compliant or operationally ready. Controls must be implemented, tested and reviewed. Applicable South African legal and policy requirements must be checked with an appropriately qualified adviser before production processing begins.

## 2. Security and privacy objectives

1. Prevent unauthorised access to accounts, learner information, courses, assessments and administrative functions.
2. Ensure users can access only the information and actions permitted by their role and context.
3. Protect personal information throughout collection, use, storage, transmission, sharing, retention and disposal.
4. Preserve the integrity and traceability of academic and administrative records.
5. Protect accounts and sessions against compromise and misuse.
6. Secure uploaded files and prevent unauthorised access or unsafe content from being distributed.
7. Detect, investigate, contain and recover from security and privacy incidents.
8. Minimise the amount of personal information collected and exposed.
9. Provide transparent and understandable privacy information to users.
10. Keep controls proportionate to the Academy's operating capacity and the sensitivity of the information.

## 3. Scope

This plan applies to:
- The Astro and React frontend.
- The Python FastAPI backend.
- PostgreSQL and its logical schemas.
- Background workers, scheduled jobs and transactional outbox processing.
- Object storage and uploaded files.
- Authentication, authorization and session management.
- GitHub source control and CI/CD workflows.
- Hosting, DNS, monitoring, logging, backups and recovery.
- Staff and administrator operational access.
- Third-party providers that process or can access LMS information.

It covers the MVP and establishes principles for future changes. It does not approve excluded product features or authorise collection of additional categories of information.

## 4. Security and privacy principles

### 4.1 Privacy by design and default
- Consider privacy impacts during requirements, design, implementation, testing and release.
- Collect only information needed for a defined educational or operational purpose.
- Keep private information inaccessible by default.
- Do not use real learner records in development, demonstrations or ordinary testing.
- Review privacy implications before introducing a new feature, integration or data field.

### 4.2 Least privilege
- Grant users and services only the permissions needed for their responsibilities.
- Separate ordinary user activity from privileged administration.
- Review and revoke access when roles, responsibilities or account status change.
- Avoid shared staff accounts.

### 4.3 Defence in depth
Use multiple complementary controls, including authentication, contextual authorization, database constraints, encryption, secure deployment, monitoring, backups and tested incident procedures.

### 4.4 Secure failure behaviour
- Deny access when required authentication or authorization checks fail.
- Do not expose private content when a dependency is unavailable.
- Do not treat a failed notification or other secondary task as proof that the primary business transaction failed.
- Record operational failures without disclosing sensitive data.

### 4.5 Accountability
- Record important security-sensitive actions.
- Restrict access to audit records.
- Preserve evidence needed for investigation.
- Ensure that corrections to important audit records are made through traceable follow-up entries rather than ordinary edits.

## 5. Information classification

The following classification is a proposed handling model. The exact data inventory and lawful purposes must be confirmed before production.

| Classification | Examples | Minimum handling expectations |
|---|---|---|
| Public | Published course descriptions, public help pages | Approved for public disclosure; exclude private learner details |
| Internal | Non-public operational procedures, internal configuration descriptions | Staff access where needed; do not publish without approval |
| Confidential | Learner profiles, contact details, enrolments, attendance, marks, submissions, staff account details | Authenticated, authorized access; protected transmission and storage; access logging where appropriate |
| Restricted | Password hashes, session secrets, MFA recovery material, encryption keys, security incident evidence, highly sensitive records if any are approved | Strictly limited access, strong protection, separate secret handling, enhanced audit and incident controls |

Classification applies to exports, reports, backups, logs, support tickets and files as well as database records.

## 6. Personal information inventory and minimisation

Before production, maintain a data inventory for each information category. Record:
- What information is collected.
- The purpose for which it is used.
- Which people it relates to.
- The system or provider that stores or processes it.
- Which roles and services can access it.
- Whether it is shared with another party.
- The applicable retention and disposal rule.
- The security classification.
- The person or role responsible for the data process.

### 6.1 Expected information categories

The current requirements imply the following categories:
- Account identifiers and authentication-related records.
- Learner identity and contact/profile information required for Academy administration.
- Teacher and administrator account/profile information.
- Academy student numbers and enrolment relationships.
- Course, group and learning-content records.
- Assessment definitions, learner submissions, marks and feedback.
- Learning progress and attendance records.
- Announcements and notification delivery metadata.
- Administrative actions, audit records and security events.
- Uploaded educational and administrative files.

This list is a design inventory, not permission to collect every possible field. Exact fields and purposes must follow the approved requirements and be documented before implementation.

### 6.2 Data minimisation rules
- Do not collect identity numbers, home addresses, medical information, biometrics, photographs or other sensitive categories unless a separately approved and justified requirement exists.
- Do not add advertising, behavioural profiling or unrelated analytics to the MVP.
- Avoid copying personal information into logs, URLs, analytics events or support notes.
- Use internal identifiers rather than displaying unnecessary personal details.
- Use synthetic or anonymised data for development and test fixtures.

## 7. Roles, access and authorization

The LMS uses hybrid role-based and contextual authorization. Role names alone must not determine access to every record.

### 7.1 Authorization requirements
- Authenticate the user before protected operations.
- Check the user's current account status and active role.
- Check permission for the requested action.
- Check resource context, such as Academy, course, group, enrolment or record ownership.
- Enforce authorization on the backend for every protected operation.
- Treat frontend visibility as a usability feature, never as the security boundary.
- Deny access by default when permission is absent or cannot be established.
- Re-check permissions when a sensitive operation is executed, not only when a page is first loaded.

### 7.2 Role and permission administration
- Use approved role templates and explicit permission grants.
- Support multiple roles only through the defined role-switching process.
- Apply immediate effect to role and permission revocation.
- Audit grants, changes, temporary access and revocations.
- Protect the last active Academy Admin account from accidental removal or deactivation.
- Require justification for exceptional privileged access.
- Review privileged accounts periodically.

### 7.3 Student and teacher boundaries
- Learners may access only their own permitted profile, enrolments, learning materials, submissions, feedback and progress information.
- Teachers may access only learners, groups, courses and academic records within their assigned scope and permissions.
- Academy administrators may access administrative information only as required by their assigned permissions.
- Platform-level operational access must not automatically confer unrestricted educational-record access.
- Reports and exports must apply the same scope restrictions as the underlying records.

## 8. Authentication and account security

The approved design includes email/password authentication, verified email, secure server-managed browser sessions and TOTP-based MFA for administrators.

### 8.1 Password controls
- Store passwords using Argon2id or another reviewed, appropriately configured password-hashing implementation.
- Never store or log plaintext passwords.
- Enforce reasonable password length and reject commonly compromised passwords where practical.
- Avoid arbitrary frequent password changes unless compromise or risk requires them.
- Rate-limit login and recovery attempts.
- Use generic authentication error messages that do not reveal whether an account exists.
- Use secure, single-use, expiring password-reset tokens.
- Revoke existing sessions after password reset.

### 8.2 Multi-factor authentication
- Require TOTP authenticator-based MFA for administrator accounts.
- Allow teachers to use MFA; it is not mandatory for students in the MVP.
- Protect recovery codes so they cannot be read or reused after consumption.
- Audit MFA enrolment, removal, recovery and administrative reset.
- Restrict who may perform an MFA reset and require a documented reason.
- Revoke active sessions after a privileged MFA reset.
- Notify the account holder of important authentication-security changes where a verified channel exists.

### 8.3 Registration and invitations
- Teacher accounts are created through administrator invitation.
- Student registration follows the approved controlled invitation or link process.
- Invitations are single-use, bound to the intended recipient where applicable, expiring and revocable.
- Account activation and email verification do not automatically grant course enrolment.
- Do not expose invitation tokens in logs, analytics or public issue reports.

### 8.4 Account lifecycle
- Deactivation must revoke active sessions while preserving records that must be retained.
- Reactivation requires an authorized action, reason and audit record.
- Email changes follow the approved verification and administrator-approval process.
- Duplicate accounts require controlled investigation; never automatically merge learner records.
- Account removal, enrolment removal and record disposal are distinct operations.

## 9. Session, API and web security

### 9.1 Browser sessions
- Use server-managed sessions in secure, HTTP-only cookies.
- Enforce HTTPS.
- Set appropriate Secure, SameSite, Path and Domain attributes.
- Apply server-side expiration, revocation and rotation rules.
- Revoke sessions on password reset, deactivation and relevant security events.
- Avoid storing session credentials in localStorage or sessionStorage.
- Require reauthentication for designated high-impact actions.

Exact idle and absolute session timeouts remain to be confirmed and tested.

### 9.2 CSRF and CORS
- Protect cookie-authenticated state-changing requests against CSRF.
- Validate allowed origins against an explicit allowlist.
- Never combine wildcard CORS origins with credentialed requests.
- Validate the cross-subdomain design in staging before production.
- Do not assume that frontend and API subdomains are automatically safe to trust.

### 9.3 API security
- Apply authentication and contextual authorization to every protected endpoint.
- Validate and constrain request inputs.
- Use parameterized database access through the ORM.
- Apply rate limits to authentication, invitation, recovery, upload and other abuse-sensitive endpoints.
- Use safe pagination and response filtering.
- Avoid returning internal stack traces, SQL details or sensitive fields.
- Use idempotency controls for operations where duplicate requests could cause harm.
- Keep production API documentation disabled or appropriately restricted.

### 9.4 Browser security headers
Configure and test suitable security headers, including Content-Security-Policy, Strict-Transport-Security, X-Content-Type-Options, Referrer-Policy and frame restrictions. Policy values must be compatible with the actual application and reviewed rather than copied blindly.

## 10. Database and storage security

### 10.1 PostgreSQL
- Use TLS for remote database connections.
- Keep production database access private where supported.
- Apply least-privilege database permissions.
- Separate application, migration and operational access where feasible.
- Use constraints and transactions to protect data integrity.
- Do not expose database ports to the public internet unnecessarily.
- Restrict production database access to approved operational identities.
- Monitor privileged database activity.

The proposed 14 logical schemas do not, by themselves, enforce module isolation. Application authorization, database privileges and transaction ownership must be designed together. Separate module roles must not break required atomic cross-module transactions.

### 10.2 Encryption
- Encrypt network traffic using HTTPS/TLS.
- Use provider-supported encryption at rest for databases, storage and backups.
- Apply application-managed field-level encryption to selected sensitive fields where specified by the database design.
- Store encryption keys separately from encrypted data and source control.
- Restrict key access and define rotation and recovery procedures.
- Do not claim that encryption at rest alone prevents access by privileged provider or infrastructure operators.

### 10.3 Uploaded files
- Require authorization before upload, download, replacement or deletion.
- Validate file size, type, ownership and resource relationship.
- Do not trust client-provided MIME types or filenames.
- Store files privately by default.
- Quarantine files until required malware scanning succeeds.
- Fail closed if required scanning is unavailable.
- Use short-lived presigned URLs only after permission checks.
- Prevent path traversal and unsafe content rendering.
- Audit sensitive file access and administrative actions.
- Apply category-based retention and legal-hold rules.

### 10.4 Backups
- Encrypt backups where supported.
- Restrict backup access.
- Store backup copies independently where feasible.
- Protect key material needed to restore encrypted data.
- Test restoration regularly and record results.
- Apply approved retention and disposal rules to backup copies.

## 11. Application, infrastructure and supply-chain security

- Keep frameworks, runtimes and dependencies on supported versions.
- Pin dependencies and review updates.
- Run dependency vulnerability checks in CI where available.
- Review third-party packages and CI actions before adoption.
- Protect the main branch and require checks before merge.
- Do not expose production secrets to untrusted pull-request workflows.
- Separate development, staging and production credentials and resources.
- Disable debug mode in production.
- Restrict administrative hosting and database access.
- Use managed TLS and monitor certificate renewal.
- Keep deployment artifacts identifiable and traceable to source revisions.
- Review provider security capabilities, data locations and subprocessors before selection.

## 12. Audit, logging and monitoring

### 12.1 Audited actions

At minimum, define audit events for:
- Successful and failed authentication where appropriate.
- Session revocation and privileged recovery.
- Role and permission grants, changes and revocations.
- Account activation, deactivation and reactivation.
- Invitation creation, acceptance, expiry and revocation.
- Enrolment and group changes.
- Assessment, submission, grading and feedback changes.
- Sensitive learner-record access or export where justified.
- File access and administrative file actions.
- Security settings and administrative configuration changes.
- Incident creation, assignment, escalation and closure.
- Backup restoration and high-impact job replay.

### 12.2 Audit record content

Capture the minimum useful evidence:
- Event type and timestamp.
- Actor or service identity.
- Target resource identifier.
- Action outcome.
- Relevant reason or approved justification.
- Correlation identifier.
- Context needed to investigate the event.

Do not store passwords, session tokens, MFA secrets or unnecessary personal information in audit records.

### 12.3 Integrity and access
- Ordinary application users must not edit or delete audit records.
- Corrections are recorded as new events.
- Restrict audit access to designated permissions.
- Log access to sensitive audit views.
- Evaluate tamper-evident or separately protected audit storage.
- Recognise that application-level immutability does not protect records against all database or infrastructure administrators.

### 12.4 Monitoring
Monitor authentication abuse, authorization failures, suspicious privilege changes, unusual exports, repeated file-scan failures, worker failures, backup failures and service availability. Alerts must have an assigned response owner and a documented response path.

## 13. Privacy notices, user rights and governance

Before production, prepare clear privacy information for learners, teachers and other relevant users. It should explain, in understandable language:
- Who is responsible for the relevant processing.
- What categories of information are collected.
- Why the information is used.
- Which parties or service providers may receive it.
- How long it is retained or how retention decisions are made.
- How users can raise privacy questions or requests.
- How to contact the Academy about personal information.
- Any relevant cross-border processing or hosting arrangements.

Establish a controlled process to receive, verify, assess, respond to and record privacy requests. The process must consider the rights and interests of learners and any appropriate parent, guardian or other authorised representative, based on applicable law and the learner's circumstances.

Do not promise that every request can be fulfilled by immediate deletion. Some records may be subject to legitimate retention, legal obligations, safeguarding needs or an applicable legal hold. Decisions must be reviewed and documented.

## 14. Retention, archival and disposal

- Define a retention schedule for each information category before production.
- Retain information only for an approved purpose and period.
- Distinguish account deactivation, enrolment removal, archival and permanent disposal.
- Preserve academic records only for the approved period and purpose.
- Apply shorter retention to temporary uploads, invitations, transient logs and operational data where appropriate.
- Suspend disposal when a valid legal hold or investigation requires it.
- Ensure deletion covers relevant replicas, exports and storage copies according to the approved policy and provider capabilities.
- Record approved disposal actions where necessary.
- Ensure backup expiry is included in the retention design.

Specific retention periods are intentionally not invented in this document. They require Academy policy decisions and legal review.

## 15. Third-party providers and information sharing

Before enabling a third-party service that may process personal information:
1. Identify the data it will receive.
2. Confirm the service is necessary for an approved purpose.
3. Review privacy terms, security controls and subprocessors.
4. Establish where data is stored and accessed.
5. Assess cross-border transfer implications.
6. Confirm access controls, retention, deletion and incident notification terms.
7. Document the decision and obtain required approval.
8. Configure the integration to disclose the minimum necessary information.

Do not send learner information to analytics, AI, advertising, messaging or other external services unless the use is separately approved and its legal and privacy implications have been assessed.

## 16. Security and privacy incident response

An incident may involve unauthorised access, account compromise, disclosure, alteration, loss, destruction, unavailability or suspected misuse of information or systems.

### 16.1 Response stages

1. **Identify and report:** Receive the alert or report and create an incident record.
2. **Triage:** Assess affected systems, information categories, likely impact and urgency.
3. **Contain:** Limit further access or exposure using proportionate, authorised actions.
4. **Preserve evidence:** Protect relevant logs, timestamps, configuration and other evidence.
5. **Investigate:** Establish what happened, affected records and likely cause.
6. **Notify and escalate:** Involve the responsible Academy decision-makers and obtain legal/privacy advice where needed.
7. **Recover:** Restore safe service, rotate compromised credentials and validate system integrity.
8. **Review:** Record lessons, corrective actions, owners and completion evidence.

### 16.2 Incident handling rules
- Provide a clear way for staff and users to report suspected incidents.
- Do not punish good-faith reporting.
- Limit incident details to people who need them.
- Do not include sensitive evidence in public GitHub issues or ordinary chat channels.
- Record decisions, timelines, actions and approvals.
- Preserve evidence without unnecessary copying or exposure.
- Do not make unsupported claims about the scope or cause of an incident.
- Review whether affected users, service providers or authorities must be notified.

### 16.3 Notification obligations

Applicable legal notification requirements, decision-makers and timelines must be confirmed through current legal review. This document does not invent statutory deadlines or determine whether a particular event legally qualifies as a reportable breach.

## 17. Roles and responsibilities

| Responsibility | Primary accountability |
|---|---|
| Project Owner / Academy leadership | Approves risk decisions, policies, provider selection and production readiness |
| Academy Admin | Performs authorized account, enrolment and operational administration |
| Teachers | Access and use learner information only within assigned educational responsibilities |
| Platform operational administrator | Maintains infrastructure with restricted, audited operational access |
| Developers | Implement secure code, tests, migrations and documented controls |
| Hosting and service providers | Meet their contractual and documented responsibilities as processors/service providers where applicable |
| Privacy/legal adviser | Reviews applicable obligations, notices, retention, sharing and incident decisions |

One person may perform more than one operational role in a small organisation, but privileged access and approval responsibilities should still be clearly recorded. Where practical, high-impact actions should receive independent review.

## 18. Security testing and assurance

Security requirements must be included in the testing lifecycle.

Planned checks include:
- Authentication and session security tests.
- Role and contextual authorization tests.
- Cross-user and cross-course data-isolation tests.
- API input validation and rate-limit tests.
- CSRF, CORS and cookie configuration tests.
- Password reset, invitation and MFA recovery tests.
- File upload, malware quarantine and download authorization tests.
- SQL injection and common web vulnerability checks.
- Dependency and configuration scanning.
- Audit integrity and access tests.
- Backup restoration and incident-response exercises.
- Accessibility and privacy review of user-facing notices and flows.

Testing must use synthetic data. Security findings must be recorded, prioritised, assigned and resolved or explicitly accepted by an authorised decision-maker before release.

## 19. Risk treatment and exceptions

Security and privacy risks must be recorded with:
- Risk description and affected assets or people.
- Likelihood and impact assessment.
- Existing controls.
- Proposed treatment.
- Responsible owner.
- Due date and status.
- Residual risk and approval, where accepted.

Exceptions must be time-limited, justified, documented and approved by the Project Owner or an authorised delegate. An exception must not silently disable a critical privacy or security control.

## 20. Open security and privacy validation register

| ID | Item | Required next step |
|---|---|---|
| SEC-01 | Personal information inventory | Confirm exact fields, purposes, systems and access |
| SEC-02 | Privacy/legal review | Review applicable POPIA and other relevant obligations with qualified advice |
| SEC-03 | Privacy notices | Prepare and approve clear notices for relevant user groups |
| SEC-04 | Retention schedule | Approve category-specific retention and disposal periods |
| SEC-05 | Responsible privacy roles | Confirm accountable Academy roles and any required formal appointments |
| SEC-06 | Cross-border processing | Assess provider locations, transfers and safeguards |
| SEC-07 | Session configuration | Set and test idle, absolute, rotation and revocation behaviour |
| SEC-08 | MFA recovery | Implement, test and audit recovery and reset controls |
| SEC-09 | Database privileges | Resolve module roles, migrations and atomic transaction requirements |
| SEC-10 | Encryption and key management | Select implementation, access controls, rotation and recovery process |
| SEC-11 | File scanning | Select scanner and validate quarantine/fail-closed behaviour |
| SEC-12 | Audit protection | Evaluate tamper-evident and independently protected audit storage |
| SEC-13 | Provider assessment | Review hosting, storage, email and monitoring providers |
| SEC-14 | Incident procedure | Approve contacts, escalation, evidence handling and notification workflow |
| SEC-15 | Security test coverage | Map controls to test cases and release gates |
| SEC-16 | Operational access review | Define privileged account review and emergency access procedure |

## 21. Approval and change control

This document establishes the initial security and privacy design direction for the LMS. It does not certify POPIA compliance, guarantee security, appoint a statutory role-holder or replace legal advice.

The Project Owner approves the design direction. Before production, the open validation items must be addressed according to risk, privacy/legal review completed, and required controls implemented and tested.

Any material change to information collection, sharing, access, retention, hosting or security architecture must undergo documented security and privacy review before release.

---

## Appendix A — Minimum pre-production security gate

- [ ] Personal information inventory and purposes reviewed.
- [ ] Privacy notices approved.
- [ ] Retention and disposal rules approved.
- [ ] Provider and data-location assessment completed.
- [ ] Authentication and administrator MFA tested.
- [ ] Authorization and cross-user isolation tests pass.
- [ ] Session, cookie, CORS and CSRF controls tested.
- [ ] File access and malware-scanning controls tested.
- [ ] Secrets and production configuration reviewed.
- [ ] Audit access and integrity controls tested.
- [ ] Backup restoration demonstrated.
- [ ] Incident reporting and response procedure rehearsed.
- [ ] Critical security findings resolved or formally accepted.
- [ ] Project Owner authorizes production readiness.

## Appendix B — Related project documents

- [Software Requirements Specification](../02-requirements/software-requirements-specification.md)
- [System Architecture](../03-system-design/system-architecture.md)
- [Database Design](../03-system-design/database-design.md)
- [API Design](../03-system-design/api-design.md)
- [Testing Strategy and Test Plan](../04-testing/testing-strategy-and-test-plan.md)
- [Deployment and DevOps Strategy](../05-deployment-operations/deployment-and-devops-strategy.md)
