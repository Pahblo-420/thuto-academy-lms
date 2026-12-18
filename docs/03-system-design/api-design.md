# API Design Document

**Project:** Thuto Academy of Excellence Learning Management System (LMS)  
**Document ID:** API-001  
**Version:** 0.1  
**Status:** Initial design baseline — endpoint-level validation and implementation outstanding  
**Owner:** Project Owner, Thuto Academy of Excellence  
**Last updated:** 18 December 2026  
**Related documents:** [System Architecture](./system-architecture.md) · [Database Design](./database-design.md) · [Software Requirements Specification](../02-requirements/software-requirements-specification.md)

---

## 1. Purpose

This document defines the proposed application programming interface (API) between the LMS web frontend and the Python backend. It establishes API conventions, authentication expectations, resource boundaries, endpoint groups, request/response formats, error handling, security requirements and versioning rules.

The initial API is a versioned REST API implemented by FastAPI within the approved modular-monolith architecture. This document is a design baseline, not an implemented or deployed API specification. Exact endpoint payloads, field-level validation and OpenAPI output will be refined alongside implementation and tests.

## 2. Scope

The API supports the approved MVP for supplementary Grade 10–11 Mathematics and Physical Sciences learning.

It provides the frontend with controlled access to:

- Identity, authentication, sessions and account recovery.
- Student profiles and account administration.
- Courses, subjects and teacher assignments.
- Enrolments, groups and transfers.
- Learning content and file metadata.
- Assessments, attempts and submissions.
- Grading and feedback.
- Learning progress and attendance.
- Announcements and notifications.
- Reports and permitted exports.
- Academy/platform administration, support workflows and audit information.

The API does not introduce a parent portal, live lessons, direct messaging, an AI tutor, native mobile applications or complex billing into the MVP.

## 3. API architectural principles

1. **One public API boundary:** the frontend communicates with the backend through HTTPS; it does not connect directly to PostgreSQL or internal module repositories.
2. **Versioned REST:** all application endpoints are under `/api/v1/`.
3. **Module ownership:** endpoints are grouped by the module that owns the business operation and data.
4. **Server-side security:** authentication, authorization, validation and resource ownership checks are enforced by the backend.
5. **Fail closed:** protected operations are denied if identity, authorization or required validation cannot be established.
6. **Consistent contracts:** success and error responses follow shared conventions.
7. **Explicit state transitions:** sensitive workflows use commands and validated transitions, not unrestricted status updates.
8. **Idempotency where needed:** retryable commands must not accidentally duplicate important business effects.
9. **No false success:** an operation is reported as successful only after its required transaction commits.
10. **Traceability:** API operations map to requirements, use cases, tests and audit events.
11. **Privacy:** responses expose only information the current user is authorised to access.
12. **Incremental delivery:** endpoint groups are implemented as their modules become ready; the full catalogue is not a demand to build every feature at once.

## 4. Base URL and versioning

### 4.1 Base path

The production API is intended to be hosted at:

```text
https://api.thutoacademy.co.za/api/v1/
```

Development and test environments use their own configured API origins. The frontend must obtain the API base URL from environment configuration; it must not hard-code production endpoints into source code.

### 4.2 Versioning rules

- The first public application API version is `v1`.
- Additive, backward-compatible changes may be made within `v1`.
- Breaking changes require a new major API version, such as `v2`.
- A field must not be silently repurposed with a different meaning.
- Deprecated operations must be documented with a migration path and a planned removal policy.
- Internal Python module interfaces are not automatically public API contracts.

### 4.3 HTTP methods

| Method | Intended use |
|---|---|
| GET | Retrieve a resource or collection; must not change business state |
| POST | Create a resource or execute a command/action |
| PUT | Replace a resource representation where full replacement is appropriate |
| PATCH | Partially update permitted fields |
| DELETE | Remove a resource only where the approved lifecycle and retention rules allow it |

For important academic and administrative records, a named action endpoint is preferred over a generic delete or unrestricted status patch. For example, an enrolment should be suspended through a validated transition operation, not by writing an arbitrary status value.

## 5. Authentication and session model

### 5.1 Browser authentication

The initial browser application uses secure server-managed sessions.

- Login establishes a server-side session.
- The session identifier is delivered using a Secure, HTTP-only cookie over HTTPS.
- Cookie SameSite and domain/path settings must be selected and tested for the frontend and API subdomains.
- Session identifiers must not be placed in URLs, local storage or application logs.
- Session expiry, revocation and renewal are managed by the backend.
- State-changing requests require CSRF protection.
- The frontend must not treat possession of a user ID or role value as proof of identity or authority.

The intended frontend and API origins are separate subdomains of `thutoacademy.co.za`. Cookie, CORS, CSRF and browser behaviour across these origins are explicit technical validation items. The final cookie configuration must be proven in supported browsers before production.

### 5.2 Authentication endpoints

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/auth/login` | Authenticate with verified email and password | Public, rate-limited |
| POST | `/auth/logout` | Revoke current session | Authenticated |
| GET | `/auth/session` | Return current session and permitted account context | Authenticated |
| POST | `/auth/refresh` | Renew a session where policy permits | Authenticated, CSRF protected |
| POST | `/auth/password/forgot` | Request password recovery | Public, rate-limited |
| POST | `/auth/password/reset` | Complete password reset using a valid recovery token | Token protected, rate-limited |
| POST | `/auth/email/verify` | Verify an email using a single-use verification token | Token protected |
| POST | `/auth/email/change-requests` | Request an email address change | Authenticated |
| POST | `/auth/email/change-requests/{request_id}/verify` | Verify the new email address | Token protected |
| POST | `/auth/mfa/enrolment` | Begin TOTP enrolment | Authenticated; policy controlled |
| POST | `/auth/mfa/enrolment/confirm` | Confirm TOTP enrolment | Authenticated |
| POST | `/auth/mfa/challenge` | Complete a login MFA challenge | Pending-authentication session |
| POST | `/auth/mfa/recovery` | Use a recovery code in the approved recovery workflow | Protected, rate-limited |
| POST | `/auth/active-role` | Switch active role among assigned roles | Authenticated; reauthentication may be required |

The exact MFA route sequence and pending-authentication state model will be finalised in the authentication implementation design. Recovery codes and reset tokens must be single-use and securely stored as verifiers or hashes as appropriate.

### 5.3 Registration and invitations

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/invitations/accept` | Accept a valid account invitation | Invitation token |
| POST | `/invitations` | Create an invitation | Academy Administrator; permission checked |
| GET | `/invitations` | List invitations within permitted Academy scope | Academy Administrator |
| GET | `/invitations/{invitation_id}` | View invitation details | Authorised administrator |
| POST | `/invitations/{invitation_id}/revoke` | Revoke an unused invitation | Authorised administrator |
| POST | `/invitations/{invitation_id}/resend` | Issue a replacement delivery for a still-valid invitation | Authorised administrator |

Invitations are single-use, email-bound, expiring and revocable. Expired invitations require an authorised administrator to issue a replacement. Invitation acceptance and email verification activate an account according to policy; they do not automatically grant course enrolment.

## 6. API resource groups and endpoint catalogue

The following catalogue defines the intended resource groups and representative endpoint contracts. It is a planning-level catalogue. Exact list filters, response fields and permission names will be specified with each feature and its tests.

### 6.1 Identity & Access

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/users/me` | Retrieve the current user's profile/account summary |
| PATCH | `/users/me` | Update permitted self-service profile fields |
| GET | `/users/me/roles` | List roles assigned to the current user |
| GET | `/users` | Search/list accounts within permitted scope |
| POST | `/users` | Create an account through an approved administrative workflow, if enabled |
| GET | `/users/{user_id}` | View an account within authorised scope |
| PATCH | `/users/{user_id}` | Update permitted administrative account fields |
| POST | `/users/{user_id}/deactivate` | Deactivate an account and revoke sessions |
| POST | `/users/{user_id}/reactivate` | Reactivate an account with reason and audit |
| GET | `/roles` | List role templates |
| POST | `/users/{user_id}/roles` | Assign a role with required scope and duration |
| DELETE | `/users/{user_id}/roles/{assignment_id}` | Revoke a role assignment where permitted |
| POST | `/users/{user_id}/permissions` | Grant an individual permission where authorised |
| DELETE | `/users/{user_id}/permissions/{grant_id}` | Revoke an individual permission |
| GET | `/users/{user_id}/sessions` | Review sessions where permitted |
| POST | `/users/{user_id}/sessions/revoke` | Revoke sessions through an authorised workflow |

Account deactivation preserves academic and administrative records and revokes sessions. Reactivation requires an authorised administrator, reason, audit and notification as specified by the requirements. The last active Academy Administrator must be protected from ordinary deactivation or removal.

### 6.2 Student Management

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/students` | List/search students within permitted scope |
| POST | `/students` | Create a student profile through an approved account workflow |
| GET | `/students/{student_id}` | Retrieve an authorised student profile |
| PATCH | `/students/{student_id}` | Update permitted student profile fields |
| GET | `/students/{student_id}/status-history` | View authorised student status history |
| GET | `/students/{student_id}/enrolments` | List permitted enrolment information |
| GET | `/students/{student_id}/progress` | Retrieve authorised learning progress summary |

Student profile access must be scoped to the current user's permissions and relationship to the learner. Sensitive fields must be omitted unless specifically required and authorised.

### 6.3 Course Management

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/subjects` | List available subject definitions |
| GET | `/courses` | List courses visible to the current user |
| POST | `/courses` | Create a course |
| GET | `/courses/{course_id}` | Retrieve course details |
| PATCH | `/courses/{course_id}` | Update permitted course details |
| POST | `/courses/{course_id}/publish` | Publish a course |
| POST | `/courses/{course_id}/archive` | Archive a course through a validated transition |
| GET | `/courses/{course_id}/teachers` | List assigned teachers |
| POST | `/courses/{course_id}/teachers` | Assign a teacher |
| DELETE | `/courses/{course_id}/teachers/{assignment_id}` | End a teacher assignment where permitted |
| GET | `/courses/{course_id}/overview` | Retrieve an authorised course overview |

Course publication and archival are explicit actions. A course's visibility does not override enrolment or resource-level access checks.

### 6.4 Enrolment & Groups

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/enrolments` | List enrolments within permitted scope |
| POST | `/enrolments` | Create an enrolment |
| GET | `/enrolments/{enrolment_id}` | Retrieve an enrolment |
| POST | `/enrolments/{enrolment_id}/suspend` | Suspend an enrolment |
| POST | `/enrolments/{enrolment_id}/reinstate` | Reinstate an eligible suspended enrolment |
| POST | `/enrolments/{enrolment_id}/archive` | Archive an enrolment |
| POST | `/enrolments/{enrolment_id}/complete` | Mark an enrolment completed |
| POST | `/enrolments/{enrolment_id}/remove` | Remove the course association and revoke access |
| GET | `/enrolments/{enrolment_id}/history` | Retrieve authorised status history |
| GET | `/groups` | List groups within permitted scope |
| POST | `/groups` | Create a group |
| GET | `/groups/{group_id}` | Retrieve group details |
| PATCH | `/groups/{group_id}` | Update permitted group details |
| GET | `/groups/{group_id}/members` | List authorised group members |
| POST | `/groups/{group_id}/members` | Add an eligible enrolment to a group |
| POST | `/groups/{group_id}/transfers` | Execute a controlled group transfer |
| GET | `/groups/{group_id}/transfers` | View permitted transfer history |

The server validates the transition from the current state, the actor's authority, course/group compatibility and any required reason. A Removed enrolment must not regain access through stale group membership or a cached frontend state. The transfer operation must be atomic and concurrency-safe.

### 6.5 Learning Content

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/courses/{course_id}/units` | List visible learning units |
| POST | `/courses/{course_id}/units` | Create a learning unit |
| GET | `/units/{unit_id}` | Retrieve an authorised unit |
| PATCH | `/units/{unit_id}` | Update permitted unit fields |
| POST | `/units/{unit_id}/lessons` | Create a lesson |
| GET | `/lessons/{lesson_id}` | Retrieve an authorised lesson |
| PATCH | `/lessons/{lesson_id}` | Update permitted lesson fields |
| POST | `/lessons/{lesson_id}/publish` | Publish a lesson |
| POST | `/lessons/{lesson_id}/resources` | Attach a validated resource reference |
| GET | `/resources/{resource_id}` | Retrieve resource metadata after authorisation |
| POST | `/resources/{resource_id}/versions` | Create a new resource version through an approved workflow |

Every content request must verify the user's current course access. A resource identifier alone is never proof of permission.

### 6.6 File handling

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/files/upload-requests` | Authorise and initiate an upload |
| POST | `/files/{file_id}/upload-complete` | Confirm upload and initiate verification/scanning |
| GET | `/files/{file_id}` | Retrieve authorised file metadata/status |
| POST | `/files/{file_id}/download` | Authorise a download or issue a short-lived download capability |
| POST | `/files/{file_id}/cancel` | Cancel an incomplete upload where supported |

The backend validates file category, size, type, ownership and parent-resource permissions. Large uploads may use short-lived presigned URLs. A file must remain quarantined or unavailable until required verification and malware scanning succeed. Download authorisation must be checked at the time access is requested.

### 6.7 Assessment

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/courses/{course_id}/assessments` | List assessments visible to the user |
| POST | `/courses/{course_id}/assessments` | Create an assessment |
| GET | `/assessments/{assessment_id}` | Retrieve an authorised assessment representation |
| PATCH | `/assessments/{assessment_id}` | Update permitted assessment configuration |
| POST | `/assessments/{assessment_id}/publish` | Publish an assessment |
| POST | `/assessments/{assessment_id}/close` | Close an assessment through a validated action |
| POST | `/assessments/{assessment_id}/questions` | Add a question |
| PATCH | `/assessments/{assessment_id}/questions/{question_id}` | Update a permitted question before relevant lock/publication rules apply |
| GET | `/assessments/{assessment_id}/availability` | Check the current user's assessment availability |

Assessment configuration and answer keys must not be exposed to unauthorised learners. The API must enforce availability, attempt limits and other approved assessment rules on the server.

### 6.8 Submissions & Grading

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/assessments/{assessment_id}/attempts` | Start an eligible assessment attempt |
| GET | `/attempts/{attempt_id}` | Retrieve the current user's permitted attempt state |
| PATCH | `/attempts/{attempt_id}/responses/{question_id}` | Save or update a response while the attempt permits it |
| POST | `/attempts/{attempt_id}/submit` | Submit an attempt |
| GET | `/submissions` | List submissions within permitted scope |
| POST | `/submissions` | Create a submission for an approved task |
| GET | `/submissions/{submission_id}` | Retrieve an authorised submission |
| POST | `/submissions/{submission_id}/grade` | Record a grade through the grading workflow |
| PATCH | `/grades/{grade_id}` | Amend a grade only where the workflow permits; preserve history |
| POST | `/grades/{grade_id}/release` | Release a grade to the permitted learner audience |
| POST | `/submissions/{submission_id}/feedback` | Add feedback |
| GET | `/submissions/{submission_id}/history` | View authorised submission/grading history |

Submission acceptance is a critical operation. The server validates identity, enrolment, assessment availability, attempt state, deadline and other applicable rules before committing. The API must not return a successful submission response until the authoritative transaction commits. Autosave and retry behaviour must be designed to prevent duplicate attempts or lost accepted responses.

Historical grades and feedback changes must remain traceable. Exact marking, weighting, pass-threshold and late-penalty rules depend on Academy-approved assessment policy and must not be invented by the API.

### 6.9 Learning Progress

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/progress/me` | Retrieve the current learner's progress |
| GET | `/students/{student_id}/progress` | Retrieve progress within authorised staff scope |
| POST | `/lessons/{lesson_id}/progress` | Record a permitted progress event |
| GET | `/courses/{course_id}/progress-summary` | Retrieve an authorised course progress summary |

Progress is a derived learning view. It must not override authoritative enrolment, attendance, assessment or grade records.

### 6.10 Attendance

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/attendance/sessions` | List sessions within permitted scope |
| POST | `/attendance/sessions` | Create an attendance session |
| GET | `/attendance/sessions/{session_id}` | Retrieve session details |
| POST | `/attendance/sessions/{session_id}/records` | Record attendance for eligible learners |
| PATCH | `/attendance/records/{record_id}` | Correct an attendance record where authorised |
| GET | `/attendance/sessions/{session_id}/records` | List permitted attendance records |
| GET | `/students/{student_id}/attendance` | Retrieve attendance within authorised scope |

Attendance states and session types must follow approved Academy policy. Login or video playback must not be treated as proof of attendance.

### 6.11 Announcements

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/announcements` | List announcements visible to the current user |
| POST | `/announcements` | Create an announcement |
| GET | `/announcements/{announcement_id}` | Retrieve an authorised announcement |
| PATCH | `/announcements/{announcement_id}` | Update permitted announcement content |
| POST | `/announcements/{announcement_id}/publish` | Publish to a validated audience |
| POST | `/announcements/{announcement_id}/withdraw` | Withdraw an announcement where permitted |
| POST | `/announcements/{announcement_id}/read` | Record read state where supported |

Publishing an announcement does not grant access to its target course or group. The recipient audience must be checked against current membership and permissions.

### 6.12 Notifications

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/notifications` | List the current user's notifications |
| GET | `/notifications/{notification_id}` | Retrieve an owned notification |
| POST | `/notifications/{notification_id}/read` | Mark an owned notification as read |
| POST | `/notifications/read-all` | Mark eligible notifications as read |
| GET | `/notification-preferences` | Retrieve current user's preferences |
| PATCH | `/notification-preferences` | Update permitted notification preferences |

Notification delivery is asynchronous. A successful primary business operation must not be reported as failed solely because a secondary notification delivery fails. Delivery status and retries are managed internally; ordinary users must not invoke privileged outbox replay operations.

### 6.13 Reporting & Analytics

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/reports` | List reports available to the current user |
| GET | `/reports/{report_id}` | Retrieve an authorised report definition |
| POST | `/reports/{report_id}/runs` | Request a report run |
| GET | `/report-runs/{run_id}` | Retrieve report run status/result metadata |
| POST | `/report-runs/{run_id}/download` | Authorise report export/download |

Report generation may be asynchronous. Every report query and export must enforce the same student, course, group and role restrictions as the underlying data. Exports must be audited where required and protected from public access.

### 6.14 Administration, support and audit

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/admin/settings` | Retrieve Academy settings within permission scope |
| PATCH | `/admin/settings` | Update permitted settings with audit |
| GET | `/admin/incidents` | List incidents within authorised scope |
| POST | `/admin/incidents` | Create an incident/support record |
| GET | `/admin/incidents/{incident_id}` | Retrieve an incident |
| PATCH | `/admin/incidents/{incident_id}` | Update permitted incident fields |
| POST | `/admin/incidents/{incident_id}/close` | Close an incident with required authority |
| GET | `/admin/recovery-actions` | Inspect recovery actions where permitted |
| POST | `/admin/recovery-actions` | Request a controlled high-impact recovery action |
| POST | `/admin/recovery-actions/{action_id}/review` | Review/approve a recovery action where required |
| GET | `/audit/events` | Search audit events within the viewer's authority |
| GET | `/audit/events/{event_id}` | Retrieve an authorised audit event |
| GET | `/audit/access-events` | Review audit-information access events where permitted |

Audit access requires a dedicated permission and must itself be logged. Administrative recovery endpoints must enforce the approved requester/reviewer rules, justification, audit and escalation controls. Do not expose generic endpoints that allow clients to edit or delete audit records.

Support request and incident details must not expose sensitive operational data to users who lack the required permissions.

## 7. Authorization model

### 7.1 Hybrid RBAC and contextual authorization

Every protected endpoint requires a server-side authorization decision. The decision combines:

- The authenticated account.
- The active role and assigned permissions.
- The relevant Academy/institution boundary.
- Course and group assignment.
- Student enrolment state.
- Resource ownership and audience.
- Workflow state and operation sensitivity.

A role alone does not grant unrestricted access to every resource. For example, a teacher's access to learner records is limited by their authorised teaching scope and the relevant requirements.

### 7.2 Authorization enforcement

- Apply authentication and authorization in backend dependencies/application services.
- Enforce resource-level checks after loading the authoritative resource.
- Validate access again for sensitive state transitions and downloads.
- Do not trust user IDs, role IDs, Academy IDs or ownership values supplied by the browser.
- Fail closed if the authorization service cannot provide a required decision.
- Return a consistent denial response without revealing whether an inaccessible resource exists where that distinction could expose information.

### 7.3 Permission naming

Permission identifiers should use a consistent action-resource convention, for example:

- `student.read`
- `student.update`
- `course.create`
- `course.publish`
- `enrolment.create`
- `enrolment.remove`
- `assessment.publish`
- `submission.grade`
- `attendance.correct`
- `report.export`
- `audit.read`
- `admin.settings.update`

These are naming examples, not a complete or approved permission catalogue. The authoritative permission catalogue must be derived from the approved role and functional requirements and maintained centrally.

## 8. Request conventions

### 8.1 Content types

- JSON request bodies use `Content-Type: application/json`.
- JSON responses use `application/json`.
- File uploads use the approved multipart or presigned-upload flow.
- Unsupported media types return `415 Unsupported Media Type`.
- Malformed JSON returns a validation error.

### 8.2 Identifiers

Resource identifiers are opaque API identifiers. The client must not infer business meaning from their structure. The initial design direction is UUID identifiers.

### 8.3 Timestamps and dates

- Timestamps use ISO 8601/RFC 3339 representations with an explicit UTC offset, normally `Z`.
- Date-only fields use `YYYY-MM-DD`.
- The API must distinguish an instant from a calendar date.
- The server is authoritative for time-sensitive deadlines and availability checks.

### 8.4 Pagination

Collection endpoints that may return large result sets must be paginated.

The initial convention is:

```text
GET /api/v1/students?page=1&page_size=25
```

Proposed response metadata:

- `items`: returned records.
- `page`: current page.
- `page_size`: requested/effective page size.
- `total_items`: total matching count where practical.
- `total_pages`: number of pages where practical.

The server enforces a maximum page size. The exact maximum and whether cursor pagination is required for high-volume event/history endpoints will be finalised after query and performance testing.

### 8.5 Filtering and sorting

Use documented query parameters with allow-listed fields, for example:

```text
GET /api/v1/enrolments?status=active&course_id={course_id}
GET /api/v1/announcements?published=true
GET /api/v1/audit/events?actor_id={user_id}&from={timestamp}
```

- Reject unsupported filter and sort fields.
- Validate filter values and date ranges.
- Enforce authorization before returning filtered records.
- Never accept raw SQL, ORM expressions or arbitrary field names from clients.

### 8.6 Request size and rate limits

- Apply request-body size limits appropriate to each endpoint.
- Apply stricter limits to login, password recovery, invitation acceptance, MFA and other abuse-sensitive endpoints.
- Apply general and resource-specific rate limits.
- Shared rate-limit state is required if multiple API instances are deployed.
- Return rate-limit metadata where useful and a `429` response when a limit is exceeded.
- Limits must be configured to reduce abuse without enabling trivial denial of service against legitimate accounts.

## 9. Response conventions

### 9.1 Successful responses

A successful single-resource response uses a consistent envelope:

```json
{
  "data": {
    "id": "resource-identifier",
    "type": "example"
  },
  "meta": {
    "request_id": "request-correlation-id"
  }
}
```

A successful collection response:

```json
{
  "data": [],
  "meta": {
    "request_id": "request-correlation-id",
    "pagination": {
      "page": 1,
      "page_size": 25,
      "total_items": 0,
      "total_pages": 0
    }
  }
}
```

These are illustrative contract examples. The final Pydantic response models will define the exact fields for each endpoint.

### 9.2 HTTP status codes

| Status | Meaning | Typical use |
|---:|---|---|
| 200 | OK | Successful retrieval or update with response body |
| 201 | Created | Resource successfully created |
| 202 | Accepted | Durable asynchronous work accepted for processing |
| 204 | No Content | Successful operation with no response body |
| 400 | Bad Request | Malformed or invalid operation outside field validation |
| 401 | Unauthorized | Missing, invalid or expired authentication |
| 403 | Forbidden | Authenticated actor lacks permission |
| 404 | Not Found | Resource absent or intentionally concealed |
| 409 | Conflict | State conflict, duplicate or concurrency conflict |
| 413 | Content Too Large | Request/upload exceeds configured limit |
| 415 | Unsupported Media Type | Unsupported request content type |
| 422 | Unprocessable Content | Request field or semantic validation failure |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |
| 503 | Service Unavailable | Required dependency or service unavailable |

Use status codes consistently. Do not return HTTP 200 for a failed business operation.

### 9.3 Error response

Errors use a consistent structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request could not be processed.",
    "details": [
      {
        "field": "example_field",
        "code": "invalid_value",
        "message": "The supplied value is not valid."
      }
    ]
  },
  "meta": {
    "request_id": "request-correlation-id"
  }
}
```

Rules:

- Error messages must be safe for the intended audience.
- Do not expose stack traces, SQL, internal paths, secrets or sensitive records.
- Validation details may identify invalid fields without disclosing protected values.
- Authentication errors must not reveal whether a particular email address has an account.
- Internal logs may retain diagnostic context under appropriate access controls, but must not contain passwords, tokens or unnecessary personal data.

## 10. Idempotency and concurrency

### 10.1 Idempotency

For operations where client retries could create duplicate effects, support an idempotency key or another explicit deduplication strategy. Candidate operations include:

- Creating enrolments through import or retryable workflows.
- Starting assessment attempts.
- Submitting assessment attempts.
- Creating submissions.
- Recording important grading actions where retries are possible.
- Initiating file-upload completion.
- Requesting durable report jobs.

The server stores the key, actor/scope, operation identity, outcome reference and expiry according to a defined policy. Reuse of a key with a materially different request must be rejected. Exact key format, retention and endpoint coverage are implementation decisions.

Idempotency does not replace database constraints or transaction safety.

### 10.2 Concurrency

- Use database constraints and transactions as the final integrity boundary.
- Use optimistic concurrency/version values for suitable edit operations.
- Use locking for critical enrolment/group-transfer and other operations where concurrent updates could violate business rules.
- Return `409 Conflict` for a detected state/version conflict.
- Never silently overwrite a concurrent change to a critical academic record.

## 11. Asynchronous operations

Operations that take significant time may return `202 Accepted` with a job or operation identifier and a status URL.

Example:

```json
{
  "data": {
    "operation_id": "operation-identifier",
    "status": "queued",
    "status_url": "/api/v1/report-runs/operation-identifier"
  },
  "meta": {
    "request_id": "request-correlation-id"
  }
}
```

The backend persists durable work and processes it through the Python worker. The API must distinguish queued, running, succeeded, failed and cancelled states where applicable. A queued response means the work was durably accepted, not that the task has completed.

Retries and deliberate replays are distinct. High-impact recovery is permission-controlled, justified and audited.

## 12. File API security

- Authorise the parent resource before allowing upload or download.
- Enforce category-specific file type and size limits.
- Treat client-provided filenames and media types as untrusted.
- Verify actual content and integrity on the server or trusted processing service.
- Quarantine files until required malware scanning succeeds.
- Fail closed if required scanning is unavailable.
- Use short-lived upload/download capabilities where presigned URLs are used.
- Treat signed URLs as temporary bearer capabilities; do not log or expose them unnecessarily.
- Recheck current permissions before issuing a download capability.
- Prevent public bucket/object access by default.
- Keep object keys opaque and avoid embedding personal information in them.

## 13. CORS, CSRF and browser security

The frontend and API are intended to use separate subdomains. Production browser security must be validated as a complete configuration.

- Allow only explicitly configured frontend origins through CORS.
- Do not use wildcard origins with credentialed requests.
- Allow only required HTTP methods and headers.
- Use credentials only where required by the session-cookie design.
- Protect state-changing cookie-authenticated requests with CSRF tokens and origin checks as appropriate.
- Use Secure and HTTP-only cookies with a tested SameSite policy.
- Enforce HTTPS and appropriate security headers.
- Do not place session credentials in query parameters or browser-accessible persistent storage.
- Test login, logout, session expiry, CSRF rejection and cross-origin behaviour in supported browsers.

Exact allowed origins and cookie attributes belong in environment-specific configuration, not public hard-coded examples.

## 14. Audit and observability

Significant API actions must create audit records through the owning module/application service. Audit events should capture:

- Actor and active role, where available.
- Action and target resource.
- Timestamp and outcome.
- Relevant scope and correlation/request identifier.
- Reason or approval reference where required.

Do not store passwords, raw tokens, MFA secrets or unnecessary sensitive payloads in audit events.

Every request should have a correlation/request ID that is propagated to logs and relevant background work. Logs, metrics and traces must avoid unnecessary personal or academic information. Access to audit search endpoints is separately permission-controlled and itself audited.

## 15. OpenAPI and API documentation

FastAPI generates OpenAPI documentation from route definitions and Pydantic models.

- In development and testing, interactive API documentation and the OpenAPI schema may be enabled.
- In production, interactive documentation and schema endpoints are disabled or access-restricted according to the approved deployment/security configuration.
- API documentation must describe authentication, permissions, request schemas, response schemas, status codes, rate limits and idempotency behaviour.
- Generated OpenAPI output must be reviewed for accidental disclosure of internal-only endpoints or sensitive schema details.
- The committed API contract or generated specification must be kept aligned with the implemented routes.

## 16. Testing strategy

API verification must include:

1. Authentication success, failure, MFA and session revocation.
2. Authorization for every role and relevant contextual scope.
3. Cross-student, cross-group and cross-course access denial.
4. Enrolment lifecycle transitions and removed-access revocation.
5. Request validation, response schemas and standard errors.
6. Pagination, filtering, sorting and maximum page sizes.
7. Rate limiting and abuse-sensitive workflows.
8. CSRF, CORS, cookie and HTTPS behaviour.
9. Idempotency under duplicate/retried requests.
10. Concurrent enrolment and group-transfer operations.
11. Assessment availability, attempt handling, autosave and submission acceptance.
12. Grade release, amendment history and feedback permissions.
13. File upload validation, quarantine, scanning and authorised downloads.
14. Durable job acceptance, retries and failure handling.
15. Audit creation and audit-access logging.
16. API compatibility and OpenAPI contract checks.

Tests must use synthetic data in development/test environments. Each test should trace to one or more SRS requirements and record the build, environment, result and evidence.

## 17. Requirements and use-case traceability

The endpoint catalogue is organised around the approved modules and use-case families. During detailed API specification and implementation, every endpoint must be mapped to:

- One or more SRS functional requirements.
- The relevant approved use case(s) and user story/stories.
- The owning module and data entities.
- The required permission and contextual access rule.
- Positive, negative and boundary test cases.
- Audit requirements, where applicable.

No endpoint should be introduced solely because it is convenient for the frontend if it creates a capability outside the approved scope. Conversely, every approved MVP workflow must have a supported API path before it can be considered implemented.

## 18. Open design and validation register

| ID | Item | Required validation |
|---|---|---|
| API-01 | Cookie scope and cross-subdomain sessions | Test secure session behaviour for Astro frontend and FastAPI API origins |
| API-02 | CORS and CSRF | Define exact production origins, credentials policy, CSRF mechanism and browser tests |
| API-03 | Endpoint permissions | Complete endpoint-to-permission matrix from approved roles and requirements |
| API-04 | Request/response schemas | Define Pydantic models and field-level constraints for each implemented endpoint |
| API-05 | Pagination | Confirm maximum page size and whether cursor pagination is needed for high-volume endpoints |
| API-06 | Idempotency | Select key format, storage, expiry and endpoint coverage |
| API-07 | Rate limiting | Define limits and shared-state implementation; test abuse and legitimate traffic |
| API-08 | Error contract | Implement and test standard error mapping, including FastAPI validation errors |
| API-09 | API version lifecycle | Define deprecation and compatibility policy before external integrations |
| API-10 | OpenAPI exposure | Validate development/test access and production restriction |
| API-11 | File transfer | Validate presigned upload/download flow, scanning, quarantine and permission rechecks |
| API-12 | API performance | Load-test representative endpoints against approved concurrency and latency targets |
| API-13 | Audit coverage | Complete endpoint-to-audit-event matrix for significant operations |
| API-14 | SRS traceability | Map all implemented routes to FRs, use cases, stories and test cases |

## 19. Approval and change control

This document records the initial API design direction under the Project Owner's previously stated blanket approval of the Phase 3 architecture direction. It does not mean that every endpoint, request/response field, permission mapping, browser security setting or implementation detail has been technically verified.

Material API changes must be assessed against the approved SRS, system architecture and database design. Breaking changes require versioning and a documented migration plan. Endpoint additions must remain within the approved MVP unless the Project Owner approves a scope change.

---

## Appendix A — Example request and response

The following is illustrative only. It demonstrates the response envelope and does not define the final enrolment payload.

Request:

```http
POST /api/v1/enrolments
Content-Type: application/json
Idempotency-Key: example-client-generated-key
```

Illustrative body:

```json
{
  "student_id": "student-identifier",
  "course_id": "course-identifier"
}
```

Illustrative successful response:

```json
{
  "data": {
    "id": "enrolment-identifier",
    "status": "active"
  },
  "meta": {
    "request_id": "request-correlation-id"
  }
}
```

The real endpoint must derive the acting user from the authenticated session, validate authority and eligibility, enforce uniqueness and transaction rules, and create required history/audit/outbox records before returning success.

## Appendix B — Related project documents

- [Software Requirements Specification](../02-requirements/software-requirements-specification.md)
- [System Architecture](./system-architecture.md)
- [Database Design](./database-design.md)
