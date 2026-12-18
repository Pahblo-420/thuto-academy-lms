# Database Design Document

**Project:** Thuto Academy of Excellence LMS  
**Document:** Database Design Document (DDD)  
**Version:** 0.1  
**Status:** Initial design baseline — detailed technical validation outstanding  
**Owner:** Project Owner, Thuto Academy of Excellence  
**Last updated:** 18 December 2026  
**Related document:** [System Architecture](./system-architecture.md)  
**Requirements baseline:** [Software Requirements Specification](../02-requirements/software-requirements-specification.md)

---

## 1. Purpose

This document describes the proposed logical and physical database design for the Thuto Academy of Excellence Learning Management System (LMS). It translates the approved system architecture and requirements baseline into a structured data model.

It is intended to guide implementation, database migrations, testing, security controls and future maintenance. It is a design document, not an executed database schema. No production database, credentials, real learner records or secrets are contained here.

## 2. Design status and decision boundaries

The Project Owner has approved the overall architectural direction: a Python/FastAPI backend, SQLAlchemy, PostgreSQL as the preferred relational database, and one database deployment organised into 14 logical schemas.

The following remain subject to technical validation before production implementation:

- The selected PostgreSQL hosting provider and its free-tier limits, backups, recovery options and connection limits.
- Whether separate database roles can be used per module without undermining operations that require a single atomic transaction across module-owned records.
- Exact column types, lengths, nullability, indexes and constraint definitions for each implemented table.
- The selected durable Python job-processing library and its database integration.
- Field-level encryption implementation and key-management arrangements.
- Audit-log tamper-evidence and protection from infrastructure-level administrators.
- Actual backup frequency, point-in-time recovery availability, and demonstrated recovery objectives.

Where this document describes a proposed structure, it should not be interpreted as proof that a provider or implementation supports it.

## 3. Database design principles

1. **Relational integrity:** use primary keys, foreign keys, unique constraints, check constraints and transactions to protect data consistency.
2. **Module ownership:** each logical module owns its tables and is responsible for its business rules.
3. **Least privilege:** application and database access must be limited to the minimum permissions required.
4. **Privacy by design:** collect only data required for the LMS's educational and operational purposes.
5. **Traceability:** important academic, administrative and security actions must be auditable.
6. **Controlled lifecycle:** records must follow defined activation, archival, suspension, completion, removal and retention rules.
7. **Atomic operations:** related changes that must succeed or fail together must be committed in one database transaction.
8. **Recoverability:** backup and restoration processes must be documented and tested.
9. **Migration discipline:** schema changes must be version-controlled and applied through Alembic migrations.
10. **No premature complexity:** use a single PostgreSQL deployment initially; do not introduce separate databases or a message broker without a justified requirement.

## 4. Logical database organisation

The database is organised into the following 14 PostgreSQL schemas. A schema is a namespace and ownership boundary; it does not, by itself, enforce application-level module isolation.

| Schema | Owning module | Main responsibility |
|---|---|---|
| `identity_access` | Identity & Access | Accounts, credentials, roles, permissions, sessions and invitations |
| `student_management` | Student Management | Learner profiles and institutional student identifiers |
| `course_management` | Course Management | Courses, subjects, course structure and teaching assignments |
| `enrolment_groups` | Enrolment & Groups | Enrolments, groups, membership and transfers |
| `learning_content` | Learning Content | Learning units, lessons and learning resources |
| `assessment` | Assessment | Assessment definitions, questions and assessment configuration |
| `submissions_grading` | Submissions & Grading | Attempts, submissions, marks, feedback and grading |
| `learning_progress` | Learning Progress | Learner progress and completion records |
| `attendance` | Attendance | Attendance sessions and learner attendance records |
| `announcements` | Announcements | Academy, course and group announcements |
| `notifications` | Notifications | Notification preferences, delivery records and durable outbox |
| `reporting_analytics` | Reporting & Analytics | Reporting read models and materialised aggregates, if needed |
| `administration` | Administration | Academy configuration and controlled administrative records |
| `audit` | Audit | Application audit events and security-relevant activity records |

The schema names are proposed stable identifiers. Any renaming after migrations have been deployed will require a controlled migration.

## 5. Entity model

The following table catalogue is a logical starting point. It identifies the main entities and ownership; it does not claim that every optional entity must be implemented in the first release. Exact fields are to be refined during implementation planning and migration design.

### 5.1 Identity & Access — `identity_access`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `users` | Platform identity and login account | Referenced by profiles and module records |
| `user_credentials` | Password hash and credential metadata | Belongs to a user |
| `user_emails` | Email addresses and verification state | Belongs to a user; verified email is unique platform-wide |
| `roles` | Role templates such as Academy Admin, Teacher and Student | Linked to permissions |
| `permissions` | Granular permission definitions | Linked to roles and grants |
| `role_permissions` | Permissions assigned to role templates | References roles and permissions |
| `user_role_assignments` | Permanent or temporary role assignments | References users and roles; records grantor and validity |
| `user_permission_grants` | Individual permission grants where authorised | References users and permissions |
| `sessions` | Server-managed session state and revocation | Belongs to a user |
| `invitations` | Controlled, single-use account invitations | References inviter; may be linked to an intended email |
| `mfa_methods` | MFA enrolment metadata | Belongs to a user |
| `mfa_recovery_codes` | Protected recovery-code verifiers and use state | Belongs to a user |
| `account_recovery_requests` | Controlled account recovery workflow | References user and reviewing administrator |
| `email_change_requests` | Verification and approval workflow for email changes | References user and reviewer |
| `account_status_history` | History of activation and deactivation changes | References user and actor |

Password values must never be stored in plaintext. Store a strong password hash (Argon2id is the selected direction), not a reversible password. MFA secrets and recovery material require appropriate cryptographic protection; recovery codes should be stored as secure verifiers rather than readable codes.

### 5.2 Student Management — `student_management`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `student_profiles` | Learner-specific profile and Academy student number | One-to-one with a platform user |
| `student_contact_details` | Necessary learner contact details | Belongs to a student profile |
| `student_status_history` | Controlled student-status changes | References student and actor |
| `student_notes` | Restricted administrative notes, if approved for MVP | References student and author |

The student number must be unique. A student's platform user ID is also unique. Duplicate-account investigations must be handled through a controlled process; accounts must not be automatically merged.

Do not add parent/guardian portal functionality or collect additional family data unless a separately approved requirement establishes the need and lawful handling.

### 5.3 Course Management — `course_management`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `courses` | Course offering, such as Grade 10 Mathematics | Owned by course management |
| `course_subjects` | Subject definitions or subject associations | Referenced by courses |
| `course_terms` | Academic delivery periods, if required | Belongs to a course or Academy configuration |
| `course_teacher_assignments` | Teacher-to-course assignment | References user and course |
| `course_status_history` | Publication and availability changes | References course and actor |

The initial educational scope is supplementary Grade 10–11 Mathematics and Physical Sciences learning. The LMS does not make official school progression or promotion decisions.

### 5.4 Enrolment & Groups — `enrolment_groups`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `enrolments` | Student association with a course | References student and course |
| `groups` | Teaching or learning groups | May belong to a course |
| `group_memberships` | Student membership in a group | References group and enrolment |
| `group_transfer_history` | Record of controlled group transfers | References old/new group and actor |
| `enrolment_status_history` | History of enrolment state changes | References enrolment and actor |

Enrolment lifecycle states in the requirements baseline are **Active, Archived, Suspended, Completed and Removed**. These states must have explicit and tested access semantics. In particular, removal revokes the student's association and course access; it does not delete the student's platform account or unrelated academic records. An archived enrolment must not silently be treated as an active enrolment.

Critical enrolment and group-transfer operations must use transactions and appropriate row-level locking or equivalent concurrency control to prevent conflicting updates.

### 5.5 Learning Content — `learning_content`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `learning_units` | Organised course content sections | Belongs to a course |
| `lessons` | Individual learning lessons | Belongs to a learning unit |
| `learning_resources` | References to documents, videos or other materials | Belongs to a lesson or unit |
| `content_versions` | Version history for important learning content | References content item and editor |
| `content_publication_history` | Publication and withdrawal events | References content item and actor |

File bytes should be stored in object storage, not directly in ordinary relational table columns, except where a specific technical need justifies otherwise. PostgreSQL stores metadata and ownership relationships.

### 5.6 Assessment — `assessment`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `assessments` | Quiz, test or other assessment definition | Belongs to a course or learning unit |
| `assessment_questions` | Question definitions and ordering | Belongs to an assessment |
| `question_options` | Answer options for supported question types | Belongs to a question |
| `assessment_rules` | Availability, attempt and scoring configuration | Belongs to an assessment |
| `assessment_publication_history` | Assessment publication changes | References assessment and actor |

Assessment answers and learner attempts belong to Submissions & Grading, not to the assessment-definition tables.

### 5.7 Submissions & Grading — `submissions_grading`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `assessment_attempts` | A learner's attempt at an assessment | References assessment and enrolment |
| `responses` | Learner responses within an attempt | References attempt and question |
| `submissions` | Submitted work and submission metadata | References learner and learning task |
| `grades` | Marks and grading outcome | References submission or attempt |
| `feedback` | Teacher feedback | References submission or grade |
| `grading_history` | Mark and feedback changes | References grade and actor |

The design must preserve a traceable history of important grading changes. Corrections should be recorded as new history entries rather than silently erasing the fact that a previous grade existed.

### 5.8 Learning Progress — `learning_progress`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `learner_content_progress` | Learner progress through lessons or units | References learner and content item |
| `course_progress_snapshots` | Optional derived progress summaries | References learner and course |
| `completion_records` | Completion events for defined learning activities | References learner and activity |

Progress summaries may be recalculated from authoritative activity records. They must not become a competing source of truth for grades, enrolment status or attendance.

### 5.9 Attendance — `attendance`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `attendance_sessions` | Scheduled or recorded learning sessions | References course/group |
| `attendance_records` | Learner attendance state for a session | References session and learner/enrolment |
| `attendance_change_history` | Corrections to attendance records | References attendance record and actor |

Attendance corrections must be attributable to an authorised actor and retained according to an approved retention policy.

### 5.10 Announcements — `announcements`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `announcements` | Announcement content and publication state | References author |
| `announcement_audiences` | Target course, group or Academy audience | References announcement and target |
| `announcement_read_states` | Optional per-user read state | References announcement and user |

Audience membership and permission checks must be evaluated at access time. An announcement must not grant access to a course or override enrolment permissions.

### 5.11 Notifications — `notifications`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `notification_preferences` | User notification preferences | Belongs to a user |
| `notifications` | In-app notification records | References recipient and source event |
| `notification_deliveries` | Delivery attempts and outcomes | References notification |
| `outbox_events` | Durable events awaiting asynchronous processing | Written in the same transaction as the originating business change |
| `job_records` | Durable background work records, if retained in this schema | Tracks execution, retries and outcomes |

The final placement of generic job records may change when the job-processing library is selected. The transactional outbox is required for reliable publication of important business events. Delivery is at-least-once; handlers must be idempotent. Exactly-once delivery must not be assumed.

### 5.12 Reporting & Analytics — `reporting_analytics`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `report_definitions` | Saved report definitions, if required | References creator |
| `report_runs` | Report execution metadata | References report and requester |
| `report_read_models` | Derived read models, only when justified | Derived from owning modules |

Owning modules remain the authoritative source for their records. Reporting must use authorised module interfaces or approved read models. Materialised views and denormalised copies should be introduced only when performance or reporting needs justify them.

### 5.13 Administration — `administration`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `academy_settings` | Academy-level LMS configuration | Updated by authorised administrator |
| `configuration_history` | History of important configuration changes | References setting and actor |
| `retention_policies` | Approved data-category retention configuration | References approving actor/version |
| `administrative_incidents` | Controlled incident records and lifecycle | References reporter and assigned/reviewing actors |
| `recovery_actions` | High-impact recovery and replay approvals | References action, requester and reviewer |

Configuration changes affecting access, retention, security or system behaviour must be permission-controlled and auditable.

### 5.14 Audit — `audit`

| Proposed table | Purpose | Important relationships |
|---|---|---|
| `audit_events` | Application audit trail for significant actions | References actor where available |
| `security_events` | Security-relevant events and suspicious activity | May reference user/session |
| `audit_access_events` | Access to restricted audit information | References viewer and target |
| `audit_integrity_checkpoints` | Optional integrity verification metadata | References a defined audit range/checkpoint |

Audit records should capture actor, action, target, timestamp, outcome and relevant non-sensitive context. Never record passwords, raw session tokens, MFA secrets or unnecessary learner-sensitive content. Ordinary application workflows must not edit or delete audit events. This does not, by itself, protect audit records from database or infrastructure administrators; stronger tamper-evident or separately protected storage must be evaluated.

## 6. Conceptual entity relationships

The following diagram illustrates the principal relationships. It is intentionally simplified and does not show every table or every optional relationship.

```mermaid
erDiagram
    USER ||--o| STUDENT_PROFILE : "may have"
    USER ||--o{ USER_ROLE_ASSIGNMENT : receives
    ROLE ||--o{ USER_ROLE_ASSIGNMENT : assigned
    ROLE ||--o{ ROLE_PERMISSION : grants
    PERMISSION ||--o{ ROLE_PERMISSION : included
    USER ||--o{ SESSION : owns
    USER ||--o{ INVITATION : invites

    COURSE ||--o{ COURSE_TEACHER_ASSIGNMENT : has
    USER ||--o{ COURSE_TEACHER_ASSIGNMENT : teaches
    COURSE ||--o{ ENROLMENT : receives
    STUDENT_PROFILE ||--o{ ENROLMENT : holds
    COURSE ||--o{ LEARNING_UNIT : contains
    LEARNING_UNIT ||--o{ LESSON : contains
    LESSON ||--o{ LEARNING_RESOURCE : uses

    COURSE ||--o{ LEARNING_GROUP : organises
    LEARNING_GROUP ||--o{ GROUP_MEMBERSHIP : contains
    ENROLMENT ||--o{ GROUP_MEMBERSHIP : participates

    COURSE ||--o{ ASSESSMENT : offers
    ASSESSMENT ||--o{ ASSESSMENT_QUESTION : contains
    ASSESSMENT ||--o{ ASSESSMENT_ATTEMPT : receives
    ENROLMENT ||--o{ ASSESSMENT_ATTEMPT : makes
    ASSESSMENT_ATTEMPT ||--o{ RESPONSE : contains
    ASSESSMENT_ATTEMPT ||--o| GRADE : produces

    COURSE ||--o{ ATTENDANCE_SESSION : schedules
    ATTENDANCE_SESSION ||--o{ ATTENDANCE_RECORD : records
    ENROLMENT ||--o{ ATTENDANCE_RECORD : attends

    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ AUDIT_EVENT : acts
```

The diagram is conceptual. The implementation may use different physical names, additional junction tables, and explicit history tables where required.

## 7. Keys and identifiers

### 7.1 Primary keys

- Every independently addressable entity must have a primary key.
- UUIDs are the preferred application-facing identifier direction to reduce exposure of sequential internal identifiers and simplify distributed references if needed later.
- The exact UUID generation strategy and database type must be confirmed during implementation.
- Human-readable identifiers, such as Academy student numbers, are separate business identifiers and must have their own uniqueness constraints.

### 7.2 Foreign keys

- Foreign keys must be used where the relationship is stable and the referenced record is in the same database.
- Cross-schema foreign keys may be used selectively where they protect essential integrity and do not create unacceptable module coupling.
- Do not create circular dependencies between modules without a documented reason.
- For references to external object storage, store an opaque object key and metadata; do not treat a storage URL as a relational foreign key.
- Deletion behaviour must be explicit. Avoid broad cascading deletes for academic, financial-adjacent, identity, audit or historical records.

### 7.3 Unique constraints

Expected uniqueness rules include:

- Platform user ID.
- Verified email address across the platform.
- Academy student number.
- Role and permission codes.
- A learner's active membership in a given group where the business rule requires one active membership.
- A learner's attendance record for a given attendance session.
- Idempotency keys for relevant event handlers and operations.

The precise scope and treatment of historical records must be reflected in the final constraints.

## 8. Data types and column conventions

Use PostgreSQL-native types where appropriate. Final types must be selected per field during migration design.

| Data category | Preferred direction | Notes |
|---|---|---|
| Internal identifiers | UUID | Primary and foreign keys |
| Human-readable codes | VARCHAR/TEXT | Apply length and uniqueness rules |
| Long-form content | TEXT | Validate at application boundary |
| Timestamps | TIMESTAMPTZ | Store timezone-aware instants in UTC |
| Calendar-only dates | DATE | Use when time-of-day is not meaningful |
| Boolean state | BOOLEAN | Avoid ambiguous string flags |
| Counts and bounded quantities | INTEGER/BIGINT | Select range based on expected scale |
| Exact numeric values | NUMERIC | Avoid floating point for exact values |
| Flexible structured metadata | JSONB, selectively | Do not use JSONB instead of relational modelling |
| Binary files | Object storage | Store metadata and object key in PostgreSQL |
| Passwords | Encoded password hash | Never plaintext or reversible encryption |

Conventions:

- Use consistent snake_case table and column names.
- Use explicit names such as `created_at`, `updated_at`, `created_by` where appropriate.
- Store timestamps as timezone-aware values and standardise application handling to UTC.
- Avoid storing derived values if they can be safely and efficiently calculated from authoritative data.
- Avoid nullable columns where a meaningful required value or explicit state can be represented.
- Use database defaults only where they are part of the documented data contract.

## 9. Statuses, lifecycle and history

Statuses must be explicit, validated and documented. Do not use arbitrary free-text status values.

- Use constrained text values or PostgreSQL enums after considering migration flexibility. The final choice should be consistent and documented.
- Record important lifecycle transitions in history tables where the requirements call for traceability.
- A status transition must be validated by the owning module.
- Status history should include the entity, previous and new state, actor, timestamp and an appropriate reason where required.
- Do not infer permissions solely from a display label or a client-side status value.

For enrolments, the required states are Active, Archived, Suspended, Completed and Removed. The owning module must enforce the access rules associated with each state.

## 10. Transactions and concurrency

### 10.1 Transaction boundaries

A business operation that changes multiple records which must remain consistent must use one database transaction. Examples include:

- Creating an enrolment and its required history/audit/outbox records.
- Transferring a learner between groups and recording the transfer.
- Saving a grade and its required grading history.
- Changing a role assignment and recording the security audit event.

A failed transaction must roll back all changes within that transaction.

### 10.2 Cross-module operations

The architecture uses one PostgreSQL deployment and a modular monolith. Some operations may need to update records owned by more than one module atomically.

The detailed design must define a controlled transaction interface for such operations. Module boundaries must not be bypassed through arbitrary table writes. The preferred approach is for the application service to coordinate the operation while each module exposes explicit operations/repositories that participate in the same transaction.

Separate database roles and separate connection pools per module may complicate a shared atomic transaction. This is an explicit validation item; do not implement role isolation in a way that silently breaks transaction guarantees.

### 10.3 Concurrency control

- Use row-level locking for critical enrolment and group-transfer operations where competing changes could create inconsistent state.
- Use optimistic concurrency/version columns for suitable edit workflows.
- Define unique constraints to prevent duplicate concurrent records.
- Retry only operations known to be safe to retry.
- Keep transactions short; do not hold database locks while waiting for external network services.

## 11. Transactional outbox and background work

For important business events, write the business change and its outbox event in the same transaction.

A worker will later claim and process the event. The design must support:

- At-least-once delivery.
- Idempotent event handlers.
- Attempt counts and retry scheduling.
- Backoff for transient failures.
- Dead-letter or terminal-failure handling.
- Administrative inspection and controlled recovery.
- Distinguishing a retry from an intentional replay.
- Audit records for high-impact recovery actions.

A notification or other secondary delivery failure must not undo a successfully committed primary business operation. Required synchronous validation must, however, succeed before the primary operation is committed.

The final job-record structure and library remain to be selected and validated.

## 12. Indexing and query design

Indexes should be added for demonstrated query patterns and important constraints, not indiscriminately.

Expected index candidates include:

- Unique indexes for verified email and student number.
- Foreign-key columns used frequently in joins.
- Enrolment lookups by student, course and status.
- Group membership lookups by group and enrolment.
- Content lookup by course, unit and publication state.
- Assessment attempts by assessment and enrolment.
- Attendance records by session and enrolment.
- Notifications by recipient and unread/delivery state.
- Outbox events by processing state and next-attempt time.
- Audit events by timestamp, actor, action and target where appropriate.

Before adding an index, consider write overhead, storage, selectivity and actual query plans. Use `EXPLAIN` and `EXPLAIN ANALYZE` in a safe test environment. Avoid exposing sensitive data through diagnostic output.

## 13. Security and privacy controls

### 13.1 Access control

- Use least-privilege database credentials.
- Keep database access private; never expose PostgreSQL directly to public clients.
- Application authorization remains mandatory even when database roles or schemas are used.
- Validate tenant/Academy context and resource ownership at the application boundary.
- Do not rely on hidden UI controls as security enforcement.
- Restrict direct production database access and audit privileged access.

### 13.2 Sensitive data

- Identify and classify personal and sensitive fields before implementation.
- Encrypt transport connections.
- Use application-managed field-level encryption for selected sensitive fields where justified.
- Keep encryption keys separate from the database and source repository.
- Never commit credentials, tokens, encryption keys, real student records or production connection strings.
- Logs must not contain passwords, session tokens, MFA secrets or unnecessary personal/academic details.

### 13.3 Audit integrity

- Ordinary application roles must not update or delete audit records.
- Corrections must be appended as new events, not silently overwrite history.
- Evaluate append-only permissions, integrity checks, cryptographic chaining or separately protected audit storage.
- Document the limits of protection against database administrators and infrastructure operators.

### 13.4 Privacy and retention

- Collect only information necessary for defined Academy purposes.
- Define retention periods by data category through an approved policy and legal review.
- Support authorised access, correction and disposal processes.
- Preserve records subject to a legitimate legal hold.
- Do not invent retention periods or claim POPIA compliance solely because technical controls exist; the Academy's privacy and legal requirements need appropriate review.

## 14. File metadata and object storage

File content is stored outside PostgreSQL in an S3-compatible object-storage service. PostgreSQL stores the file metadata and resource relationship.

A proposed file metadata record should support:

- Opaque file identifier and object key.
- Original filename, safely handled.
- Media type and file size.
- Cryptographic checksum or integrity metadata.
- Uploader identity and upload timestamp.
- Owning Academy resource and parent relationship.
- File category and version.
- Scan status and quarantine state.
- Availability/deletion state and retention classification.

Files must not be available to learners until validation and required malware scanning have succeeded. If scanning is unavailable, access must fail closed. Downloads must re-check current authorisation; a temporary signed URL is a bearer capability and must expire quickly.

The exact object-storage provider, malware scanner, size limits and backup arrangement remain open validation items.

## 15. Migrations and schema versioning

- Use Alembic for database migrations.
- Store migration scripts in version control.
- Every schema change must have a reviewable migration and an associated application change where applicable.
- Test migrations against a representative non-production database.
- Prefer backward-compatible expand-and-contract migrations for changes that affect deployed application versions.
- Do not make destructive changes without a documented data migration and recovery plan.
- Track the migration revision applied to each environment.
- Never edit an already-applied migration to change its historical meaning; create a new migration instead.

## 16. Backup, recovery and availability

The requirements baseline sets recovery targets of **RPO no greater than 24 hours** and **RTO no greater than 8 hours**. The architecture direction prefers daily backups and would like more frequent recovery points (potentially every six hours) where a free-tier service supports them.

These are targets, not proven capabilities.

The implementation must establish:

- What the selected provider actually backs up.
- Whether backups include database objects, roles and required configuration.
- Whether point-in-time recovery/WAL archiving is available.
- Whether backup copies can be stored independently of the primary database.
- Encryption and access controls for backups.
- Retention and deletion policy for backup copies.
- A documented restore procedure.
- Periodic restore tests with recorded results.

A six-hour scheduled backup does not by itself guarantee a six-hour RPO. Recovery objectives must be measured through the actual backup and restore process.

## 17. Performance and capacity considerations

The requirements baseline includes an initial target of 50 concurrent users and ordinary requests with a 95th-percentile response time below two seconds. These targets must be tested under representative workloads.

Database-related implementation considerations:

- Use connection pooling and calculate the combined connection budget for API instances and background workers.
- Paginate potentially large result sets.
- Avoid N+1 query patterns.
- Select eager/lazy loading deliberately in SQLAlchemy.
- Keep long-running reports away from latency-sensitive user operations where possible.
- Monitor slow queries, lock contention, connection saturation and storage growth.
- Use reporting read models only when measured needs justify them.

Do not claim that these targets have been achieved until load and performance tests provide evidence.

## 18. Development, testing and environment separation

- Use a local PostgreSQL instance for development and automated tests.
- Keep development, test/staging and production databases separate.
- Never copy real learner data into development or test environments unless a specifically approved and protected process permits it; prefer synthetic test data.
- Automated tests must cover constraints, permissions, transaction rollback, concurrent enrolment/group changes, migration upgrades and downgrade feasibility where supported.
- Test that removed or suspended enrolments cannot access protected course resources.
- Test that notifications and other secondary failures do not roll back committed primary operations.
- Test outbox duplicate delivery and idempotent processing.
- Test backup restoration before production reliance.

## 19. Open design and validation register

| ID | Item | Required validation |
|---|---|---|
| DB-01 | PostgreSQL provider | Confirm free-tier limits, region, availability, connection cap, storage and production suitability |
| DB-02 | Module database roles | Prove least-privilege access while preserving required cross-module atomic transactions |
| DB-03 | Cross-schema integrity | Finalise which cross-schema foreign keys are appropriate and document ownership |
| DB-04 | Job processing | Select and test a durable Python job library using the chosen PostgreSQL setup |
| DB-05 | Backup and recovery | Verify backup scope, frequency, PITR/WAL, independent copies and restore objectives |
| DB-06 | Encryption | Define field classification, encryption approach, key storage, rotation and recovery |
| DB-07 | Audit integrity | Evaluate tamper-evident controls and separately protected audit storage |
| DB-08 | File storage | Select and validate S3-compatible storage, access policy, scanning and retention |
| DB-09 | Data retention | Obtain Academy policy and appropriate POPIA/legal review before setting periods |
| DB-10 | Performance | Test representative queries, indexes, connection pools and stated workload targets |
| DB-11 | Migration safety | Validate Alembic migration and rollback/recovery procedures |
| DB-12 | Entity detail | Finalise field-level data dictionary and constraints before implementation |

## 20. Approval and change control

This document records the proposed database design direction under the Project Owner's previously stated blanket approval of the Phase 3 architecture direction. It does not imply that every field-level detail, provider choice or unresolved validation item has been technically verified.

Changes to the data model must be traceable to an approved requirement, defect, security/privacy need or documented technical decision. Material changes to the architecture or data ownership model must be recorded and reviewed before implementation.

---

## Appendix A — Implementation sequence

The following sequence is a suggested order for turning this logical design into migrations. It is not a requirement to create every table at once.

1. Establish PostgreSQL development configuration and Alembic.
2. Implement identity and access foundations.
3. Implement student profiles and course definitions.
4. Implement enrolments and groups, including lifecycle and concurrency rules.
5. Implement learning content and file metadata.
6. Implement assessment, submissions and grading.
7. Implement progress and attendance.
8. Implement announcements and notifications/outbox.
9. Implement administration, reporting and audit extensions.
10. Add performance indexes based on measured queries and test recovery procedures.

## Appendix B — Related project documents

- [Software Requirements Specification](../02-requirements/software-requirements-specification.md)
- [System Architecture](./system-architecture.md)
