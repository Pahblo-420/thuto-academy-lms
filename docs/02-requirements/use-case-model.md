# Thuto Academy LMS — Use Case Model

## Document Information

- **Project:** Thuto Academy of Excellence Learning Management System (LMS)
- **Document:** Use Case Model
- **Document path:** `docs/02-requirements/use-case-model.md`
- **Version:** 1.0
- **Status:** Approved by Project Owner
- **Date:** 15 December 2026
- **Source documents:**
  - `requirements-discovery.md`
  - `functional-requirements.md`
  - `non-functional-requirements.md`
  - `user-stories.md`

> This document models the externally observable interactions between users or external systems and the Thuto Academy LMS. It is a requirements-analysis artefact. It does not prescribe the software architecture, database design, technology stack, user-interface layout or implementation approach. The approved functional and non-functional requirements remain authoritative where this model is less detailed.

## 1. Purpose

The purpose of this Use Case Model is to describe how each permitted actor interacts with the LMS to achieve a meaningful goal. It provides:

- A defined system boundary and actor model.
- A catalogue of system use cases.
- A high-level UML Use Case Diagram.
- Detailed use-case specifications with preconditions, triggers, success flows, alternatives, exceptions and postconditions.
- Traceability to the approved functional requirements (FR-001–FR-101).
- A basis for reviewing completeness and preparing the Software Requirements Specification (SRS).

A use case describes an outcome achieved through interaction with the system. It is not a screen, button, database table, internal service or individual implementation task.

## 2. System Scope and Boundary

### 2.1 System under consideration

The system is the **Thuto Academy of Excellence LMS**, a responsive web-based platform for supplementary teaching and learning for Grades 10 and 11 Mathematics and Physical Sciences.

Within the MVP boundary, the LMS supports:

- User accounts, authentication, role-based access and institutional boundaries.
- Student and teacher records.
- Courses, subjects, academic years, terms, groups, enrolments and teacher assignment.
- Modules, lessons, learning resources and embedded YouTube videos.
- Assignments, quizzes, question banks, submissions, attempts, grading and feedback.
- Extensions, resubmissions, appeals and authorised grade corrections.
- Learning progress, goals, interventions and analytics.
- Teacher-created learning sessions and attendance.
- Announcements and in-platform/email notifications.
- Reports, controlled data imports and exports.
- Audit history, technical support and administrative settings.

### 2.2 Outside the system boundary

The following are not MVP capabilities and must not be shown as supported LMS use cases:

- Official school promotion, retention or grade-progression decisions.
- Parent/guardian accounts or a parent/guardian portal.
- Native Android or iOS applications.
- Built-in live video conferencing.
- AI tutoring.
- Public student or administrator self-registration.
- Self-service registration of additional institutions or full multi-tenant subscription administration.
- Complex subscriptions and billing.
- Full offline course access or advanced offline synchronisation.
- Central Academy timetable management.
- Automated teacher rotation or preference-based teacher allocation.
- WhatsApp notifications.
- Direct student-to-teacher messaging.
- Automated certificate generation or verification.

An authorised staff member may share an approved report with a verified parent or guardian through an Academy-approved channel, subject to the applicable policy. This does not create a parent/guardian LMS account or portal.

### 2.3 System boundary rule

An actor is outside the LMS boundary and interacts with it to achieve a goal or provide/receive a service. Internal components, databases, background jobs and implementation services are not actors in this requirements-level model.

## 3. Actors

An actor represents a role or external system that interacts with the LMS. A person may hold more than one role on a single account. When that happens, the person selects an active role; the LMS must still enforce permissions on every protected action.

| Actor ID | Actor | Type | Description and permitted interaction |
|---|---|---|---|
| ACT-01 | Student | Primary human actor | Accesses currently permitted courses, lessons and resources; completes assessments; views own results, progress and attendance; requests extensions or result reviews; submits technical support requests. |
| ACT-02 | Teacher | Primary human actor | Manages learning content and assessments for currently assigned groups; grades work; provides feedback; manages learning sessions and attendance; monitors authorised student progress and support. |
| ACT-03 | Academy Administrator | Primary human actor | Administers users, courses, groups, enrolments, academic operations, reports, announcements and Academy-level settings within the assigned institution. |
| ACT-04 | Platform Administrator | Primary human actor | Manages platform-level configuration, institution provisioning, Academy Administrator accounts, platform security and operational incidents. Platform status does not automatically grant unrestricted access to student academic records. |
| ACT-05 | Email Delivery Service | Supporting external system | Delivers account activation, password-recovery, security and configured learning notifications to verified email addresses. The specific provider is not selected by this model. |
| ACT-06 | YouTube Video Service | Supporting external system | Delivers video playback when a learner opens an embedded YouTube lesson. The LMS does not own or control the external video service. |

### 3.1 Actor notes

1. The four human actors are the initial user categories defined in requirements discovery.
2. Academy Administrator permissions are institution-scoped.
3. Teacher permissions are limited to assigned groups unless additional access is separately authorised.
4. Student access is limited to the student's own permitted records and current enrolments.
5. Platform Administrators manage platform operations; they do not receive automatic unrestricted access to institutional academic records.
6. Email Delivery Service is an abstract external dependency. The email provider and integration method remain implementation decisions.
7. YouTube is included as an external service because the MVP uses embedded YouTube video delivery. The LMS must not assume that an external video is always available.
8. A parent or guardian is not an LMS actor because no parent/guardian account or portal is included in the MVP.

## 4. Use Case Modelling Conventions

This model uses UML use-case notation:

- **Actor:** a role or external system outside the LMS boundary.
- **Use case:** an oval describing a goal or service the LMS provides.
- **System boundary:** a rectangle containing the LMS use cases.
- **Association:** a solid line between an actor and a use case with which it interacts.
- **«include»:** a mandatory reused behaviour invoked as part of another use case.
- **«extend»:** optional or conditional behaviour that extends a base use case at a defined extension point.
- **Generalisation:** a specialised actor or use case inherits the behaviour of a more general one. No actor generalisation is required for the current model because the four human roles have materially different permissions and responsibilities.

Use-case names are written as verb–object phrases. Use-case IDs (UC-001 and onward) are stable identifiers and should not be silently reused if a use case is retired.

### 4.1 Authentication and authorisation distinction

Authentication establishes who the user is. Authorisation determines whether that authenticated user may perform a requested action on a particular resource.

A user being signed in does not imply permission to access every course, group, report or administrative function. Server-side permission checks and institutional/academic data isolation apply to all protected use cases.

## 5. Use Case Catalogue

The catalogue groups the use cases by functional area. A use case may cover more than one related functional requirement; the traceability matrix identifies the mapping.

### 5.1 Accounts, identity and access

| Use Case ID | Use case | Primary actor(s) | Goal |
|---|---|---|---|
| UC-001 | Create student account | Academy Administrator | Register a student account for Academy use. |
| UC-002 | Create teacher account | Academy Administrator | Register a teacher account. |
| UC-003 | Provision administrator account | Platform Administrator; authorised initial setup | Provision an Academy Administrator account through a controlled process. |
| UC-004 | Maintain user profile | Student; Teacher; Academy Administrator | View or update profile information within role permissions. |
| UC-005 | Activate account | Student; Teacher; Academy Administrator; Email Delivery Service | Complete secure account activation. |
| UC-006 | Authenticate user | Student; Teacher; Academy Administrator; Platform Administrator | Sign in to the LMS. |
| UC-007 | Recover account access | Student; Teacher; Academy Administrator; Platform Administrator; Email Delivery Service | Reset a password or complete authorised account recovery. |
| UC-008 | Manage user account status | Academy Administrator; Platform Administrator | Deactivate or reactivate an account within authority. |
| UC-009 | Manage active roles and sessions | Multi-role user; all signed-in users | Select/switch an assigned active role and manage permitted sessions. |
| UC-010 | Review security event notification | Student; Teacher; Academy Administrator; Platform Administrator; Email Delivery Service | Receive relevant account/security notifications. |

### 5.2 Student, course and enrolment administration

| Use Case ID | Use case | Primary actor(s) | Goal |
|---|---|---|---|
| UC-011 | View student information | Academy Administrator; authorised Teacher; Student | View student directory or individual academic information within permissions. |
| UC-012 | Maintain academic placement | Academy Administrator | Record the current Academy academic placement without making official school progression decisions. |
| UC-013 | Manage courses and academic structure | Academy Administrator | Maintain courses, subjects, grade levels, academic years, terms and course versions. |
| UC-014 | Manage course groups and teacher assignment | Academy Administrator | Create groups, assign a teacher and replace a teacher while preserving history. |
| UC-015 | Enrol student and assign group | Academy Administrator | Enrol a student in a course and place the student in a group. |
| UC-016 | Transfer student between groups | Academy Administrator | Move a student to another group while preserving historical records. |
| UC-017 | Manage enrolment lifecycle | Academy Administrator | Activate, archive, suspend, reactivate, complete, reopen or remove an enrolment according to the defined rules. |
| UC-018 | View own courses and enrolment history | Student | View currently accessible courses and permitted historical enrolment information. |

### 5.3 Learning content

| Use Case ID | Use case | Primary actor(s) | Goal |
|---|---|---|---|
| UC-019 | Manage modules, lessons and resources | Teacher; Academy Administrator | Create, update, organise and publish authorised learning content. |
| UC-020 | Schedule lesson availability | Teacher; Academy Administrator | Configure lesson publication and availability. |
| UC-021 | Access lesson and learning resources | Student; YouTube Video Service | View published content and play embedded video where available. |
| UC-022 | Record lesson completion | Student | Mark an available lesson as completed and view learning progress. |

### 5.4 Assessments, submissions and grading

| Use Case ID | Use case | Primary actor(s) | Goal |
|---|---|---|---|
| UC-023 | Create and manage assessments | Teacher; Academy Administrator | Create assignments, quizzes, questions and assessment versions. |
| UC-024 | Share and reuse assessment content | Teacher; Academy Administrator | Share authorised questions/quizzes and reuse a shared version or independent copy. |
| UC-025 | Configure assessment rules | Teacher; Academy Administrator | Configure availability, deadlines, attempts, time limits, late work, release and randomisation rules. |
| UC-026 | Submit assignment | Student | Submit assignment work and permitted attachments. |
| UC-027 | Manage assignment submission | Student; Teacher; Academy Administrator | Resubmit, identify late work, request/review extensions and manage eligible submission changes. |
| UC-028 | Attempt quiz | Student | Start, answer, save, resume and submit an eligible quiz attempt. |
| UC-029 | Grade assessment | Teacher; Academy Administrator | Automatically grade objective questions and manually grade written responses. |
| UC-030 | Review and correct assessment result | Student; Teacher; Academy Administrator | Request/review an appeal or perform an authorised grade correction. |
| UC-031 | Release results and feedback | Teacher; Academy Administrator; Student | Release marks and private feedback and allow the student to view them. |
| UC-032 | Calculate assessment and course results | LMS (system behaviour initiated by assessment activity) | Calculate totals and course results under configured rules. This is system behaviour, not a human actor. |

### 5.5 Progress, support, attendance and communication

| Use Case ID | Use case | Primary actor(s) | Goal |
|---|---|---|---|
| UC-033 | Monitor learning progress and analytics | Student; Teacher; Academy Administrator | View permitted progress, performance and learning analytics. |
| UC-034 | Manage learning goals and interventions | Teacher; Academy Administrator; Student | Set goals, record support interventions and review outcomes. |
| UC-035 | Manage learning sessions and attendance | Teacher; Academy Administrator; Student | Create sessions, record/correct attendance and view permitted records. |
| UC-036 | Publish and view announcements | Teacher; Academy Administrator; Student | Publish group/Academy announcements and view announcements addressed to the user. |
| UC-037 | Manage notifications | Student; Teacher; Academy Administrator; Email Delivery Service | Deliver in-platform/email notifications and manage permitted preferences. |
| UC-038 | Share authorised report externally | Academy Administrator; authorised Teacher | Share an approved report with a verified parent/guardian using an approved channel, where policy permits. This is not a parent portal use case. |

### 5.6 Reporting, imports, audit and operations

| Use Case ID | Use case | Primary actor(s) | Goal |
|---|---|---|---|
| UC-039 | View and export academic reports | Student; Teacher; Academy Administrator | View permitted individual/group/subject reports and export authorised data. |
| UC-040 | Import administrative data | Academy Administrator | Import validated student, teacher, group and enrolment records through supported CSV processes. |
| UC-041 | Review audit history | Academy Administrator; Platform Administrator | Review audit events within the actor's authority. |
| UC-042 | Submit technical support request | Student; Teacher | Report a technical problem and view the request status. |
| UC-043 | Manage support incidents | Academy Administrator; Platform Administrator | Track, assign, classify and resolve support requests and incidents. |
| UC-044 | Manage Academy settings | Academy Administrator | Manage permitted institution-level settings. |
| UC-045 | Manage platform settings | Platform Administrator | Manage platform-level configuration, security and institution provisioning. |

## 6. UML Use Case Diagram

The following PlantUML source describes the high-level use-case diagram. It is text-based UML source, not a screenshot. It can be rendered by a PlantUML-compatible renderer. If the diagram is recreated in diagrams.net (draw.io), preserve the actor names, system boundary, use-case labels and relationships.

The diagram intentionally shows the main user goals rather than every detailed step. The catalogue and specifications remain the authoritative detailed model.

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam actorStyle awesome

actor Student as Student
actor Teacher as Teacher
actor "Academy Administrator" as AcademyAdmin
actor "Platform Administrator" as PlatformAdmin
actor "Email Delivery Service" as Email
actor "YouTube Video Service" as YouTube

rectangle "Thuto Academy of Excellence LMS" {
  package "Accounts and Access" {
    usecase "Create student account" as UC01
    usecase "Create teacher account" as UC02
    usecase "Provision administrator account" as UC03
    usecase "Activate account" as UC04
    usecase "Authenticate user" as UC05
    usecase "Recover account access" as UC06
    usecase "Manage profile and account status" as UC07
    usecase "Manage active roles and sessions" as UC08
  }

  package "Academic Administration" {
    usecase "Manage student information" as UC09
    usecase "Maintain academic placement" as UC10
    usecase "Manage courses and academic structure" as UC11
    usecase "Manage groups and teacher assignment" as UC12
    usecase "Enrol student and assign group" as UC13
    usecase "Transfer student between groups" as UC14
    usecase "Manage enrolment lifecycle" as UC15
    usecase "View own courses and history" as UC16
  }

  package "Learning and Assessment" {
    usecase "Manage modules, lessons and resources" as UC17
    usecase "Access lesson and resources" as UC18
    usecase "Record lesson completion" as UC19
    usecase "Create and manage assessments" as UC20
    usecase "Share and reuse assessment content" as UC21
    usecase "Configure assessment rules" as UC22
    usecase "Submit assignment" as UC23
    usecase "Manage assignment submissions" as UC24
    usecase "Attempt quiz" as UC25
    usecase "Grade assessment" as UC26
    usecase "Review or correct result" as UC27
    usecase "Release results and feedback" as UC28
  }

  package "Learning Support and Operations" {
    usecase "Monitor progress and analytics" as UC29
    usecase "Manage goals and interventions" as UC30
    usecase "Manage sessions and attendance" as UC31
    usecase "Publish and view announcements" as UC32
    usecase "Manage notifications" as UC33
    usecase "View and export reports" as UC34
    usecase "Import administrative data" as UC35
    usecase "Review audit history" as UC36
    usecase "Submit support request" as UC37
    usecase "Manage support incidents" as UC38
    usecase "Manage Academy settings" as UC39
    usecase "Manage platform settings" as UC40
    usecase "Share authorised report externally" as UC41
  }
}

AcademyAdmin -- UC01
AcademyAdmin -- UC02
PlatformAdmin -- UC03
Student -- UC04
Teacher -- UC04
AcademyAdmin -- UC04
PlatformAdmin -- UC04
Student -- UC05
Teacher -- UC05
AcademyAdmin -- UC05
PlatformAdmin -- UC05
Student -- UC06
Teacher -- UC06
AcademyAdmin -- UC06
PlatformAdmin -- UC06
Student -- UC07
Teacher -- UC07
AcademyAdmin -- UC07
PlatformAdmin -- UC07
Student -- UC08
Teacher -- UC08
AcademyAdmin -- UC08
PlatformAdmin -- UC08

AcademyAdmin -- UC09
Teacher -- UC09
Student -- UC09
AcademyAdmin -- UC10
AcademyAdmin -- UC11
AcademyAdmin -- UC12
AcademyAdmin -- UC13
AcademyAdmin -- UC14
AcademyAdmin -- UC15
Student -- UC16

Teacher -- UC17
AcademyAdmin -- UC17
Student -- UC18
YouTube -- UC18
Student -- UC19
Teacher -- UC20
AcademyAdmin -- UC20
Teacher -- UC21
AcademyAdmin -- UC21
Teacher -- UC22
AcademyAdmin -- UC22
Student -- UC23
Student -- UC24
Teacher -- UC24
AcademyAdmin -- UC24
Student -- UC25
Teacher -- UC26
AcademyAdmin -- UC26
Student -- UC27
Teacher -- UC27
AcademyAdmin -- UC27
Teacher -- UC28
AcademyAdmin -- UC28
Student -- UC28

Student -- UC29
Teacher -- UC29
AcademyAdmin -- UC29
Teacher -- UC30
AcademyAdmin -- UC30
Student -- UC30
Teacher -- UC31
AcademyAdmin -- UC31
Student -- UC31
Teacher -- UC32
AcademyAdmin -- UC32
Student -- UC32
Student -- UC33
Teacher -- UC33
AcademyAdmin -- UC33
Email -- UC33
Student -- UC34
Teacher -- UC34
AcademyAdmin -- UC34
AcademyAdmin -- UC35
Student -- UC36
Teacher -- UC36
AcademyAdmin -- UC36
Student -- UC37
Teacher -- UC37
AcademyAdmin -- UC38
PlatformAdmin -- UC38
AcademyAdmin -- UC39
PlatformAdmin -- UC40
AcademyAdmin -- UC41

note right of UC41
  No parent/guardian LMS account
  or portal is provided in the MVP.
  Sharing is policy-controlled and
  takes place through an approved
  external channel.
end note

note bottom of UC05
  Authentication does not imply
  authorisation. Server-side access
  checks apply to protected actions.
end note
@enduml
```

### 6.1 Diagram interpretation

- All use cases inside the rectangle are within the LMS boundary.
- Actors remain outside the boundary.
- Associations show which actors initiate or participate in each use case.
- Email Delivery Service and YouTube Video Service are external supporting actors.
- The diagram does not imply that an external service is always available.
- Authentication and authorisation are distinct. A successful sign-in does not bypass role, group, enrolment or institution restrictions.
- The report-sharing use case is deliberately limited to authorised staff and an approved external channel; it does not introduce a parent/guardian portal.
- The diagram is a high-level overview. Detailed business rules are in the use-case specifications and source requirements.

## 7. Detailed Use-Case Specifications

### 7.1 UC-001 — Create student account

- **Primary actor:** Academy Administrator
- **Supporting actor:** Email Delivery Service (for subsequent activation)
- **Goal:** Create a student account so that a learner can be registered for Academy services.
- **Trigger:** An authorised Academy Administrator chooses to register a new student.
- **Preconditions:**
  1. The administrator is authenticated.
  2. The administrator has student-account creation permission within the correct institution.
  3. The required registration information is available.
- **Main success flow:**
  1. The administrator enters the student's required information.
  2. The LMS validates required fields and formats.
  3. The LMS checks for potential duplicate records.
  4. If no blocking issue exists, the LMS creates the student account with a unique internal identifier and unique Academy student number.
  5. The account is placed in the pending-activation state.
  6. The LMS records the account-creation event.
  7. The LMS initiates the approved account-activation communication.
  8. The administrator receives confirmation that the account was created.
- **Alternative/exception flows:**
  - A required field is missing or invalid: the LMS identifies the field and does not create the account.
  - A potential duplicate is detected: the LMS flags the record for administrative review; it does not silently merge records.
  - The activation email cannot be delivered: account creation remains distinct from activation, and the delivery failure is made available for operational follow-up.
  - The administrator lacks permission or is operating outside the institution: the LMS rejects the action and records relevant security information.
- **Postconditions:** A valid pending student account exists, or no account is created. The outcome is auditable.
- **Related requirements:** FR-001, FR-006, FR-011, FR-095.
- **Related stories:** US-001 and related account/activation stories.

### 7.2 UC-002 — Create teacher account

- **Primary actor:** Academy Administrator
- **Supporting actor:** Email Delivery Service
- **Goal:** Create a teacher account for authorised teaching activity.
- **Trigger:** An authorised Academy Administrator registers a teacher.
- **Preconditions:** The administrator is authenticated and authorised within the institution.
- **Main success flow:**
  1. The administrator enters required teacher information and any applicable staff identifier.
  2. The LMS validates the information.
  3. The LMS checks for potential duplicate accounts.
  4. The LMS creates the teacher account with a unique internal identifier.
  5. The account remains pending activation.
  6. The LMS records the creation event and initiates activation communication.
  7. The LMS confirms creation to the administrator.
- **Alternative/exception flows:** Invalid details prevent creation; potential duplicates are flagged for review; failed email delivery is reported without converting the account to Active; unauthorised requests are rejected.
- **Postconditions:** A pending teacher account exists, or no account is created. The action is auditable.
- **Related requirements:** FR-002, FR-006, FR-011, FR-095.
- **Related stories:** US-002 and related account/activation stories.

### 7.3 UC-003 — Provision administrator account

- **Primary actor:** Platform Administrator
- **Goal:** Provision an Academy Administrator account through controlled administration.
- **Trigger:** An authorised platform-level provisioning process is initiated.
- **Preconditions:** The provisioning actor is authenticated and holds the required platform-level permission. There is no public administrator registration.
- **Main success flow:**
  1. The Platform Administrator selects the institution for which the account is being provisioned.
  2. The administrator supplies the required identity and account information.
  3. The LMS validates the information and checks for potential duplicates.
  4. The LMS creates the Academy Administrator account in the selected institution boundary.
  5. The LMS applies the predefined administrator role and required security controls, including mandatory MFA.
  6. The LMS initiates the controlled activation process.
  7. The LMS records the provisioning event.
- **Alternative/exception flows:** Invalid or duplicate information is rejected or flagged; an invalid institution is rejected; missing required security configuration prevents activation; unauthorised provisioning is denied.
- **Postconditions:** A controlled administrator account is provisioned and remains subject to activation/security requirements, or no account is created.
- **Related requirements:** FR-003, FR-011, FR-013, FR-017, FR-095, FR-101.
- **Related stories:** US-003 and administrator-provisioning stories.

### 7.4 UC-004 — Activate account

- **Primary actor:** Student, Teacher or Administrator
- **Supporting actor:** Email Delivery Service
- **Goal:** Activate a pending account securely.
- **Trigger:** The user follows the account-activation instructions.
- **Preconditions:** A pending account exists and a valid activation mechanism has been issued.
- **Main success flow:**
  1. The user opens the activation link or approved activation mechanism.
  2. The LMS validates the activation token, its expiry and its intended account.
  3. The user completes the required account setup, including establishing a password.
  4. The LMS applies password and account-security rules.
  5. The LMS changes the account to Active.
  6. The LMS invalidates the activation token.
  7. The LMS records the activation event and confirms completion.
- **Alternative/exception flows:** An expired, invalid, already-used or mismatched token is rejected; the user is directed to request a new activation process where permitted; invalid password input is rejected without activating the account.
- **Postconditions:** The account is Active only after successful verification and setup. Activation tokens cannot be reused.
- **Related requirements:** FR-011, FR-017, FR-095.
- **Related stories:** Account activation stories.

### 7.5 UC-005 — Authenticate user

- **Primary actor:** Student, Teacher, Academy Administrator or Platform Administrator
- **Supporting actor:** Email Delivery Service when security notifications are required
- **Goal:** Establish an authenticated session.
- **Trigger:** A user submits sign-in credentials.
- **Preconditions:** The user has an account and the account is eligible to sign in.
- **Main success flow:**
  1. The user submits the required credentials.
  2. The LMS validates the credentials securely.
  3. The LMS applies failed-login protections.
  4. If the account requires MFA, the user completes the configured second factor.
  5. The LMS creates a secure session.
  6. The LMS identifies the user's assigned roles and permitted institution context.
  7. The LMS presents the appropriate landing experience and active-role selection where multiple roles exist.
- **Alternative/exception flows:** Invalid credentials are rejected with non-revealing feedback; a deactivated or pending account cannot access protected functionality; MFA failure prevents successful sign-in for accounts requiring MFA; rate limits or temporary protection may apply after repeated failures.
- **Postconditions:** A secure session exists only after successful authentication and required MFA. Failed attempts are handled according to security policy.
- **Related requirements:** FR-010, FR-017–FR-020.
- **Related NFRs:** NFR-SEC-003–NFR-SEC-009.
- **Related stories:** Authentication, MFA and session stories.

### 7.6 UC-006 — Recover account access

- **Primary actor:** Student, Teacher or Administrator
- **Supporting actor:** Email Delivery Service
- **Goal:** Regain account access through an approved recovery process.
- **Trigger:** A user requests a password reset or an authorised recovery action is initiated.
- **Preconditions:** An account exists or the request can be safely processed without disclosing account existence.
- **Main success flow:**
  1. The user requests account recovery.
  2. The LMS applies abuse controls and responds without unnecessarily revealing whether an account exists.
  3. The LMS sends a time-limited recovery instruction to the verified address or uses an approved administrative recovery process.
  4. The user completes the required identity/recovery verification.
  5. The user establishes a new password.
  6. The LMS invalidates the recovery token and applies the configured session-revocation policy.
  7. The LMS records the recovery event and sends a security notification where required.
- **Alternative/exception flows:** Invalid/expired tokens are rejected; repeated requests are rate-limited; an administrator must follow an approved identity-verification procedure; failed verification does not change credentials.
- **Postconditions:** Credentials are changed only after successful recovery verification. Relevant sessions and tokens are handled according to policy.
- **Related requirements:** FR-009, FR-012, FR-018–FR-020.
- **Related NFRs:** NFR-SEC-006–NFR-SEC-008.
- **Related stories:** Password reset and account recovery stories.

### 7.7 UC-007 — Maintain user profile and account status

- **Primary actor:** Student, Teacher, Academy Administrator or Platform Administrator, depending on the action
- **Goal:** View or update permitted profile information and manage account status.
- **Trigger:** A user views or edits a profile, or an authorised administrator deactivates/reactivates an account.
- **Preconditions:** The actor is authenticated and authorised for the target profile and action.
- **Main success flow:**
  1. The actor opens a permitted profile.
  2. The LMS displays only information the actor is authorised to see.
  3. The actor changes permitted fields or an authorised administrator changes account status.
  4. The LMS validates the changes and applies field-level permissions.
  5. Important changes preserve the relevant before/after values and actor information in audit history.
  6. Account deactivation revokes active sessions and prevents further login.
  7. Reactivation restores eligibility subject to required security checks.
- **Alternative/exception flows:** A user attempts to change an administrator-controlled field; the LMS rejects the change. A profile update contains invalid information; it is not saved. An unauthorised administrator attempts an out-of-scope change; access is denied.
- **Postconditions:** Only authorised changes are saved. Academic records remain preserved when an account is deactivated.
- **Related requirements:** FR-004–FR-008, FR-095.
- **Related stories:** Profile and account-status stories.

### 7.8 UC-008 — Manage active roles and sessions

- **Primary actor:** Signed-in user with one or more assigned roles
- **Goal:** Use the correct active role and manage permitted sessions.
- **Trigger:** The user selects or switches an assigned role, or views/ends a session.
- **Preconditions:** The user is authenticated and the relevant role/session exists.
- **Main success flow:**
  1. The LMS identifies the roles assigned to the account.
  2. The user selects an assigned active role where more than one is available.
  3. The LMS verifies that the role remains assigned and active.
  4. The LMS refreshes role-specific navigation and available actions.
  5. The backend continues to enforce permissions for every protected request.
  6. The user may review or terminate permitted sessions.
- **Alternative/exception flows:** A role has been revoked or is inactive; the LMS refuses the switch and requires selection of another valid role. An expired/revoked session cannot be reused.
- **Postconditions:** The active role and session state reflect current permissions; role switching does not elevate privileges.
- **Related requirements:** FR-013–FR-016, FR-018.
- **Related NFRs:** NFR-SEC-001, NFR-SEC-002, NFR-SEC-008.
- **Related stories:** Role and session management stories.

### 7.9 UC-009 — View student information and maintain academic placement

- **Primary actor:** Academy Administrator; Teacher for authorised student views; Student for own information
- **Goal:** View student information and maintain Academy-recorded academic placement.
- **Trigger:** An authorised actor opens a student record or updates placement.
- **Preconditions:** The actor is authenticated and has access to the relevant student record.
- **Main success flow:**
  1. The actor searches for or selects a student within the permitted scope.
  2. The LMS checks institution, group and role permissions.
  3. The LMS displays permitted profile, enrolment and academic information.
  4. Where authorised, the Academy Administrator records or updates the student's current Academy academic placement.
  5. The LMS records significant changes and preserves relevant history.
- **Alternative/exception flows:** The actor is outside the student's authorised institution/group; access is denied. The placement information is invalid; the change is rejected. The LMS does not infer or declare official school promotion.
- **Postconditions:** Permitted information is displayed and any valid placement change is recorded.
- **Related requirements:** FR-021–FR-024.
- **Related stories:** Student directory, profile, placement and enrolment-history stories.

### 7.10 UC-010 — Manage courses and academic structure

- **Primary actor:** Academy Administrator
- **Goal:** Maintain courses, subjects, grade levels, academic years, terms and course versions.
- **Trigger:** The administrator creates or updates academic structure.
- **Preconditions:** The administrator is authenticated and authorised within the institution.
- **Main success flow:**
  1. The administrator selects the academic entity to create or maintain.
  2. The LMS validates required information and relationships.
  3. The administrator creates or updates the course, subject, grade, year, term or course version.
  4. The LMS preserves version history where applicable.
  5. The administrator controls which course version is adopted by each group.
  6. The LMS records significant changes.
- **Alternative/exception flows:** An invalid or conflicting academic structure is rejected; a version already in use is not silently overwritten; an administrator cannot modify another institution's records.
- **Postconditions:** The academic structure is updated without losing required history.
- **Related requirements:** FR-025–FR-029.
- **Related stories:** Course, subject, term and course-version stories.

### 7.11 UC-011 — Manage groups and teacher assignment

- **Primary actor:** Academy Administrator
- **Goal:** Create course groups, assign one teacher and replace a teacher when necessary.
- **Trigger:** A group is created or its teacher assignment changes.
- **Preconditions:** The relevant course and academic context exist; the administrator has authority.
- **Main success flow:**
  1. The administrator selects a course and academic context.
  2. The administrator creates a group or opens an existing group.
  3. The administrator assigns an eligible teacher.
  4. The LMS validates that the teacher belongs to the appropriate institution and is eligible for assignment.
  5. If a teacher is replaced, the LMS ends the previous assignment and records the new assignment.
  6. Group membership and historical academic records remain intact.
  7. The LMS updates access according to the current teacher assignment.
- **Alternative/exception flows:** The selected teacher is ineligible or outside the institution; the assignment is rejected. A previous teacher attempts to access the group after replacement; access is denied unless separately authorised.
- **Postconditions:** The group has a valid current teacher assignment and an auditable assignment history.
- **Related requirements:** FR-030–FR-032.
- **Related stories:** Group creation, teacher assignment and replacement stories.

### 7.12 UC-012 — Enrol student, assign group and transfer student

- **Primary actor:** Academy Administrator
- **Goal:** Associate a registered student with a course and group, or transfer the student between groups.
- **Trigger:** The administrator enrols a student, assigns a group or processes a transfer.
- **Preconditions:** The student, course and destination group exist and are within the institution.
- **Main success flow:**
  1. The administrator selects a student and course.
  2. The LMS validates that the student is eligible and not already actively enrolled in a conflicting way.
  3. The administrator creates the course enrolment.
  4. The administrator assigns the student to a group.
  5. For a transfer, the administrator selects a destination group.
  6. The LMS ends the previous group membership and starts the destination membership.
  7. The LMS preserves submissions, marks, feedback, completion history and membership history.
  8. The LMS updates future group access and records the change.
- **Alternative/exception flows:** Invalid course/group relationship; student already has an active conflicting group placement; destination group belongs to another institution; any of these conditions prevents the change. A transfer does not grant access to the previous group's future activities.
- **Postconditions:** The student has the correct current course/group association. Historical records remain preserved.
- **Related requirements:** FR-033–FR-035.
- **Related stories:** Enrolment, group placement and transfer stories.

### 7.13 UC-013 — Manage enrolment lifecycle

- **Primary actor:** Academy Administrator
- **Goal:** Change enrolment state while enforcing the access and history rules.
- **Trigger:** An administrator archives, suspends, reactivates, completes, reopens or removes an enrolment.
- **Preconditions:** The administrator is authenticated and authorised; the enrolment exists.
- **Main success flow:**
  1. The administrator opens the student's enrolment.
  2. The LMS displays the current state and relevant history.
  3. The administrator selects an allowed state transition and provides a reason where required.
  4. The LMS validates the transition.
  5. The LMS applies the state and corresponding access restrictions.
  6. The LMS records actor, timestamp, reason and outcome.
  7. The LMS preserves academic records according to the applicable rules.
- **Alternative/exception flows:**
  - **Active to Archived:** interactive activities are disabled; permitted historical access remains read-only.
  - **Archived to Active:** an authorised administrator restores active access and records the reason.
  - **Active to Suspended:** access to course materials and activities is blocked while records are preserved.
  - **Suspended to Active:** access is restored after authorised reactivation.
  - **Active to Completed:** the administrator confirms applicable Academy course requirements; access becomes read-only.
  - **Completed to Active:** an authorised administrator reopens the enrolment and records the reason.
  - **Removal:** the course association and access are revoked; this is not an archived entitlement and does not delete the student's account or unrelated records.
  - An invalid transition or missing required reason is rejected.
- **Postconditions:** The enrolment state, access rights and audit history are consistent. Removed enrolments do not provide continued course access.
- **Related requirements:** FR-036–FR-040.
- **Related stories:** Enrolment lifecycle stories.

### 7.14 UC-014 — Manage modules, lessons and resources

- **Primary actor:** Teacher; Academy Administrator
- **Goal:** Create and maintain learning content for authorised courses/groups.
- **Trigger:** A teacher or administrator creates or edits a module, lesson or resource.
- **Preconditions:** The actor is authorised for the relevant course/group.
- **Main success flow:**
  1. The actor selects an authorised course or group.
  2. The actor creates or edits a module, lesson or resource.
  3. The LMS validates required fields and permitted resource types.
  4. The actor organises content and saves it as a draft or publishes it according to permissions.
  5. The LMS preserves required resource version history.
  6. The LMS makes published content available according to the configured schedule and enrolment permissions.
- **Alternative/exception flows:** Invalid content or unsupported resource type is rejected; an unauthorised actor cannot modify content; a version update does not silently rewrite historical records.
- **Postconditions:** The content is saved with the correct status/version and access scope.
- **Related requirements:** FR-041–FR-046.
- **Related stories:** Content, resource, YouTube and versioning stories.

### 7.15 UC-015 — Access lesson, resources and record completion

- **Primary actor:** Student
- **Supporting actor:** YouTube Video Service
- **Goal:** Access available learning content and record lesson completion.
- **Trigger:** A student opens a course, lesson or learning resource.
- **Preconditions:** The student is authenticated, has an eligible enrolment and the lesson is published and available.
- **Main success flow:**
  1. The student opens an authorised course.
  2. The LMS checks current enrolment state, group membership, lesson availability and permissions.
  3. The LMS displays the published lesson and permitted resources.
  4. If the lesson contains a YouTube embed, the external service is used for video playback.
  5. The student may mark the lesson as completed.
  6. The LMS records the completion event and updates progress.
- **Alternative/exception flows:** Archived or Completed enrolments allow only permitted read-only access; Suspended or Removed enrolments do not allow course access. An unavailable YouTube video is identified as an external-content issue; the LMS does not claim the video played successfully. A draft or not-yet-available lesson is not exposed.
- **Postconditions:** The student has accessed only permitted content. If completion is recorded, the student's completion status is updated. Viewing content alone is not treated as proof of understanding.
- **Related requirements:** FR-042–FR-047.
- **Related NFRs:** NFR-CON-001–NFR-CON-003, NFR-ACC-001–NFR-ACC-005.
- **Related stories:** Lesson access and completion stories.

### 7.16 UC-016 — Create and manage assessments and question banks

- **Primary actor:** Teacher; Academy Administrator
- **Goal:** Create assignments, quizzes and questions for authorised groups.
- **Trigger:** A teacher or administrator creates or edits an assessment.
- **Preconditions:** The actor is authorised for the target course/group.
- **Main success flow:**
  1. The actor selects the target course/group.
  2. The actor chooses assignment or quiz.
  3. The actor enters instructions, questions and required settings.
  4. The LMS validates question types and assessment structure.
  5. The actor saves a draft or publishes the assessment.
  6. The LMS stores the assessment and relevant version information.
- **Alternative/exception flows:** Invalid questions or settings prevent publication; a shared assessment is not silently changed for other users; an unauthorised teacher cannot create assessments for an unassigned group.
- **Postconditions:** The assessment is saved with its owner, scope, status and version history.
- **Related requirements:** FR-048–FR-050, FR-052.
- **Related stories:** Assessment and question-bank stories.

### 7.17 UC-017 — Share and reuse assessment content

- **Primary actor:** Teacher; Academy Administrator
- **Goal:** Share selected questions or quizzes with authorised Academy teachers and reuse them safely.
- **Trigger:** An authorised teacher shares content or selects shared content for reuse.
- **Preconditions:** The content exists and the actor has permission to share or reuse it.
- **Main success flow:**
  1. The teacher selects questions or a quiz for sharing.
  2. The LMS validates sharing permission and Academy scope.
  3. The LMS makes the selected version available to authorised teachers.
  4. Another teacher selects the shared content.
  5. The teacher either reuses it as-is or creates an independent copy.
  6. The LMS preserves ownership and version relationships.
- **Alternative/exception flows:** Unauthorised content cannot be shared; a teacher without access cannot retrieve the shared content; edits to an independent copy do not alter the original shared content.
- **Postconditions:** Shared content is available only to authorised users and its version/ownership history remains identifiable.
- **Related requirements:** FR-051–FR-053.
- **Related stories:** Assessment sharing and reuse stories.

### 7.18 UC-018 — Configure assessment rules

- **Primary actor:** Teacher; Academy Administrator
- **Goal:** Configure assessment availability, deadlines, attempt limits, time limits, late work, release and randomisation.
- **Trigger:** An authorised actor edits assessment settings.
- **Preconditions:** The assessment exists and the actor may configure it.
- **Main success flow:**
  1. The actor opens assessment settings.
  2. The actor defines permitted availability and deadline rules.
  3. The actor configures attempts, time limits, late-submission handling and result release.
  4. Where supported, the actor configures question randomisation.
  5. The LMS validates settings for conflicts and completeness.
  6. The LMS saves the rules and applies them to eligible student activity.
- **Alternative/exception flows:** Conflicting or invalid settings are rejected; changes that would affect active attempts follow the configured policy and must not silently corrupt an attempt.
- **Postconditions:** A valid, auditable assessment configuration is in effect.
- **Related requirements:** FR-054–FR-055, and relevant settings under FR-048–FR-049.
- **Related stories:** Assessment configuration stories.

### 7.19 UC-019 — Submit and manage assignment submission

- **Primary actor:** Student
- **Supporting actors:** Teacher; Academy Administrator (for authorised review/administration)
- **Goal:** Submit assignment work and manage permitted resubmissions, late submissions and extensions.
- **Trigger:** A student opens an available assignment or requests an extension.
- **Preconditions:** The student has an eligible enrolment and the assignment is available.
- **Main success flow:**
  1. The student opens the assignment.
  2. The LMS displays instructions, deadline and submission rules.
  3. The student enters a response and attaches permitted files where applicable.
  4. The LMS validates file types, limits and submission eligibility.
  5. The student submits the work.
  6. The LMS records the submission, timestamp and attempt/version history.
  7. Where permitted, the student may submit a resubmission or request an extension.
  8. The responsible teacher or authorised administrator reviews an extension request and records the decision.
- **Alternative/exception flows:** A late submission is identified and handled according to configured rules; a file is rejected if invalid or unsafe; a closed assignment or exhausted resubmission allowance prevents submission; an extension request is pending until reviewed; rejected extension requests do not change the deadline.
- **Postconditions:** A valid submission and its history are recorded, or the student receives a clear reason why the action was not accepted.
- **Related requirements:** FR-056–FR-061.
- **Related NFRs:** NFR-DAT-001–NFR-DAT-003, NFR-CON-001–NFR-CON-003, NFR-SEC-013.
- **Related stories:** Assignment submission, attachments, resubmission, late work and extension stories.

### 7.20 UC-020 — Attempt quiz

- **Primary actor:** Student
- **Goal:** Complete an eligible quiz attempt and submit answers.
- **Trigger:** A student starts or resumes a quiz.
- **Preconditions:** The quiz is available; the student has an eligible enrolment; attempt limits have not been exhausted.
- **Main success flow:**
  1. The student opens the quiz.
  2. The LMS validates availability, attempt count and eligibility.
  3. The LMS starts a quiz attempt and presents permitted questions.
  4. The student enters answers.
  5. The LMS automatically saves answers and communicates save/synchronisation status.
  6. The student may resume an eligible unfinished attempt.
  7. The student submits the attempt, or the LMS submits it when the configured time/deadline rule requires.
  8. The LMS records the attempt, timestamps and final answers.
- **Alternative/exception flows:** Attempt limit is reached; quiz is unavailable; connection interruption occurs; the LMS follows safe retry/synchronisation and deadline-interruption rules without silently losing confirmed answers; time expires and configured automatic submission is applied; invalid or duplicate submission is handled safely.
- **Postconditions:** The attempt is submitted or remains resumable only if the configured rules permit. Attempt history and answers are preserved.
- **Related requirements:** FR-062–FR-065.
- **Related NFRs:** NFR-DAT-002, NFR-CON-001–NFR-CON-003.
- **Related stories:** Quiz attempt, save/resume and interruption stories.

### 7.21 UC-021 — Grade assessment and release results/feedback

- **Primary actor:** Teacher; Academy Administrator
- **Secondary actor:** Student
- **Goal:** Grade objective and written responses, provide feedback and release results according to configured rules.
- **Trigger:** An eligible submission/attempt is ready for grading or a release condition is met.
- **Preconditions:** The assessment response exists; the actor has grading permission for the relevant group.
- **Main success flow:**
  1. The LMS automatically grades supported objective questions where configured.
  2. The teacher reviews written responses and applies the marking criteria.
  3. The teacher may override an automatically calculated mark with a reason where authorised.
  4. The LMS calculates totals and applicable course results under configured rules.
  5. The teacher configures or confirms the result-release action.
  6. The LMS releases marks and private feedback to the appropriate student when permitted.
  7. The LMS records grading, changes, release and feedback history.
- **Alternative/exception flows:** A written response remains pending manual grading; a mark override without a required reason is rejected; results remain hidden until the release condition is satisfied; a student cannot view another student's result or private feedback.
- **Postconditions:** Grades and feedback are recorded with provenance and are visible only when released and authorised.
- **Related requirements:** FR-066–FR-069, FR-073, FR-084.
- **Related stories:** Grading, mark override, calculation and feedback stories.

### 7.22 UC-022 — Review or correct assessment result

- **Primary actor:** Student for a review request; Teacher or Academy Administrator for review/correction
- **Goal:** Request a review of a released result or correct a result through an authorised process.
- **Trigger:** A student submits an appeal, or an authorised staff member identifies a correction.
- **Preconditions:** The relevant assessment result exists; the actor is authorised for the action.
- **Main success flow:**
  1. The student selects an eligible released result and submits a review request, or an authorised staff member initiates a correction.
  2. The LMS records the request/reason and links it to the relevant result.
  3. The responsible teacher or administrator reviews the original response, marking and relevant history.
  4. The reviewer records a decision and explanation.
  5. If a correction is authorised, the LMS updates the result while preserving the prior value and change history.
  6. The LMS notifies the student as appropriate.
- **Alternative/exception flows:** A request is outside the permitted review window or scope; the LMS applies the approved policy. A reviewer lacks authority; the request is escalated or reassigned. A rejected appeal leaves the result unchanged.
- **Postconditions:** The review decision is recorded. Any authorised grade change is traceable and the original result history is preserved.
- **Related requirements:** FR-070–FR-072.
- **Related stories:** Appeal and grade-correction stories.

### 7.23 UC-023 — Monitor progress, goals, interventions and analytics

- **Primary actor:** Student, Teacher, Academy Administrator
- **Goal:** Review learning progress and provide appropriate supplementary support.
- **Trigger:** An actor opens a progress view, records a goal/intervention or reviews an intervention outcome.
- **Preconditions:** The actor is authenticated and has permission to view the relevant learner/group information.
- **Main success flow:**
  1. The actor opens the relevant progress or analytics view.
  2. The LMS aggregates available lesson, assessment, attendance and other permitted learning information.
  3. The LMS displays information within the actor's scope.
  4. An authorised teacher or administrator may create/update a learning goal or record a support intervention.
  5. The responsible staff member may review and record the intervention outcome.
  6. The LMS preserves the relevant history.
- **Alternative/exception flows:** Insufficient data is clearly identified; unauthorised student or group data is not displayed; engagement measures are not represented as proof of mastery or official school progression.
- **Postconditions:** Permitted progress information is displayed and authorised goals/interventions are recorded.
- **Related requirements:** FR-074–FR-078.
- **Related stories:** Progress, goals, interventions and analytics stories.

### 7.24 UC-024 — Manage learning sessions and attendance

- **Primary actor:** Teacher; Academy Administrator
- **Secondary actor:** Student
- **Goal:** Create learning sessions, record/correct attendance and allow students to view their own attendance.
- **Trigger:** A teacher creates a session, records attendance or corrects a record.
- **Preconditions:** The actor has access to the relevant group and academic context.
- **Main success flow:**
  1. The teacher creates a learning session for an assigned group.
  2. The LMS records the session details.
  3. The teacher records attendance for eligible students.
  4. The LMS validates that attendance is associated with the correct session and group.
  5. An authorised correction may be made with the required audit history.
  6. Students can view their own permitted attendance records.
- **Alternative/exception flows:** A teacher attempts to record attendance for an unassigned group; access is denied. A correction lacks a required reason; it is rejected. A login or video view is not automatically counted as attendance.
- **Postconditions:** Session and attendance records are stored with change history.
- **Related requirements:** FR-079–FR-081.
- **Related stories:** Session, attendance and attendance-correction stories.

### 7.25 UC-025 — Publish/view announcements and manage notifications

- **Primary actor:** Teacher; Academy Administrator; Student
- **Supporting actor:** Email Delivery Service
- **Goal:** Communicate relevant group/Academy information and deliver configured notifications.
- **Trigger:** An authorised user publishes an announcement, an event triggers a notification, or a user changes permitted notification preferences.
- **Preconditions:** The actor is authenticated and authorised for the target audience or preferences.
- **Main success flow:**
  1. A teacher creates a group announcement or an Academy Administrator creates an Academy-wide announcement.
  2. The LMS validates the publisher's scope and target audience.
  3. The LMS publishes the announcement and records its author/time.
  4. Eligible users can view the announcement.
  5. Supported learning/account events generate in-platform notifications and configured email notifications.
  6. The LMS respects user preferences and Academy policies.
  7. The Email Delivery Service attempts delivery to the appropriate verified address.
- **Alternative/exception flows:** An actor targets an unauthorised group or institution; publication is denied. Email delivery fails; the failure is available for operational follow-up. A notification link is opened by a user without permission; the LMS denies access. WhatsApp notifications are not sent.
- **Postconditions:** Announcements are visible only to eligible audiences; notification outcomes/preferences are recorded as required.
- **Related requirements:** FR-082–FR-087.
- **Related stories:** Announcement and notification stories.

### 7.26 UC-026 — View, export and share authorised reports

- **Primary actor:** Student, Teacher, Academy Administrator
- **Goal:** View reports and export or share only information permitted to the actor.
- **Trigger:** An actor requests an individual/group/subject/date-range report or initiates an authorised export/share.
- **Preconditions:** The actor is authenticated and authorised for the requested data.
- **Main success flow:**
  1. The actor selects the report type and permitted filters.
  2. The LMS validates institution, group, subject and date-range access.
  3. The LMS generates the report from available records.
  4. The LMS displays the report to the actor.
  5. Where permitted, the actor exports the report in PDF or CSV.
  6. Where policy authorises it, an Academy Administrator or authorised teacher shares an approved report with a verified parent/guardian through an approved external channel.
  7. Sensitive exports/shares are recorded where required.
- **Alternative/exception flows:** A student requests another student's data; access is denied. A teacher requests a group outside current assignment; access is denied. An unauthorised or unverified external recipient prevents sharing. The LMS does not create a parent/guardian account or portal. Reports do not claim to represent official school promotion decisions.
- **Postconditions:** The report is displayed/exported/shared only within authorised scope; applicable actions are auditable.
- **Related requirements:** FR-088–FR-092.
- **Related NFRs:** NFR-PORT-001, NFR-PRI-001–NFR-PRI-004.
- **Related stories:** Reporting, export and authorised report-sharing stories.

### 7.27 UC-027 — Import administrative data

- **Primary actor:** Academy Administrator
- **Goal:** Import supported student, teacher, group and enrolment records using controlled CSV processes.
- **Trigger:** An Academy Administrator selects a supported CSV import.
- **Preconditions:** The administrator is authenticated, authorised and has a file prepared using the applicable template.
- **Main success flow:**
  1. The administrator selects the import type and uploads the CSV.
  2. The LMS validates file safety, structure, fields and referenced records.
  3. The LMS identifies invalid rows, potential duplicates and conflicting relationships.
  4. The LMS presents a preview of proposed changes.
  5. The administrator confirms or cancels the import.
  6. The LMS processes valid records and reports successful, rejected and skipped rows.
  7. The LMS records the import outcome.
- **Alternative/exception flows:** An unsafe or malformed file is rejected; referenced entities do not exist or cross institution boundaries; a conflict is presented for review; cancellation leaves records unchanged; existing academic history is not silently overwritten.
- **Postconditions:** Only confirmed and valid changes are imported. The import result is available for review and audit.
- **Related requirements:** FR-093–FR-094.
- **Related NFRs:** NFR-PORT-002, NFR-SEC-013.
- **Related stories:** CSV import stories.

### 7.28 UC-028 — Review audit history

- **Primary actor:** Academy Administrator; Platform Administrator
- **Goal:** Review relevant audit events within authorised scope.
- **Trigger:** An authorised administrator opens audit history or investigates an event.
- **Preconditions:** The actor is authenticated and has audit-review permission.
- **Main success flow:**
  1. The actor opens the audit area.
  2. The LMS checks the actor's institution/platform scope.
  3. The LMS displays permitted audit events and available filters.
  4. The actor reviews event details, including actor, action, target, timestamp, outcome and reason where applicable.
  5. The LMS records access to audit information where required.
- **Alternative/exception flows:** An Academy Administrator requests another institution's audit records; access is denied. An ordinary user attempts to change audit history; the action is denied. Secrets and credentials are not exposed in audit records.
- **Postconditions:** Audit information is read within authorised scope and remains protected against ordinary modification.
- **Related requirements:** FR-095–FR-096.
- **Related NFRs:** NFR-SEC-012, NFR-OPS-001.
- **Related stories:** Audit recording and review stories.

### 7.29 UC-029 — Submit and manage technical support incidents

- **Primary actor:** Student or Teacher for request submission; Academy Administrator or Platform Administrator for incident management
- **Goal:** Report technical problems and track them through resolution.
- **Trigger:** A user submits a support request or authorised staff manage an incident.
- **Preconditions:** The submitting user is authenticated; staff are authorised for the incident scope.
- **Main success flow:**
  1. A student or teacher describes the technical problem and submits a request.
  2. The LMS records the user, timestamp and relevant permitted context.
  3. An authorised administrator opens the request.
  4. The administrator assigns or updates its status and records progress/resolution notes.
  5. The administrator classifies severity where appropriate.
  6. The LMS retains incident history and provides appropriate status updates.
- **Alternative/exception flows:** A user attempts to view another user's private request; access is denied. An Academy Administrator attempts to manage a platform-wide incident outside authority; access is denied. Severity response targets remain subject to approved operational policy.
- **Postconditions:** The request/incident has a traceable status and responsible staff history.
- **Related requirements:** FR-097–FR-099.
- **Related NFRs:** NFR-OPS-001–NFR-OPS-002.
- **Related stories:** Support request and incident-management stories.

### 7.30 UC-030 — Manage Academy and platform settings

- **Primary actor:** Academy Administrator for Academy settings; Platform Administrator for platform settings
- **Goal:** Maintain configuration within the administrator's scope.
- **Trigger:** An administrator changes an authorised setting or platform configuration.
- **Preconditions:** The administrator is authenticated and has the appropriate level of authority.
- **Main success flow:**
  1. The administrator opens the relevant settings area.
  2. The LMS presents only settings the actor may manage.
  3. The administrator changes a permitted setting.
  4. The LMS validates the value and scope.
  5. The LMS applies the setting and records significant changes.
  6. The LMS preserves institutional boundaries and platform security controls.
- **Alternative/exception flows:** An Academy Administrator attempts to change platform-wide settings; access is denied. A Platform Administrator's action would expose student data without justified permission; the LMS requires the applicable authorisation and audit controls. Invalid settings are rejected.
- **Postconditions:** Only valid, authorised configuration changes are applied and traceable.
- **Related requirements:** FR-100–FR-101.
- **Related stories:** Academy settings and platform settings stories.

## 8. Relationships Between Use Cases

### 8.1 «include» relationships

An «include» relationship is appropriate only when the included behaviour is mandatory and reused as part of the base use case. The following common behaviours are modelled conceptually:

| Base use case(s) | Included behaviour | Reason |
|---|---|---|
| All protected use cases | Validate actor permissions and resource scope | Every protected operation must enforce server-side authorisation and institutional/academic boundaries. |
| UC-001–UC-003 | Validate input and check potential duplicates | Account creation/provisioning requires validation and duplicate detection. |
| UC-005 | Verify required MFA when the account policy requires it | Administrator authentication requires MFA; other role policy follows the approved requirements. |
| UC-019, UC-020 | Validate submission/attempt eligibility | Submission and quiz actions depend on enrolment, availability, deadlines and attempt rules. |
| UC-026, UC-027 | Enforce export/import permissions and validation | Reports and imported data must respect access boundaries and validation rules. |

These are conceptual modelling relationships. The diagram may show a small number of «include» links for readability; the detailed specifications remain controlling.

### 8.2 «extend» relationships

An «extend» relationship represents optional or conditional behaviour that occurs only when its condition applies.

| Base use case | Extending use case/behaviour | Condition |
|---|---|---|
| UC-019 — Submit and manage assignment submission | Request assignment extension | The student requests additional time and the assessment policy permits a request. |
| UC-019 — Submit and manage assignment submission | Resubmit assignment | Resubmission is enabled and the student remains eligible. |
| UC-020 — Attempt quiz | Resume unfinished attempt | An unfinished attempt exists and remains eligible. |
| UC-021 — Grade assessment and release results | Override automatic mark | An authorised marker changes an automatically calculated mark and supplies a required reason. |
| UC-022 — Review or correct assessment result | Correct result without student appeal | An authorised staff member identifies a correction independently of a student appeal. |
| UC-026 — View, export and share authorised reports | Share authorised report externally | Sharing authority, recipient verification and an approved channel are available. |

### 8.3 Actor generalisation

No actor generalisation is currently required. Student, Teacher, Academy Administrator and Platform Administrator are distinct roles with materially different permission boundaries. A person holding multiple roles uses one account with explicit active-role selection; this is not a reason to merge the actor roles in the diagram.

## 9. Business Rules and Cross-Cutting Constraints

The following rules apply across relevant use cases:

1. **Institution isolation:** Academy Administrators and Teachers are restricted to their authorised institution and group scope. Students can access only their own permitted information.
2. **Authentication is not authorisation:** Every protected action requires server-side permission checks.
3. **Account registration:** Students and teachers are registered by authorised administrators; there is no public student or administrator self-registration.
4. **Unique identity:** Every user has a unique internal identifier. Students also have a unique Academy student number. Verified email addresses are unique for authentication.
5. **Multiple roles:** One account may have multiple roles. The user selects an active role and may switch without signing out; role switching cannot bypass permissions.
6. **Teacher assignment:** The initial group model assigns one teacher to a group. Replacement preserves group membership and academic history, while the previous teacher loses access unless separately authorised.
7. **Group membership:** A student belongs to one group per course at a time. Transfers preserve historical records and revoke access to the previous group's future activities.
8. **Enrolment states:** Active, Archived, Suspended, Completed and Removed have distinct access semantics as specified in requirements discovery.
9. **Removed enrolment:** Removal revokes the course association and access. It is not an archived entitlement and does not delete the student account or unrelated records.
10. **Completed enrolment:** Completion is manually confirmed by an authorised administrator. It provides permitted read-only access and prevents new submissions/attempts.
11. **Academic progression:** The LMS does not decide or represent official school promotion, retention or grade progression.
12. **Learning completion:** Viewing a lesson or video is not proof of understanding. Lesson completion and assessment performance are distinct records.
13. **Attendance:** Attendance is recorded against teacher-created learning sessions. Logging in or watching a video does not itself count as attendance.
14. **Assessment integrity:** Submissions, attempts, grades, feedback, extensions, appeals and corrections retain required history and provenance.
15. **Report privacy:** Students see their own reports; Teachers see reports for currently assigned groups; Academy Administrators see reports within their institution.
16. **Parent/guardian boundary:** There is no parent/guardian portal. External report sharing is restricted to approved information, verified recipients and an approved channel under policy.
17. **Platform administration:** Platform Administrator status does not automatically grant unrestricted student academic-data access.
18. **Audit:** Significant security, academic and administrative events are traceable. Credentials, passwords, tokens and secrets must not appear in audit records.
19. **Notifications:** In-platform and email notifications are in scope. WhatsApp notifications and direct student-to-teacher messaging are excluded.
20. **Policy dependencies:** Retention periods, consent/guardian-authorisation procedures, detailed assessment policies, file limits, identity verification and incident response targets require approved policy decisions.

## 10. Non-Functional Requirements Applicable to Use Cases

Use cases describe functional interactions; they must also comply with the approved quality and constraint requirements. At minimum:

- **Security and access control:** NFR-SEC-001–NFR-SEC-014.
- **Privacy and data protection:** NFR-PRI-001–NFR-PRI-006.
- **Data integrity:** NFR-DAT-001–NFR-DAT-003.
- **Connectivity and synchronisation:** NFR-CON-001–NFR-CON-003.
- **Accessibility and usability:** NFR-ACC-001–NFR-ACC-005 and NFR-USE-001.
- **Performance and capacity:** NFR-PER-001–NFR-PER-004.
- **Availability and recovery:** NFR-AVL-001–NFR-AVL-003 and NFR-REL-001–NFR-REL-005.
- **Compatibility:** NFR-CMP-001–NFR-CMP-002.
- **Maintainability and testability:** NFR-MNT-001–NFR-MNT-008.
- **Portability and operations:** NFR-PORT-001–NFR-PORT-002 and NFR-OPS-001–NFR-OPS-002.

Applicable NFR acceptance criteria must be tested independently and linked to the relevant use cases in the Requirements Traceability Matrix and test artefacts. This model does not replace the NFR catalogue.

## 11. Functional Requirement Traceability

The matrix maps every functional requirement to one or more use cases. Where a requirement describes a cross-cutting control, it is mapped to the relevant use-case family rather than represented as a standalone user goal.

| Functional requirement | Use case(s) |
|---|---|
| FR-001 | UC-001 |
| FR-002 | UC-002 |
| FR-003 | UC-003 |
| FR-004 | UC-007, UC-009 |
| FR-005 | UC-007 |
| FR-006 | UC-001, UC-002, UC-003 |
| FR-007 | UC-007 |
| FR-008 | UC-007 |
| FR-009 | UC-006 |
| FR-010 | UC-005 |
| FR-011 | UC-001–UC-004 |
| FR-012 | UC-006 |
| FR-013 | UC-005, UC-008 and all protected use cases |
| FR-014 | UC-008 |
| FR-015 | UC-008 |
| FR-016 | All protected use cases; especially UC-009–UC-030 |
| FR-017 | UC-003, UC-005 |
| FR-018 | UC-005–UC-008 |
| FR-019 | UC-005, UC-006 |
| FR-020 | UC-006, UC-007, UC-025 |
| FR-021 | UC-009 |
| FR-022 | UC-009 |
| FR-023 | UC-009 |
| FR-024 | UC-009, UC-018 |
| FR-025 | UC-010 |
| FR-026 | UC-010 |
| FR-027 | UC-010 |
| FR-028 | UC-010 |
| FR-029 | UC-010 |
| FR-030 | UC-011 |
| FR-031 | UC-011 |
| FR-032 | UC-011 |
| FR-033 | UC-012 |
| FR-034 | UC-012 |
| FR-035 | UC-012 |
| FR-036 | UC-013 |
| FR-037 | UC-013 |
| FR-038 | UC-013 |
| FR-039 | UC-013 |
| FR-040 | UC-013 |
| FR-041 | UC-014 |
| FR-042 | UC-014, UC-015 |
| FR-043 | UC-014, UC-015 |
| FR-044 | UC-014, UC-015 |
| FR-045 | UC-014, UC-015 |
| FR-046 | UC-014 |
| FR-047 | UC-015 |
| FR-048 | UC-016 |
| FR-049 | UC-016 |
| FR-050 | UC-016 |
| FR-051 | UC-017 |
| FR-052 | UC-016, UC-017 |
| FR-053 | UC-017 |
| FR-054 | UC-018 |
| FR-055 | UC-018 |
| FR-056 | UC-019 |
| FR-057 | UC-019 |
| FR-058 | UC-019 |
| FR-059 | UC-019 |
| FR-060 | UC-019 |
| FR-061 | UC-019 |
| FR-062 | UC-020 |
| FR-063 | UC-020 |
| FR-064 | UC-020 |
| FR-065 | UC-020 |
| FR-066 | UC-021 |
| FR-067 | UC-021 |
| FR-068 | UC-021 |
| FR-069 | UC-021 |
| FR-070 | UC-022 |
| FR-071 | UC-022 |
| FR-072 | UC-022 |
| FR-073 | UC-021 |
| FR-074 | UC-023 |
| FR-075 | UC-023 |
| FR-076 | UC-023 |
| FR-077 | UC-023 |
| FR-078 | UC-023 |
| FR-079 | UC-024 |
| FR-080 | UC-024 |
| FR-081 | UC-024 |
| FR-082 | UC-025 |
| FR-083 | UC-025 |
| FR-084 | UC-021, UC-025 |
| FR-085 | UC-025 |
| FR-086 | UC-025 |
| FR-087 | UC-025 |
| FR-088 | UC-026 |
| FR-089 | UC-026 |
| FR-090 | UC-026 |
| FR-091 | UC-026 |
| FR-092 | UC-026 |
| FR-093 | UC-027 |
| FR-094 | UC-027 |
| FR-095 | UC-001–UC-030 and UC-041–UC-045, where significant events occur |
| FR-096 | UC-028 |
| FR-097 | UC-029 |
| FR-098 | UC-029 |
| FR-099 | UC-029 |
| FR-100 | UC-030 |
| FR-101 | UC-030 |

## 12. Assumptions, Constraints and Outstanding Policy Dependencies

This model does not resolve matters that the source requirements explicitly leave open. The following must be settled through the appropriate policy or technical validation before the affected functionality is finalised:

- Personal-information, academic-record, submission and audit-log retention periods.
- Consent and guardian-authorisation procedures for learners who are minors.
- Assessment weighting, marking rubrics, late-submission penalties and numerical marking tolerances.
- Identity-verification procedure for administrator-assisted account recovery.
- Permitted file types, file count and file-size limits.
- Notification defaults and exact email delivery provider.
- Report-sharing authority, recipient verification and approved external channels.
- Incident response and resolution targets.
- Detailed session timeout and MFA method/policy.
- External YouTube availability and content ownership responsibilities.

Where a policy is not yet approved, the use case must not be interpreted as permission to invent the policy. The affected behaviour must remain subject to an approved rule or be deferred.

## 13. Model Completeness and Review Checklist

The Project Owner should use this checklist when reviewing the model:

- [ ] The system boundary accurately represents the approved MVP.
- [ ] Every primary actor is correctly identified and described.
- [ ] Supporting external actors are genuine external services, not internal components.
- [ ] No excluded capability is represented as an MVP use case.
- [ ] Use-case names describe user goals rather than interface controls.
- [ ] The diagram is consistent with the catalogue.
- [ ] Detailed specifications include triggers, preconditions, main flows, alternatives/exceptions and postconditions.
- [ ] Enrolment states and access consequences match the approved discovery decisions.
- [ ] Role and institutional boundaries are preserved throughout.
- [ ] Parent/guardian report sharing does not imply a parent portal.
- [ ] All functional requirements FR-001–FR-101 appear in the traceability matrix.
- [ ] Applicable NFRs and unresolved policy dependencies are identified.
- [ ] No technology stack or architecture decision has been introduced as a requirement.

## 14. Review and Approval

**Current status:** Approved by the Project Owner on 15 December 2026.

The Project Owner is the final decision-maker for this project. The user is the sole real-world project owner and stakeholder. Simulated perspectives (Student, Teacher, Academy Administrator, Platform Administrator and Data Protection Officer perspective) may be used to test completeness and identify risks; they do not represent additional real-world project owners or stakeholders.

Approval of this document confirms that the actors, system boundary, use cases, flows and traceability accurately represent the intended system requirements. Approval does not by itself establish technical feasibility, legal compliance, implementation completion or release acceptance.

| Review item | Status |
|---|---|
| Project Owner review | Approved — 15 December 2026 |
| Actor model approval | Approved — 15 December 2026 |
| Use-case catalogue approval | Approved — 15 December 2026 |
| UML diagram approval | Approved — 15 December 2026 |
| Detailed use-case specifications approval | Approved — 15 December 2026 |
| Requirements traceability review | Approved — 15 December 2026 |

## 15. Change History

| Version | Date | Change |
|---|---|---|
| 0.1 | 15 December 2026 | Initial complete Use Case Model drafted from the requirements discovery, functional requirements, non-functional requirements and user-stories documents. Includes actor catalogue, use-case catalogue, PlantUML diagram source, detailed specifications, relationship definitions, business rules, NFR considerations and FR traceability. |
| 1.0 | 15 December 2026 | Approved by the Project Owner. Review statuses updated to reflect approval of the actor model, use-case catalogue, UML diagram, detailed specifications and FR traceability. |
