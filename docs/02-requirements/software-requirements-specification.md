# Software Requirements Specification (SRS)

## Document Information

- **Project:** Thuto Academy of Excellence Learning Management System (LMS)
- **Document:** Software Requirements Specification
- **Document ID:** THUTO-LMS-SRS-001
- **Version:** 1.0
- **Status:** Approved — Project Owner baseline
- **Prepared:** 15 December 2026
- **Owner:** Project Owner, Thuto Academy of Excellence
- **Repository:** `Pahblo-420/thuto-academy-lms`
- **Scope baseline:** Initial MVP
- **Normative requirements:** FR-001–FR-101 and 62 non-functional requirements

> This SRS consolidates the approved requirements decisions and the current functional and non-functional requirement catalogues into the Project Owner-approved requirements baseline. Approval does not establish that legal compliance, technical feasibility, production readiness or implementation has already been demonstrated. Explicitly identified policy and technical dependencies remain open until separately resolved.

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification defines the intended behaviour, quality attributes, constraints, interfaces, data rules and acceptance expectations for the Thuto Academy of Excellence Learning Management System.

It provides a common requirements baseline for system and software design, architecture and technology evaluation, implementation planning, verification and validation, requirements traceability and future maintenance.

The SRS consolidates the detailed functional and non-functional requirements. The individual FR and NFR identifiers remain stable and must be used in design records, test cases, defects and implementation references.

### 1.2 Intended audience

The intended audience includes the Project Owner, developer and technical reviewers, people evaluating the requirements from Student, Teacher, Academy Administrator, Platform Administrator and Data Protection Officer perspectives, future testers and maintainers, and authorised portfolio reviewers.

The Project Owner is the sole real-world stakeholder and final approval authority. The other roles are simulated analytical perspectives used to evaluate requirements; they do not represent additional real-world stakeholders.

### 1.3 Product scope

The product is a responsive, browser-based LMS for Thuto Academy of Excellence. The initial release supports supplementary teaching and learning for Grades 10 and 11 in Mathematics and Physical Sciences.

The system supports account and access management, academic structure, student enrolments and groups, learning content, assessments, submissions, grading, learning progress, interventions, attendance, announcements, notifications, reports, imports/exports, audit history and technical support.

The LMS is an academic-support platform, not a school administration or official learner-progression authority. Official school promotion, retention and grade-progression decisions remain with each learner's school.

### 1.4 Definitions and abbreviations

| Term | Definition |
|---|---|
| LMS | Learning Management System. |
| MVP | Minimum Viable Product; the first agreed release scope. |
| SRS | Software Requirements Specification. |
| FR | Functional Requirement. |
| NFR | Non-Functional Requirement. |
| UC | Use Case. |
| US | User Story. |
| RTM | Requirements Traceability Matrix. |
| RPO | Recovery Point Objective; maximum targeted period of data loss after a disruptive event. |
| RTO | Recovery Time Objective; target time to restore service after a disruptive event. |
| MFA | Multi-Factor Authentication. |
| RBAC | Role-Based Access Control. |
| CSV | Comma-Separated Values file format. |
| WCAG | Web Content Accessibility Guidelines. |
| POPIA | Protection of Personal Information Act, South Africa. |
| Institution boundary | Logical boundary restricting an institution's users and data to authorised institutional scope. |
| Enrolment | Association between a student and a course; separate from account registration and group membership. |
| Group | Teaching cohort associated with one course. |
| Course version | Identifiable published version of a course structure/content set. |
| Assessment instance | Group-specific assignment or quiz based on a selected assessment-content version. |

### 1.5 Requirement conventions

- Functional requirements use identifiers FR-001 through FR-101.
- Non-functional requirements use category-based identifiers.
- User stories use US-001 through US-084.
- Use cases use UC-001 through UC-045.
- Functional requirement priorities use MoSCoW: Must, Should, Could or Won't this release.
- NFR priorities and statuses are retained from the NFR catalogue.
- “The system shall” or “The LMS shall” expresses a normative requirement.
- Acceptance criteria are the minimum conditions used to verify a requirement.
- “Policy dependent” means behaviour must not be finalised or used in production until the relevant policy decision is approved.
- “Approved — validate” means the Project Owner has approved the target, but technical evidence is still required to demonstrate feasibility or satisfaction.
- Requirement approval does not mean that a feature has been implemented or passed testing.

### 1.6 Reference documents

| Document | Purpose / relationship |
|---|---|
| `requirements-discovery.md` | Discovery decisions, user needs, scope, business rules, assumptions and unresolved questions. |
| `functional-requirements.md` | Detailed FR statements, priorities, actors and acceptance criteria. |
| `non-functional-requirements.md` | Detailed NFR statements, measurable targets, acceptance criteria and verification methods. |
| `user-stories.md` | 84 user stories and acceptance criteria; approved by the Project Owner on 15 December 2026. |
| `use-case-model.md` | Actor model, 45-use-case catalogue, detailed specifications, UML source and FR-to-UC traceability; approved as version 1.0 on 15 December 2026. |

## 2. Overall Description

### 2.1 Product perspective

The LMS is a new web application supporting Thuto Academy's supplementary education operations. It provides one application through which authorised users access learning and administrative capabilities according to their roles, institution, group assignments and enrolment status.

The MVP is designed for one Academy. Its data model and access-control approach must preserve a path to future institutional expansion, but full multi-tenant administration, institution subscription management and self-service onboarding of other institutions are excluded from this release.

The LMS depends on external services for email delivery and recorded-video playback. The MVP uses YouTube as the primary recorded-video delivery service. Specific hosting, database, file-storage, email and monitoring providers have not yet been selected.

### 2.2 Product functions summary

The LMS shall provide:
1. user registration/provisioning, activation, authentication, account recovery and profile management;
2. role assignment, role switching, session management and server-side authorisation;
3. student records and current academic placement;
4. subjects, grades, courses, academic years, terms, course versions and groups;
5. student enrolment, group placement, transfer and enrolment lifecycle management;
6. course modules, lessons, learning resources, YouTube embeds, scheduling and version history;
7. assignments, quizzes, question banks, sharing, assessment versions and assessment rules;
8. assignment submissions, attachments, resubmissions, late work, extensions and quiz attempts;
9. automatic objective grading, manual written grading, result calculation, release, appeals and corrections;
10. progress tracking, learning goals, interventions and analytics;
11. teacher-created learning sessions and session-based attendance;
12. group and Academy announcements, private feedback and in-platform/email notifications;
13. individual, group and subject reports, PDF/CSV export and controlled CSV import; and
14. audit history, support requests, incident management and Academy/platform settings.

### 2.3 User classes and characteristics

| User class | Main responsibilities | Main access boundary |
|---|---|---|
| Student | Access own courses, lessons, assessments, submissions, released results, progress, attendance, announcements and support. | Own account and permitted records; current or permitted historical enrolments only. |
| Teacher | Manage learning content, assessments, grading, attendance, announcements, goals and interventions for assigned groups. | Currently assigned groups and authorised academic records. |
| Academy Administrator | Manage Academy accounts, academic structure, enrolments, groups, reports, settings and operational oversight. | Assigned institution only. |
| Platform Administrator | Manage platform configuration, institution provisioning, platform security and controlled administrator provisioning. | Platform functions within explicit authority; no automatic unrestricted access to student academic records. |
| Email Delivery Service | Deliver activation, recovery, security and configured notification messages. | Receives only the minimum message and recipient information required. |
| YouTube Video Service | Deliver embedded recorded learning content. | External video availability and content remain subject to provider and content-owner conditions. |

A single user account may hold multiple roles. The user selects an active role after sign-in and may switch between assigned roles without signing out. Role switching changes the active interface context but never bypasses backend permission checks.

### 2.4 Operating environment

The product shall be a responsive web application accessible through supported modern desktop and mobile browsers. The initial compatibility target includes Chrome on desktop and Android, Microsoft Edge on desktop, Firefox on desktop, Safari on macOS and iOS, and modern mobile browsers.

The MVP interface language is English. Learning content may be supplied in other languages. Interface text should be separated from application logic to support possible future localisation.

The application must be usable on mobile devices and slower network connections. Full offline course access and advanced offline synchronisation are outside the MVP.

### 2.5 Design and implementation constraints

These are requirements constraints, not decisions about a particular framework or vendor:

- Access control must be enforced on the server and data-access layers, not only in the user interface.
- Institutional, course, group and student-record boundaries must be preserved.
- Sensitive personal information, academic records and uploaded files must be protected.
- Credentials, secrets, private student records and exploitable operational details must not be committed to public project documentation or source control.
- Development, staging and production environments must be separated.
- Database changes must use controlled migrations with an appropriate rollback/recovery approach.
- The application must be maintainable, testable, documented and version controlled.
- Real student records must not be used in development or demonstration environments.
- The selected technology stack and service providers remain subject to technical evaluation and a recorded decision.

### 2.6 Assumptions and dependencies

The current requirements assume:
- Thuto Academy initially operates one institution in the LMS.
- The first supported academic levels are Grades 10 and 11.
- The first supported subjects are Mathematics and Physical Sciences.
- Academy Administrators register students and teachers; public self-registration is not part of the MVP.
- Learning delivery is primarily asynchronous.
- YouTube is the primary recorded-video provider for the MVP.
- Email delivery is available for account activation, recovery, security and configured notifications.
- The Academy will define academic and administrative policies that remain open in the discovery record.
- Hosting, database, storage, email and monitoring services will be selected after technical and cost evaluation.
- Legal and privacy obligations will be reviewed against applicable South African requirements before production processing of learner information.

## 3. Scope Definition

### 3.1 Included in the MVP

The MVP includes account management for students, teachers and administrators; secure authentication, activation, password reset, student account recovery and administrator MFA; multiple roles and session management; student records and placement; academic structure and course versions; groups, teacher assignment, enrolment and transfers; modules, lessons and resources; assignments, quizzes and question banks; submissions, grading and appeals; progress, goals and interventions; sessions and attendance; announcements and notifications; reports and controlled imports/exports; audit, support and settings; and the security, privacy, backup, recovery, accessibility, performance and maintainability controls specified in this SRS.

### 3.2 Excluded from the MVP

The following are explicitly excluded:
- official school promotion, retention or grade-progression decisions;
- native Android or iOS applications;
- built-in live video conferencing;
- parent/guardian portal or parent/guardian login;
- AI tutor;
- public student or administrator self-registration;
- self-service onboarding of additional institutions;
- full multi-tenant administration and institution subscription management;
- complex subscriptions and billing;
- advanced offline course access and full offline synchronisation;
- central Academy timetable management;
- automated teacher rotation, preference-based allocation or stable-matching allocation;
- WhatsApp notifications;
- direct student-to-teacher messaging;
- automated certificate generation and verification;
- additional video providers beyond YouTube;
- additional interface languages;
- student MFA as an MVP requirement; and
- automated academic completion criteria.

Future reconsideration requires validated needs, policy review, impact assessment and formal change approval.

### 3.3 Academic authority boundary

The LMS records supplementary academic activity and Academy placement. It shall not decide whether a learner is officially promoted or retained by their school, represent Academy assessment outcomes as official school progression decisions or qualifications, or replace the learner's school as the authority for official grade progression.

## 4. System Features and Functional Requirements

The detailed normative functional requirements are reproduced below from the functional-requirements catalogue. Their identifiers, priorities, actors and acceptance criteria are retained. The detailed FR catalogue remains a controlled source document; changes must be reconciled across this SRS and its source artefact.

### 4.1 User and Account Management

#### FR-001: Create Student Account

- **Requirement:** The system shall allow an authorised Academy Administrator to create a student account using required student information.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Only an Academy Administrator authorised for the institution can create the account.
  - Required fields are validated before creation.
  - The system assigns a unique internal user identifier.
  - The student is assigned or recorded with a unique Academy student number.
  - Potential duplicate records are flagged for administrator investigation.
  - Potential duplicates are not automatically merged.
  - A new account remains pending activation until the activation process is completed.
  - Account creation is recorded in the audit history.

#### FR-002: Create Teacher Account

- **Requirement:** The system shall allow an authorised Academy Administrator to create teacher accounts for the institution.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Required teacher information is validated.
  - The account receives a unique internal user identifier.
  - An institutional staff number may be recorded where applicable.
  - Potential duplicate records are flagged for review.
  - The account remains pending activation until securely activated.
  - The creation action is audited.

#### FR-003: Provision Administrator Accounts

- **Requirement:** The system shall support controlled provisioning of Academy Administrator and Platform Administrator accounts.
- **Priority:** Must
- **Actor:** Platform Administrator / authorised provisioning process
- **Acceptance criteria:**
  - There is no public administrator registration.
  - Platform Administrator accounts are created only through controlled initial setup or authorised provisioning.
  - Platform Administrators can create or deactivate Academy Administrator accounts within platform authority.
  - Administrator provisioning and permission changes are audited.
  - The system does not grant unrestricted student-record access merely because a user has a Platform Administrator role.

#### FR-004: Maintain User Profiles

- **Requirement:** The system shall allow users and authorised administrators to view and update profile fields according to role-based permissions.
- **Priority:** Must
- **Actor:** Student, Teacher, Academy Administrator, Platform Administrator
- **Acceptance criteria:**
  - Users can view their permitted profile information.
  - Students can update permitted contact details.
  - Student number, identity-related information and academic placement are controlled by authorised Academy Administrators.
  - Emergency contact information is collected and exposed only where necessary and authorised.
  - Changes to important profile fields record the previous value, new value, actor and timestamp.
  - Profile access follows institutional and role permissions.

#### FR-005: Verify Changed Email Address

- **Requirement:** The system shall require verification of a replacement email address before it becomes the user's active verified email address.
- **Priority:** Must
- **Actor:** User / system
- **Acceptance criteria:**
  - A verification process is sent to the proposed new address.
  - The new address is not treated as verified before successful verification.
  - After confirmation, the new address becomes the active authentication address.
  - The previous verified address is retained only in restricted audit history according to the retention policy.
  - The previous address can no longer authenticate after the change is completed.
  - The change and verification outcome are audited.

#### FR-006: Detect Potential Duplicate Accounts

- **Requirement:** The system shall identify potential duplicate student or staff records for authorised administrative review.
- **Priority:** Must
- **Actor:** System / Academy Administrator
- **Acceptance criteria:**
  - The system can flag possible matches using configured identifying fields.
  - A possible match is presented for investigation rather than silently merged or automatically deleted.
  - An authorised administrator decides the appropriate action.
  - Any approved merge requires explicit confirmation and preserves relevant academic history.
  - The merge records the actor, date and reason.

#### FR-007: Deactivate User Account

- **Requirement:** The system shall allow an authorised administrator to deactivate a user account within their authority.
- **Priority:** Must
- **Actor:** Academy Administrator / Platform Administrator
- **Acceptance criteria:**
  - The account can be changed from Active to Deactivated by an authorised administrator.
  - A deactivated user cannot sign in or continue using active sessions.
  - Existing academic, teaching, administrative and audit records are preserved according to policy.
  - The action records actor, timestamp and reason.
  - Deactivation does not perform ordinary permanent deletion of the account.

#### FR-008: Reactivate User Account

- **Requirement:** The system shall allow an authorised administrator to reactivate a previously deactivated account.
- **Priority:** Must
- **Actor:** Academy Administrator / Platform Administrator
- **Acceptance criteria:**
  - Only an administrator with authority over the account can reactivate it.
  - The account returns to an eligible active state.
  - Reactivation does not erase prior deactivation history.
  - The actor, timestamp and reason are recorded.
  - Platform Administrator recovery follows a controlled process that preserves platform administration capability.

#### FR-009: Administer Student Account Recovery

- **Requirement:** The system shall provide an authorised, auditable account-recovery process for students who cannot access their verified email account.
- **Priority:** Must
- **Actor:** Student / Academy Administrator
- **Acceptance criteria:**
  - The administrator follows an approved identity-verification procedure.
  - The system provides a secure, time-limited recovery process.
  - The student establishes their own new password.
  - Administrators cannot view or set a student's permanent password.
  - Recovery actions and outcomes are audited.
  - The process does not bypass normal authentication safeguards.

### 4.2 Authentication and Access Control

#### FR-010: Authenticate Users

- **Requirement:** The system shall authenticate users using their verified email address and password.
- **Priority:** Must
- **Actor:** Student, Teacher, Academy Administrator, Platform Administrator
- **Acceptance criteria:**
  - Valid credentials allow access according to the account's status and permissions.
  - Invalid credentials do not grant access.
  - Deactivated accounts cannot authenticate.
  - Login responses do not disclose whether a particular email address is registered.
  - Authentication events are recorded as required by the security audit policy.

#### FR-011: Activate Accounts Securely

- **Requirement:** The system shall allow a newly registered user to activate an account through a secure, time-limited activation process.
- **Priority:** Must
- **Actor:** Student / Teacher / system
- **Acceptance criteria:**
  - Activation instructions are sent through an approved contact channel.
  - Activation tokens are time-limited and cannot be reused after successful activation.
  - The user establishes their own password during activation.
  - The account changes from Pending Activation to Active only after successful completion.
  - Expired or invalid activation attempts are rejected and can be safely restarted.

#### FR-012: Reset Password

- **Requirement:** The system shall allow users to request a secure password reset using their verified email address.
- **Priority:** Must
- **Actor:** User
- **Acceptance criteria:**
  - The reset process does not reveal whether an email address exists.
  - Reset links or tokens are time-limited and single-use.
  - The user chooses a new password.
  - A successful reset invalidates the reset token and relevant compromised sessions as defined by the security policy.
  - The password reset event is recorded and a security notification is issued through an appropriate verified channel.

#### FR-013: Enforce Role-Based Permissions

- **Requirement:** The system shall enforce permissions according to the user's assigned roles, institution, group responsibilities and active account status.
- **Priority:** Must
- **Actor:** System
- **Acceptance criteria:**
  - Students access only their own permitted records and current course activities.
  - Teachers access only authorised groups and the records needed for their responsibilities.
  - Academy Administrators access administrative functions within their assigned institution.
  - Platform Administrators access platform-level functions within their authority.
  - Unauthorised requests are rejected by the server, even if a user attempts to bypass the interface.
  - Permission checks apply to viewing, creating, updating, exporting and deleting or archiving data.

#### FR-014: Support Multiple Roles

- **Requirement:** The system shall allow one user account to hold more than one authorised role.
- **Priority:** Must
- **Actor:** Platform Administrator / Academy Administrator
- **Acceptance criteria:**
  - An authorised administrator can assign or revoke roles within their authority.
  - A user can hold combinations such as Teacher and Academy Administrator where authorised.
  - Role assignment changes are audited.
  - A user cannot grant roles to themselves.

#### FR-015: Switch Active Role

- **Requirement:** The system shall allow a user with multiple roles to select and switch their active role without signing out.
- **Priority:** Must
- **Actor:** Multi-role user
- **Acceptance criteria:**
  - The user selects an available assigned role after signing in.
  - The active role is clearly displayed.
  - Navigation and available actions reflect the active role.
  - Switching roles does not grant permissions the user does not possess.
  - Server-side permission checks remain effective after each switch.
  - Role switching is recorded where required by the audit policy.

#### FR-016: Enforce Institutional Boundaries

- **Requirement:** The system shall restrict institution-scoped data and operations to users authorised for the relevant institution.
- **Priority:** Must
- **Actor:** System
- **Acceptance criteria:**
  - Academy Administrators can manage only their assigned institution.
  - Teachers can access only authorised groups within their institution.
  - Students can access only their own permitted records and enrolments.
  - Cross-institution requests are rejected unless an explicitly authorised platform function permits them.
  - Relevant denied cross-boundary access attempts are logged.
  - Interface restrictions are backed by server-side and data-access controls.

#### FR-017: Require Administrator Multi-Factor Authentication

- **Requirement:** The system shall require multi-factor authentication for administrator accounts.
- **Priority:** Must
- **Actor:** Academy Administrator / Platform Administrator
- **Acceptance criteria:**
  - An administrator cannot complete sign-in without the required configured second factor.
  - Enrolment, recovery and changes to MFA settings follow an authorised process.
  - MFA configuration changes are audited.
  - Teacher MFA may be supported as an optional capability.
  - Student MFA is not required for the MVP.

#### FR-018: Manage User Sessions

- **Requirement:** The system shall allow users to review and terminate their active sessions.
- **Priority:** Must
- **Actor:** Authenticated user / authorised administrator
- **Acceptance criteria:**
  - Users can view active sessions with available device/browser information and approximate last activity.
  - Users can terminate an individual session or other sessions.
  - Users can sign out of the current session.
  - Administrators can revoke sessions within their authority.
  - Session termination prevents further use of the terminated session.
  - Account deactivation revokes active sessions.

#### FR-019: Apply Failed-Login Protection

- **Requirement:** The system shall apply protective controls to repeated or suspicious authentication attempts.
- **Priority:** Must
- **Actor:** System
- **Acceptance criteria:**
  - Repeated failures trigger rate limiting or progressive delays.
  - Temporary restrictions are preferred over permanent lockout solely due to failed attempts.
  - Login responses do not reveal whether an account exists.
  - Suspicious activity can trigger a security notification.
  - Relevant security events are logged without recording passwords or secrets.

#### FR-020: Notify Users of Important Security Events

- **Requirement:** The system shall issue appropriate security notifications for important account-security events.
- **Priority:** Must
- **Actor:** System
- **Acceptance criteria:**
  - Notifications are supported for password changes, email changes, MFA changes, account recovery and relevant new or suspicious sign-ins.
  - Notifications use an appropriate verified channel where available.
  - Notifications do not contain passwords, reset tokens or other secrets.
  - Notification outcomes are recorded where appropriate.

### 4.3 Student Management

#### FR-021: View Student Directory

- **Requirement:** The system shall allow authorised Academy Administrators to view and search student records within their institution.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Administrators can locate students using permitted identifiers such as student number or name.
  - Results are restricted to the administrator's institution.
  - Access to sensitive fields follows role permissions.
  - Students and teachers cannot use the administrative directory to access unauthorised student records.

#### FR-022: View Student Academic Profile

- **Requirement:** The system shall provide an authorised view of a student's academic profile and permitted history.
- **Priority:** Must
- **Actor:** Student / assigned Teacher / Academy Administrator
- **Acceptance criteria:**
  - Students can view their own permitted academic information.
  - Teachers can view relevant information for currently assigned groups.
  - Academy Administrators can view institution-wide records within their authority.
  - Previous teacher access is removed after group reassignment unless separately authorised.
  - Access to emergency contact and other restricted information is limited to authorised roles.

#### FR-023: Maintain Academic Placement

- **Requirement:** The system shall allow an authorised Academy Administrator to record and update a student's current academic placement.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Placement may identify grade level and relevant academic context.
  - The system records who changed the placement and when.
  - Placement changes do not automatically create enrolments or determine official school progression.
  - The system does not represent Thuto Academy as the authority for official promotion or retention.

#### FR-024: View Student Enrolment History

- **Requirement:** The system shall maintain and display the permitted history of a student's course enrolments and group memberships.
- **Priority:** Must
- **Actor:** Student / authorised Teacher / Academy Administrator
- **Acceptance criteria:**
  - History identifies relevant courses, groups, states and effective dates.
  - Students can view their permitted own history.
  - Teachers see history relevant to their authorised responsibilities.
  - Academy Administrators can review institution-level enrolment history.
  - Removal, transfer, suspension, completion, restoration and reopening events remain distinguishable.

### 4.4 Course and Subject Management

#### FR-025: Create and Maintain Courses

- **Requirement:** The system shall allow an authorised Academy Administrator to create, edit and archive courses.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - A course can be associated with an approved subject and grade level.
  - Required course information is validated.
  - A course can be made available for group creation and enrolment.
  - Archiving a course does not silently delete its academic history.
  - Course changes are recorded where required.

#### FR-026: Manage Subjects and Grade Levels

- **Requirement:** The system shall allow authorised administrators to manage the subjects and grade levels offered by the Academy.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - The initial supported grades include Grades 10 and 11.
  - The initial supported subjects include Mathematics and Physical Sciences.
  - Courses can be associated with the appropriate subject and grade.
  - Subject and grade changes do not silently alter historical academic records.

#### FR-027: Manage Academic Years and Terms

- **Requirement:** The system shall allow an authorised Academy Administrator to define academic years and terms.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Administrators can create and maintain academic-year and term records.
  - Courses and groups can be associated with an academic year.
  - Assessments, attendance and reports can be organised by relevant academic period.
  - Historical records remain accessible according to permissions after a period ends.

#### FR-028: Manage Course Versions

- **Requirement:** The system shall preserve identifiable versions of published course structures when structural changes are made.
- **Priority:** Must
- **Actor:** Academy Administrator / authorised content manager
- **Acceptance criteria:**
  - Published structural changes create a traceable course version.
  - Relevant changes identify the actor and timestamp.
  - Historical versions can be inspected by authorised staff.
  - Student progress and assessment history remain associated with the applicable course version.
  - A change does not silently invalidate existing progress.

#### FR-029: Control Course-Version Adoption by Group

- **Requirement:** The system shall allow an Academy Administrator to control when an existing group adopts a published course version.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Publishing a new course version does not automatically change every existing group.
  - An administrator can select the version adopted by a group.
  - The group's active course version is identifiable.
  - Adoption records the actor and timestamp.
  - Existing submissions, grades, feedback and progress are preserved.

### 4.5 Enrolment and Group Management

#### FR-030: Create Course Groups

- **Requirement:** The system shall allow an authorised Academy Administrator to create groups within a course.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Each group belongs to exactly one course.
  - A course can contain multiple groups.
  - Group identity and relevant academic period are recorded.
  - Group creation is limited to the administrator's institution.

#### FR-031: Assign Teacher to Group

- **Requirement:** The system shall allow an authorised Academy Administrator to assign one teacher to a group in the initial operating model.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - The assigned teacher is an active, eligible teacher in the institution.
  - The teacher receives access to the assigned group's permitted management functions.
  - Unassigned teachers cannot manage that group.
  - Assignment and reassignment are recorded.

#### FR-032: Replace Group Teacher

- **Requirement:** The system shall allow an authorised Academy Administrator to replace a group's assigned teacher without recreating the group.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - The group and its student membership remain intact.
  - Assignments, submissions, grades, feedback, attendance and learning history are preserved.
  - The replacement teacher receives the required group-management access.
  - The previous teacher loses access unless separately authorised.
  - Historical actions remain attributed to the original actor.
  - The replacement is audited.

#### FR-033: Enrol Student in Course

- **Requirement:** The system shall allow an authorised Academy Administrator to enrol a registered student in a course.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Only an existing eligible student account can be enrolled.
  - Enrolment is distinct from account registration.
  - The enrolment is associated with the correct course and institution.
  - The initial enrolment state is recorded.
  - The action is audited.
  - Students cannot self-enrol in the MVP.

#### FR-034: Assign Student to Group

- **Requirement:** The system shall allow an authorised Academy Administrator to assign an enrolled student to a group within the relevant course.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - A student can belong to only one group per course at a time.
  - A student may belong to different groups across different courses.
  - Group membership is limited to the student's relevant course enrolment.
  - The effective membership and actor are recorded.

#### FR-035: Transfer Student Between Groups

- **Requirement:** The system shall allow an authorised Academy Administrator to transfer a student from one group to another within the same course.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - The previous group membership is ended and the destination membership is recorded.
  - Previous submissions, marks, feedback and completed-lesson history are preserved.
  - The student cannot access future activities belonging to the previous group after transfer.
  - The student receives access to available destination-group activities according to permissions.
  - The transfer does not expose other students' private records.
  - The transfer is audited.

#### FR-036: Manage Enrolment State

- **Requirement:** The system shall allow authorised Academy Administrators to manage enrolment states.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Supported states are Active, Archived, Suspended, Completed and Removed.
  - Active enrolments allow permitted current learning activities.
  - Archived and Completed enrolments provide permitted read-only access and prohibit new interactive activities.
  - Suspended enrolments restrict access to course materials and activities while preserving records.
  - Removed enrolments revoke the course association and access and do not provide archived access.
  - Each state change records actor, timestamp and reason where required.
  - Backend access controls enforce the state.

#### FR-037: Restore Archived or Completed Enrolment

- **Requirement:** The system shall allow an authorised Academy Administrator to restore an Archived enrolment or reopen a Completed enrolment to Active.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Only authorised administrators can perform the restoration or reopening.
  - Existing historical records are preserved.
  - The resulting state and effective date are recorded.
  - The actor, timestamp and reason are audited.
  - A Removed enrolment is not treated as an Archived enrolment and cannot be restored through this workflow.

#### FR-038: Suspend and Reactivate Enrolment

- **Requirement:** The system shall allow an authorised Academy Administrator to suspend an enrolment and later reactivate it.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - A suspended enrolment blocks course materials and activities.
  - Academic history and submissions are preserved.
  - Reactivation restores access according to the enrolment and group permissions.
  - Suspension and reactivation record actor, timestamp and reason.

#### FR-039: Remove Incorrect Enrolment

- **Requirement:** The system shall allow an authorised Academy Administrator to remove an incorrect enrolment association.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - A reason is required.
  - Access through the removed course association is revoked.
  - The student account and unrelated academic records are not deleted.
  - The removed association is not retained as an archived course-access entitlement.
  - The action is recorded in the audit history.
  - Record retention follows the approved policy.

#### FR-040: Complete Enrolment Manually

- **Requirement:** The system shall allow an authorised Academy Administrator to mark an enrolment as Completed after confirming the applicable Academy course requirements.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Completion is an explicit administrative action in the MVP.
  - The system does not automatically infer official school promotion or retention.
  - A completed enrolment provides permitted read-only access.
  - New submissions and assessment attempts are blocked.
  - The completion action is audited.

### 4.6 Learning Content Management

#### FR-041: Manage Course Modules

- **Requirement:** The system shall allow authorised teachers to create, edit, reorder and manage modules for their assigned groups or authorised course content.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - Modules belong to the relevant course structure.
  - Teachers cannot modify content outside their authority.
  - Modules can be prepared before publication.
  - Module order is reflected in the student learning interface.
  - Relevant changes are traceable.

#### FR-042: Manage Lessons

- **Requirement:** The system shall allow authorised teachers to create, edit, reorder, draft, publish and archive lessons within authorised modules.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - Lessons belong to a module.
  - Draft lessons are not visible to students.
  - Published lessons are visible only to students with the required enrolment and group access.
  - Lesson ordering is reflected in the student interface.
  - Archiving or changing a lesson does not silently delete related learning history.

#### FR-043: Manage Learning Resources

- **Requirement:** The system shall allow authorised teachers to add and manage supported learning resources within lessons.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - Supported resources include PDF files, text materials, images/diagrams, worksheets/exercises and recorded-video links.
  - Resource title and relevant descriptive information can be recorded.
  - Resources are associated with the correct lesson and course context.
  - Students can access resources only when authorised and when the relevant lesson is available.
  - Resource changes preserve relevant history.

#### FR-044: Embed YouTube Lessons

- **Requirement:** The system shall allow authorised teachers to add supported YouTube video links for embedding within lessons.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - Standard YouTube and supported embed URLs are accepted.
  - The system validates the link format before saving or publishing.
  - Video title and description can be provided.
  - Videos are displayed within the relevant lesson when embedding is permitted.
  - Unavailable or embedding-disabled videos produce a helpful message.
  - Video access follows the lesson's group and enrolment permissions.
  - Other video providers are outside the MVP.

#### FR-045: Schedule Lesson Availability

- **Requirement:** The system shall allow authorised teachers to publish lessons immediately or schedule their publication and, where configured, unpublication.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - A lesson can be published immediately or assigned a future publication date and time.
  - An optional unpublication date and time can be configured.
  - Authorised teachers can amend a schedule before it takes effect.
  - Students cannot access a lesson before publication or after unpublication.
  - Backend access checks enforce availability.
  - Lesson progress and related assessment records are preserved when availability ends.

#### FR-046: Version Learning Resources

- **Requirement:** The system shall create a new identifiable version when an existing learning resource is replaced or materially updated.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - The current resource version is identifiable.
  - Previous versions remain inspectable by authorised staff according to retention policy.
  - Each version records relevant actor and timestamp information.
  - The system can identify which version was available during a relevant period.
  - Existing submissions and learning records are not silently rewritten by resource replacement.

#### FR-047: Record Lesson Completion

- **Requirement:** The system shall allow students to mark an available lesson as completed and maintain their lesson-completion history.
- **Priority:** Must
- **Actor:** Student
- **Acceptance criteria:**
  - Only an authorised student can update their own completion status.
  - Completion is recorded against the relevant lesson and course context.
  - Teachers can view completion for their assigned groups.
  - Students can view their own completion history.
  - Viewing a lesson or video alone does not automatically prove understanding or assessment mastery.

### 4.7 Assessment and Question Management

#### FR-048: Create Assignment

- **Requirement:** The system shall allow authorised teachers to create assignments for their assigned groups.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - The assignment is associated with the correct course and group.
  - The teacher can provide instructions, marks and relevant availability or deadline settings.
  - Draft assignments are not available to students.
  - Published assignments are visible only to eligible students in the assigned group.
  - Assignment creation and publication are traceable.

#### FR-049: Create Quiz

- **Requirement:** The system shall allow authorised teachers to create quizzes for their assigned groups.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - A quiz contains configured questions and marking rules.
  - A quiz can be saved as a draft before assignment.
  - A quiz can be allocated to an authorised group through a separate assessment instance.
  - Student attempts and results are associated with the allocated instance, not merely the reusable quiz content.

#### FR-050: Manage Question Bank

- **Requirement:** The system shall allow teachers to create, edit, organise and manage questions in their authorised question banks.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - Supported MVP question types include single-answer multiple choice, multiple select, true/false, short text, numerical and long written response.
  - Questions can be categorised by subject, grade, topic, difficulty and question type.
  - Teachers can configure marks and applicable partial-credit rules.
  - Teachers can manage their own questions.
  - Existing assessments retain the question versions with which they were created or assigned.

#### FR-051: Share Questions and Quizzes

- **Requirement:** The system shall allow authorised Thuto Academy teachers to share selected question and quiz content with other authorised teachers in the same institution.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - Only authenticated, authorised teachers in the institution can access shared content.
  - Teachers can reuse shared content as-is or create an independent copy for customisation.
  - The Academy Administrator can oversee shared content.
  - Sharing does not grant access to another teacher's student attempts, submissions or grades.
  - Sharing and relevant content ownership are traceable.

#### FR-052: Version Shared Assessment Content

- **Requirement:** The system shall preserve versions of quiz and question content when edits are made after publication or sharing.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - An edit creates a new identifiable version where the content is already in use.
  - Existing assessment instances remain associated with their selected version.
  - New uses can select the latest available version.
  - Attempts, marks and feedback remain associated with the version used.
  - The version history identifies relevant changes and actors.

#### FR-053: Create Independent Assessment Instance

- **Requirement:** The system shall create a separate assessment instance when a teacher allocates or reuses a quiz for a group.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - The instance identifies the target group, availability, deadlines and assessment settings.
  - Student attempts, submissions, grades and feedback are independent for each instance.
  - Reusing a quiz does not expose another group's student records.
  - The instance retains the quiz/question version selected by the teacher.

#### FR-054: Configure Assessment Rules

- **Requirement:** The system shall allow authorised teachers to configure assessment availability and attempt rules for their assigned groups.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - Teachers can configure opening and closing dates, deadlines and time limits where applicable.
  - Teachers can configure permitted attempts.
  - Teachers can configure late-submission acceptance.
  - Teachers can configure post-submission review and answer/feedback visibility.
  - Teachers can configure grade-release behaviour.
  - The system enforces the saved configuration for eligible students.
  - Changes to a published assessment preserve the version and history relevant to existing attempts.

#### FR-055: Configure Question Randomisation

- **Requirement:** The system shall allow a teacher to enable or disable supported question and answer-option randomisation for a quiz.
- **Priority:** Should
- **Actor:** Teacher
- **Acceptance criteria:**
  - Question randomisation can be enabled or disabled for an assessment.
  - Answer options can be shuffled where appropriate.
  - Questions may be selected from the teacher-managed question bank where configured.
  - Each attempt records the exact question and answer order presented.
  - Marking rules remain consistent.
  - Questions that depend on a fixed sequence are not incorrectly shuffled.

### 4.8 Submissions and Grading

#### FR-056: Submit Assignment

- **Requirement:** The system shall allow an eligible student to submit an assignment for their currently authorised group.
- **Priority:** Must
- **Actor:** Student
- **Acceptance criteria:**
  - Only students with an eligible active enrolment and group membership can submit.
  - The system records the submission content and timestamp.
  - The student receives confirmation of successful submission.
  - The student can view their own submission status and history.
  - A student cannot view another student's submission.

#### FR-057: Attach Multiple Submission Files

- **Requirement:** The system shall allow students to attach multiple permitted files to an assignment submission.
- **Priority:** Must
- **Actor:** Student
- **Acceptance criteria:**
  - PDF and image attachments are supported for the MVP.
  - File count, size and type restrictions are enforced.
  - Uploads are validated before being accepted.
  - Attachments remain associated with the correct submission and submission version.
  - Only the student and authorised staff can access the attachments.
  - Teachers can securely view or download attachments for their assigned groups.

#### FR-058: Support Assignment Resubmissions

- **Requirement:** The system shall support additional assignment submissions when the assignment's resubmission policy permits them.
- **Priority:** Must
- **Actor:** Student / Teacher
- **Acceptance criteria:**
  - The assignment's configured policy determines whether resubmission is allowed.
  - Each submission version is preserved with its timestamp.
  - Teachers can review the submission history.
  - Marks and feedback remain linked to the relevant submission version.
  - A later submission does not silently overwrite the historical record.

#### FR-059: Accept and Identify Late Submissions

- **Requirement:** The system shall enforce the assignment's configured late-submission policy.
- **Priority:** Must
- **Actor:** Student / system
- **Acceptance criteria:**
  - The system compares submission time with the applicable deadline.
  - Late submissions are accepted or rejected according to the configured policy.
  - Accepted late submissions are clearly identified as late.
  - Any applicable penalty follows an Academy-approved policy and configured teacher authority.
  - Deadline extensions are reflected in the student's applicable deadline.
  - Late handling is recorded with the submission history.

#### FR-060: Request Assignment Extension

- **Requirement:** The system shall allow a student to request an extension for an eligible assignment.
- **Priority:** Must
- **Actor:** Student
- **Acceptance criteria:**
  - The student can submit a reason for the request.
  - The request is associated with the relevant assignment and student.
  - The student can view the request status.
  - The request does not change the deadline unless approved by an authorised person.
  - The request and its timestamp are retained.

#### FR-061: Review Assignment Extension Request

- **Requirement:** The system shall allow an authorised teacher or Academy Administrator to approve or reject an assignment extension request within their authority.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - The reviewer can inspect the request and its reason.
  - The decision is recorded with reviewer, timestamp and reason.
  - An approved extension changes only the applicable student's deadline.
  - An authorised Academy Administrator can override a decision where permitted.
  - The student is informed of the outcome.
  - Decisions and revised deadlines are auditable.

#### FR-062: Save and Resume Quiz Attempts

- **Requirement:** The system shall automatically save quiz answers and allow eligible students to resume unfinished attempts while the attempt remains valid.
- **Priority:** Must
- **Actor:** Student / system
- **Acceptance criteria:**
  - Answers are saved as the student works.
  - The interface indicates saved, pending synchronisation or failed status.
  - The latest successfully saved answers are preserved.
  - An eligible unfinished attempt can be resumed while permitted by availability and attempt rules.
  - Connectivity interruptions do not cause already saved answers to be silently discarded.
  - The system avoids creating duplicate attempts through repeated submission requests.

#### FR-063: Enforce Quiz Time Limits and Automatic Submission

- **Requirement:** The system shall enforce configured quiz time limits and automatically submit an attempt when its permitted time expires, where automatic submission is configured.
- **Priority:** Must
- **Actor:** System / Student
- **Acceptance criteria:**
  - The student is warned before the configured time expires where the interface permits.
  - The attempt is submitted according to the configured expiry behaviour.
  - The latest successfully saved answers are preserved.
  - The submission timestamp and attempt status are recorded.
  - Connectivity interruptions and exceptional cases can be reviewed by authorised staff.
  - Any authorised adjustment is recorded with a reason.

#### FR-064: Handle Quiz Deadline Interruptions

- **Requirement:** The system shall preserve available attempt evidence and support authorised review when a connectivity interruption affects a quiz near its deadline.
- **Priority:** Must
- **Actor:** System / Teacher / Academy Administrator
- **Acceptance criteria:**
  - The system preserves the last successfully synchronised answers.
  - Interruption or synchronisation information is recorded where technically available.
  - The system does not silently extend the deadline.
  - An authorised teacher or administrator can review the circumstances.
  - Any extension or additional attempt is explicitly authorised and audited.

#### FR-065: Enforce Quiz Attempt Limits

- **Requirement:** The system shall enforce the configured maximum number of quiz attempts.
- **Priority:** Must
- **Actor:** System
- **Acceptance criteria:**
  - The system counts attempts according to the assessment policy.
  - A student cannot start another attempt after the limit is exhausted.
  - An authorised teacher can grant an additional attempt for an assigned student.
  - An Academy Administrator can override where authorised.
  - The reason, actor and timestamp for an exception are recorded.
  - Previous attempts, grades and feedback are preserved.

#### FR-066: Automatically Grade Objective Questions

- **Requirement:** The system shall automatically grade supported objective question types using the configured answer key and marking rules.
- **Priority:** Must
- **Actor:** System
- **Acceptance criteria:**
  - Supported objective types include single-answer multiple choice, multiple select, true/false and configured numerical answers.
  - Marks are calculated using the question's configured marking rules.
  - Ungraded or unanswered work is not silently treated as a released zero score.
  - The system preserves the student's original response.
  - The calculated result is available according to the configured grade-release policy.

#### FR-067: Manually Grade Written Responses

- **Requirement:** The system shall allow an authorised teacher to manually grade written responses and uploaded workings.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - Teachers can inspect the student's response and permitted attachments.
  - Teachers can award marks within the configured maximum.
  - Partial marks can be awarded where the marking scheme permits.
  - Teachers can provide feedback.
  - The grade and feedback are associated with the relevant assessment and submission version.
  - The grading action is recorded.

#### FR-068: Override Automatically Calculated Marks

- **Requirement:** The system shall allow an authorised teacher to override an automatically calculated mark with a recorded reason.
- **Priority:** Must
- **Actor:** Teacher / authorised Academy Administrator
- **Acceptance criteria:**
  - The original automatically calculated mark is preserved.
  - The revised mark is validated against the assessment's permitted range.
  - A reason is required.
  - Actor and timestamp are recorded.
  - The resulting grade follows the configured release policy.
  - Relevant student notification is issued when the corrected result becomes available.

#### FR-069: Configure Grade Release

- **Requirement:** The system shall allow authorised teachers to configure when assessment grades and feedback become visible to students.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - Supported release modes include immediate release, release after marking and scheduled release.
  - Unreleased grades and feedback remain hidden from students.
  - Teachers can review results before release where the selected mode requires it.
  - The system makes grades and feedback available at the configured release point.
  - Students receive an appropriate notification when results become available, subject to notification settings.
  - Release events are recorded.

#### FR-070: Request Assessment Result Review

- **Requirement:** The system shall allow a student to request a review of a released assessment result.
- **Priority:** Must
- **Actor:** Student
- **Acceptance criteria:**
  - The student can select an eligible released result and provide a reason.
  - The request is routed to the responsible teacher or authorised review process.
  - The student can view the review status.
  - The request does not itself change the grade.
  - The request and relevant timestamps are preserved.

#### FR-071: Review Assessment Result Appeal

- **Requirement:** The system shall allow the responsible teacher and, where authorised, an Academy Administrator to review an assessment-result dispute.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - The reviewer can inspect the original submission, assessment version, marking and feedback.
  - The reviewer can uphold the original result or authorise a correction within their authority.
  - The original grade and any revised grade are preserved.
  - The decision, reason, reviewer and timestamp are recorded.
  - The student is notified when the decision is released.
  - An Academy Administrator can perform or arrange an independent review where authorised.

#### FR-072: Correct Grade Without Student Appeal

- **Requirement:** The system shall allow an authorised teacher or administrator to correct a grade independently of a student appeal.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - A reason is required for the correction.
  - The original grade and revised grade are both preserved.
  - The actor and timestamp are recorded.
  - The correction is subject to applicable administrative oversight.
  - The student is notified when the corrected result is released.
  - The correction does not erase the original marking history.

#### FR-073: Calculate Assessment Totals and Course Results

- **Requirement:** The system shall calculate assessment totals, percentages and configured overall course results using approved assessment weighting rules.
- **Priority:** Must
- **Actor:** System / authorised teacher
- **Acceptance criteria:**
  - Assessment totals and percentages are calculated from configured marks.
  - Course results use the applicable approved weighting configuration.
  - Ungraded assessments are distinguishable from assessments awarded zero marks.
  - The calculation identifies the applicable assessment and weighting versions.
  - Changes to weighting rules do not silently rewrite historical results.
  - Authorised corrections are recorded with a reason and audit history.
  - Any Academy pass threshold is configurable only after the relevant policy is approved.

### 4.9 Learning Progress and Interventions

#### FR-074: Track Student Learning Progress

- **Requirement:** The system shall track permitted student learning activity and assessment progress within enrolled courses.
- **Priority:** Must
- **Actor:** System
- **Acceptance criteria:**
  - The system records lesson views where supported, lesson completion, assignment and quiz status, and released assessment results.
  - Progress is associated with the relevant student, course, group and course version.
  - Students can view their own progress.
  - Teachers can view progress for currently assigned groups.
  - Academy Administrators can view institution-level progress.
  - Lesson views are not represented as proof of understanding.

#### FR-075: Manage Learning Goals and Targets

- **Requirement:** The system shall allow authorised teachers to set and manage individual or group learning goals.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - Goals can be associated with a student or group and a subject.
  - Teachers can record a target, review progress and update the goal's status or outcome.
  - Students can view their own goals.
  - Teachers can view goals for their assigned groups.
  - Completed or revised goals remain in the permitted history.

#### FR-076: Record Student Support Interventions

- **Requirement:** The system shall allow authorised teachers and Academy Administrators to record academic-support interventions for students.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - An intervention can identify a learning need or subject/topic area.
  - The record can describe support provided, such as additional exercises or supplementary tutoring.
  - The record identifies the responsible staff member and relevant date.
  - Access is limited to authorised staff and permitted student views.
  - Intervention history is preserved according to policy.

#### FR-077: Review Intervention Outcomes

- **Requirement:** The system shall allow authorised staff to review a student's progress after an academic-support intervention.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - Staff can record a follow-up observation or outcome.
  - Relevant assessment or progress information can be considered alongside the intervention record.
  - Earlier intervention records are preserved.
  - The system presents information as support for human judgement and does not automatically label or make consequential decisions about a student.

#### FR-078: Present Learning Analytics

- **Requirement:** The system shall provide role-appropriate learning analytics to help identify learning trends and possible support needs.
- **Priority:** Should
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - Analytics can identify common topic difficulties and assessment-performance trends where data is available.
  - Analytics can summarise lesson engagement and completion.
  - Analytics can help authorised staff identify students who may benefit from support.
  - Analytics can support review of intervention outcomes.
  - Teachers see only authorised group insights; Academy Administrators see permitted institution-level insights.
  - Analytics are informational and do not make automatic promotion, retention, disciplinary or other consequential decisions.

### 4.10 Attendance Management

#### FR-079: Create Learning Session

- **Requirement:** The system shall allow a teacher to create a learning session for an assigned group.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - The session is associated with an authorised group.
  - The teacher can record the session date and relevant session information.
  - The session can identify an applicable delivery context, such as online or in person.
  - The system does not require a central academy timetable.
  - Session creation is traceable.

#### FR-080: Record Session Attendance

- **Requirement:** The system shall allow an authorised teacher to record student attendance against a learning session.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - Supported initial statuses are Present, Absent and Excused.
  - Attendance is recorded against a specific session, student and group.
  - The recording teacher and timestamp are retained.
  - Teachers can record attendance only for authorised groups.
  - Login activity or recorded-video viewing does not automatically count as attendance.

#### FR-081: Correct Attendance Record

- **Requirement:** The system shall allow an authorised teacher to correct a submitted attendance record with a reason.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - The previous attendance value is preserved.
  - A reason is required for the correction.
  - The corrected value, actor and timestamp are recorded.
  - Academy Administrators can review attendance history within their institution.
  - Students can view their own permitted attendance records.

### 4.11 Announcements and Notifications

#### FR-082: Publish Group Announcement

- **Requirement:** The system shall allow an authorised teacher to publish announcements to assigned groups.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - A teacher can publish only to groups they are authorised to manage.
  - An announcement records its author and publication date/time.
  - Students in the target group can view the announcement.
  - Students outside the target group cannot access a restricted group announcement.
  - Announcement history is retained according to policy.

#### FR-083: Publish Academy-Wide Announcement

- **Requirement:** The system shall allow an authorised Academy Administrator to publish announcements to the institution.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - The announcement is limited to the administrator's institution.
  - The author and publication date/time are recorded.
  - Eligible institutional users can view the announcement.
  - Cross-institution publication is not permitted through the academy-level function.

#### FR-084: Provide Private Assessment Feedback

- **Requirement:** The system shall allow an authorised teacher to provide feedback privately on an individual student's submission.
- **Priority:** Must
- **Actor:** Teacher
- **Acceptance criteria:**
  - Feedback is attached to the relevant assessment and submission.
  - The student concerned and authorised staff can view it.
  - Other students cannot view the private feedback.
  - Feedback history is preserved when a submission is resubmitted or a grade is corrected.

#### FR-085: Provide In-Platform Notifications

- **Requirement:** The system shall provide in-platform notifications for relevant learning and account events.
- **Priority:** Must
- **Actor:** System
- **Acceptance criteria:**
  - Supported events include announcements, new assignments/quizzes, upcoming deadlines, submission confirmations, feedback, released grades and relevant course updates.
  - Notifications are delivered only to users entitled to the related information.
  - Users can identify new or unread notifications.
  - Notification links do not bypass normal access checks.

#### FR-086: Provide Email Notifications

- **Requirement:** The system shall send configured email notifications for important learning and account events.
- **Priority:** Must
- **Actor:** System
- **Acceptance criteria:**
  - Supported event categories include important announcements, new assignments/quizzes, deadlines, released grades/feedback and account-related messages.
  - Notifications are sent to appropriate verified addresses.
  - User preferences and Academy-wide notification policies are respected.
  - Emails do not expose another student's private information.
  - Delivery failures can be identified for operational follow-up.
  - WhatsApp notifications are not included in the MVP.

#### FR-087: Manage Notification Preferences

- **Requirement:** The system shall allow users to manage notification preferences that the Academy permits them to control.
- **Priority:** Should
- **Actor:** Student / Teacher / Academy Administrator
- **Acceptance criteria:**
  - Users can view available notification preferences.
  - Students can change eligible personal preferences.
  - Teachers can manage relevant settings within their authority.
  - Academy Administrators can manage institution-wide notification policies.
  - Mandatory account-security or operational messages cannot be disabled where policy requires delivery.

### 4.12 Reporting and Analytics

#### FR-088: View Individual Student Report

- **Requirement:** The system shall provide an individual academic report containing permitted learning and performance information.
- **Priority:** Must
- **Actor:** Student / assigned Teacher / Academy Administrator
- **Acceptance criteria:**
  - The report can include assessment marks, averages, progress, attendance, lesson completion and identified improvement areas where data exists.
  - Students can access only their own report.
  - Teachers can access reports for currently assigned students.
  - Academy Administrators can access reports within their institution.
  - Mathematics and Physical Sciences results are distinguishable.
  - Reports do not claim to represent official school promotion decisions.

#### FR-089: View Group Performance Report

- **Requirement:** The system shall provide authorised teachers and Academy Administrators with group-level performance and attendance reports.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - Reports can summarise group assessment performance and attendance trends.
  - Reports can identify common learning gaps where data is available.
  - Teachers see only their authorised groups.
  - Academy Administrators can view groups within their institution.
  - Student-level details are protected according to role permissions.

#### FR-090: View Subject and Date-Range Reports

- **Requirement:** The system shall allow authorised users to filter academic reports by subject and relevant date range.
- **Priority:** Must
- **Actor:** Teacher / Academy Administrator
- **Acceptance criteria:**
  - Mathematics and Physical Sciences can be reported separately.
  - Reports can be filtered by a selected date range.
  - Results respect academic-year, term, course and group context where applicable.
  - Access restrictions remain in force after filtering.

#### FR-091: Share Authorised Reports with Parent or Guardian

- **Requirement:** The system shall allow authorised staff to share a permitted student report with a parent or guardian through an Academy-approved channel, where sharing is authorised.
- **Priority:** Should
- **Actor:** Academy Administrator / authorised Teacher
- **Acceptance criteria:**
  - The MVP does not provide a parent/guardian account or portal.
  - Only approved report information may be shared.
  - The recipient and sharing authority are verified according to Academy policy.
  - The sharing action is recorded where required.
  - The report does not expose unrelated students' information.

### 4.13 Data Import and Export

#### FR-092: Export Student and Academic Reports

- **Requirement:** The system shall allow authorised users to export reports in PDF and CSV formats according to their permissions.
- **Priority:** Must
- **Actor:** Student / Teacher / Academy Administrator
- **Acceptance criteria:**
  - Students can export only their own permitted reports.
  - Teachers can export reports for assigned groups.
  - Academy Administrators can export institution-level reports.
  - Exported information respects role, institution and group boundaries.
  - Sensitive and bulk administrative exports are audited.
  - Exported files contain only the fields permitted for the requesting user.

#### FR-093: Import Student Records by CSV

- **Requirement:** The system shall allow an authorised Academy Administrator to import student records using an approved CSV template.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - The system provides or documents the required CSV structure.
  - Uploaded files are validated for structure and required fields.
  - Missing, invalid and potential duplicate records are identified.
  - The administrator can preview the proposed import before confirmation.
  - The system reports successful, rejected and skipped records.
  - Existing academic records are not silently overwritten.
  - The import action and outcome are recorded.

#### FR-094: Import Teacher, Group and Enrolment Data

- **Requirement:** The system shall allow an authorised Academy Administrator to import supported teacher, group-membership and enrolment data using approved CSV templates.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Each supported import type has a defined template and validation rules.
  - Referenced users, courses and groups must be valid and within the administrator's institution.
  - Potential duplicates and invalid relationships are identified before confirmation.
  - The administrator can preview the proposed changes.
  - The system reports successful, rejected and skipped records.
  - The import does not silently overwrite existing academic records.
  - Import activity is audited.

### 4.14 Audit, Support and Administration

#### FR-095: Record Audit Events

- **Requirement:** The system shall record significant security, academic and administrative events in an audit history.
- **Priority:** Must
- **Actor:** System
- **Acceptance criteria:**
  - Relevant events record actor, action, target, timestamp and outcome.
  - A reason is recorded for actions that require one.
  - Important changes preserve previous and new values where appropriate.
  - Failed sensitive actions are logged where appropriate.
  - Passwords, tokens, secrets and other authentication credentials are never written to audit records.
  - Ordinary users cannot alter or delete audit history.

#### FR-096: Review Audit History

- **Requirement:** The system shall allow authorised administrators to review audit records within their scope.
- **Priority:** Must
- **Actor:** Academy Administrator / Platform Administrator
- **Acceptance criteria:**
  - Academy Administrators can review relevant events for their institution.
  - Platform Administrators can review platform-level security and operational events within their authority.
  - Access to audit records is itself controlled and may be audited.
  - Audit records cannot be altered through ordinary administrative interfaces.
  - Retention follows the approved policy.

#### FR-097: Submit Technical Support Request

- **Requirement:** The system shall allow students and teachers to report technical problems through an in-platform support process.
- **Priority:** Must
- **Actor:** Student / Teacher
- **Acceptance criteria:**
  - A user can submit a description of a technical problem.
  - The request is associated with the reporting user and relevant context where available.
  - The user can view the status of their own request.
  - Support requests do not expose unrelated users' private records.
  - The submission is timestamped.

#### FR-098: Manage Support Incidents

- **Requirement:** The system shall allow authorised staff to manage support requests and technical incidents through defined statuses.
- **Priority:** Must
- **Actor:** Academy Administrator / Platform Administrator
- **Acceptance criteria:**
  - Supported statuses are Open, In Progress, Resolved and Closed.
  - Authorised staff can assign or update the status and add resolution notes.
  - Incident records retain relevant timestamps and responsible staff.
  - Academy Administrators manage academy-level issues within their institution.
  - Platform Administrators manage platform-level incidents.
  - Users receive appropriate status updates.

#### FR-099: Classify Incident Severity

- **Requirement:** The system shall allow authorised staff to assign and update an incident severity classification.
- **Priority:** Should
- **Actor:** Academy Administrator / Platform Administrator
- **Acceptance criteria:**
  - Supported levels are Critical, High, Medium and Low.
  - The classification reflects the documented incident definitions.
  - Staff can record progress and escalation.
  - Severity changes and significant incident actions are traceable.
  - Response and resolution targets remain subject to an approved operational policy.

#### FR-100: Manage Academy-Level Settings

- **Requirement:** The system shall allow authorised Academy Administrators to manage institution-level operational settings within their authority.
- **Priority:** Must
- **Actor:** Academy Administrator
- **Acceptance criteria:**
  - Administrators can manage permitted academy-level settings such as notification policy and relevant academic configuration.
  - Changes cannot alter platform-wide security settings beyond their authority.
  - Settings apply only to the administrator's institution.
  - Significant changes are audited.

#### FR-101: Manage Platform-Level Settings

- **Requirement:** The system shall allow authorised Platform Administrators to manage platform-level configuration and operational controls.
- **Priority:** Must
- **Actor:** Platform Administrator
- **Acceptance criteria:**
  - Platform functions are restricted to authorised Platform Administrators.
  - Institution-level boundaries remain enforced.
  - Platform administration does not automatically grant unrestricted access to student academic records.
  - Significant platform configuration and permission changes are audited.

## 5. External Interface Requirements

### 5.1 User interface

The LMS shall provide role-appropriate responsive interfaces for Students, Teachers, Academy Administrators and Platform Administrators.

The interface shall identify the signed-in user and active role; display only navigation and actions appropriate to permissions; provide clear validation, save, synchronisation and error feedback; support keyboard navigation and accessible form interaction; present student academic information clearly; distinguish relevant workflow states; and avoid implying that lesson views or engagement indicators prove understanding or mastery.

The user interface is not the security boundary. All protected actions require backend authorisation.

### 5.2 Email interface

The LMS shall integrate with an email delivery service for approved messages, including account activation, password reset and recovery, important security events, configured notifications and other approved operational messages.

The exact email provider, delivery configuration, default notification events and operational limits remain technical/policy decisions. Messages must not expose passwords, tokens or unnecessary personal information.

### 5.3 Recorded-video interface

The MVP shall support embedded YouTube video lessons. The application must handle unavailable, removed, restricted or inaccessible external videos gracefully and must not treat video playback as attendance or proof of learning. External availability, copyright/content ownership and accessibility responsibilities remain subject to policy and provider conditions.

### 5.4 File upload and download interface

The system shall support permitted learning-resource files and multiple assignment-submission attachments, including PDF and image files as specified in the functional requirements.

Final permitted file types, maximum file sizes, maximum file counts and retention periods remain policy/technical dependencies. File handling must follow NFR-SEC-013 and related privacy and integrity requirements. Files must be private by default and downloadable only after user, institution, enrolment and group permissions have been checked.

### 5.5 Import and export interface

The system shall support controlled CSV imports for student, teacher, group and enrolment information and authorised PDF/CSV report exports.

Imports shall include validation, duplicate/conflict identification, preview and explicit confirmation before changes are committed. Invalid or unauthorised rows must be reported without silently overwriting existing academic records. Exports must apply the same role, institution and group permissions as on-screen reports.

### 5.6 Browser and device interface

Browser compatibility and responsive behaviour shall meet NFR-CMP-001 and NFR-CMP-002. The application shall provide a usable experience on supported mobile, tablet and desktop browsers.

## 6. Data Requirements and Business Rules

### 6.1 Principal data categories

| Data category | Representative information | Principal protection/relationship |
|---|---|---|
| Institution | Institution identity, status and configuration | Defines institutional data boundary. |
| User account | Internal identifier, verified email, account status and authentication metadata | Unique identity; credentials protected; no public administrator registration. |
| Role and permission | Assigned roles, active role, permission scope | Server-side enforcement and audit of significant changes. |
| Student profile | Student number, name, contact details and current placement | Restricted personal information; student number unique within Academy policy. |
| Teacher profile | Identity and permitted staff information | Restricted to authorised Academy administration and teaching functions. |
| Academic structure | Grade, subject, course, academic year and term | Historical references preserved. |
| Course version | Version identifier, publication/adoption state and change history | Existing groups do not silently adopt a new version. |
| Group | Course association, academic period and assigned teacher | One course per group; one assigned teacher in the initial model. |
| Enrolment | Student-course association, state and effective history | Distinct from account registration and group membership. |
| Group membership | Student-group association and transfer history | One group per course at a time; history retained. |
| Learning content | Modules, lessons, resources, publication state and versions | Access depends on current permissions and enrolment state. |
| Assessment content | Questions, question-bank items, assignments, quizzes and versions | Shared source content is distinct from group assessment instances. |
| Assessment instance | Group-specific assessment rules and selected content version | Historical attempts remain associated with the applicable version. |
| Submission and attempt | Submitted content, attachments, timestamps, attempt state and history | Integrity, privacy, eligibility and audit requirements apply. |
| Grade and feedback | Marks, grading status, overrides, release state, feedback and correction history | Restricted access; prior values and reasons preserved where required. |
| Progress and intervention | Lesson completion, goals, interventions and outcomes | Engagement is not represented as proof of mastery. |
| Attendance | Learning session, student attendance state and correction history | Attendance is session-based, not inferred from login/video views. |
| Announcement and notification | Audience, message, delivery channel, preference and delivery outcome | Audience and content restricted by permissions. |
| Report and export | Individual/group/subject results and export records | Permissions and external-sharing policy apply. |
| Audit event | Actor, action, target, timestamp, outcome and reason where applicable | Protected against ordinary alteration; secrets excluded. |
| Support incident | Request, severity, status, assignment and resolution history | Access limited to requester and authorised support staff. |
| File metadata | Owner, type, size, storage reference, version and access scope | Private storage, safe handling and authorised download. |

This is a logical data-requirements view, not a physical database schema. Entity relationships, normalisation, indexing and storage technology will be defined during design.

### 6.2 Identity and account rules

- Every user has a unique internal system identifier.
- Each student has a unique Academy student number.
- Verified email addresses are unique for authentication.
- Potential duplicates are flagged for human review; records are not automatically merged.
- Student and teacher accounts are registered by authorised administrators.
- Administrator accounts are provisioned through controlled processes.
- A user may hold multiple roles, but cannot assign roles to themselves.
- Deactivation revokes access and active sessions while preserving records under the approved retention policy.
- Ordinary administrative workflows do not permanently delete user accounts.

### 6.3 Enrolment and group rules

| Enrolment state | Access consequence |
|---|---|
| Active | Access to currently available course materials, lessons and permitted activities. |
| Archived | Permitted read-only access to historical materials and academic history; no new interactive activities. |
| Suspended | Course materials and activities are inaccessible while records are preserved. |
| Completed | Permitted read-only access to historical materials and academic history; no new submissions or assessment attempts. |
| Removed | Course association and access are revoked. It is not an archived entitlement. Student account and unrelated academic records remain. |

Additional rules:
- Registration and enrolment are separate.
- A student may belong to one group per course at a time and may belong to different groups in different courses.
- Each group belongs to exactly one course; a course may contain multiple groups.
- The initial operating model assigns one teacher to each group.
- Teacher replacement preserves group membership and academic history; the previous teacher loses access unless separately authorised.
- Group transfers preserve prior academic history but end access to the previous group's future activities.
- Completed enrolment is marked manually by an authorised administrator after confirming Academy course requirements.
- Restoration, reopening, suspension, reactivation and removal actions require appropriate audit history and reasons where specified.

### 6.4 Assessment and academic-record rules

- Question-bank content, assessment instances and student attempts are distinct records.
- Reusing a shared quiz creates an independent assessment instance for the receiving group.
- Existing assessment instances retain the content versions originally selected.
- Quiz attempts autosave and may be resumed only while the attempt remains valid and available.
- A connectivity interruption does not silently extend an assessment deadline.
- Configured attempt limits are enforced; authorised exceptions require a reason and audit record.
- Automatic marks may be overridden only by an authorised marker, with the required reason and history.
- Ungraded assessments are distinct from assessments awarded zero marks.
- Result calculations use configured marks and approved weighting rules.
- Historical results remain traceable to the assessment versions and weighting rules used.
- Grade visibility follows the configured result-release policy.
- Lesson views and video playback are not proof of understanding.
- Attendance is recorded against a teacher-created learning session, not inferred from login or video playback.

### 6.5 Consolidated business rules

| ID | Business rule |
|---|---|
| BR-01 | Administrators register student accounts; students do not self-register in the MVP. |
| BR-02 | Registration and course enrolment are separate processes. |
| BR-03 | Administrators control enrolments. |
| BR-04 | A student has only one group membership per course at a time. |
| BR-05 | A student may belong to different groups across different courses. |
| BR-06 | Each group belongs to exactly one course; a course may have multiple groups. |
| BR-07 | Each group has one assigned teacher in the initial model. |
| BR-08 | Teacher replacement preserves the group, students and academic history. |
| BR-09 | Teachers manage only groups for which they are authorised. |
| BR-10 | Institutional, course and group permissions are enforced by the backend. |
| BR-11 | Removing an enrolment is distinct from archiving it. |
| BR-12 | Archived enrolments provide permitted read-only access and prohibit new interactive activities. |
| BR-13 | Suspended enrolments temporarily restrict access while preserving records. |
| BR-14 | Completed enrolments provide permitted read-only access and prohibit new submissions and attempts. |
| BR-15 | Administrators may restore Archived enrolments or reopen Completed enrolments with an audit record. |
| BR-16 | Removing an enrolment revokes the course association and access; it does not delete the student account or unrelated academic records. |
| BR-17 | Group transfers preserve academic history but end access to the previous group's future activities. |
| BR-18 | Account deactivation revokes access and active sessions but preserves records according to policy. |
| BR-19 | Ordinary account administration deactivates accounts rather than permanently deleting them. |
| BR-20 | Official school promotion, retention and grade progression are outside the LMS's authority. |
| BR-21 | Quiz/question content, assessment instances and student attempts are separate concepts. |
| BR-22 | Reusing a quiz creates an independent assessment instance for the receiving group. |
| BR-23 | Existing assessment instances retain the content versions originally selected. |
| BR-24 | Teachers configure assessment settings for their authorised groups. |
| BR-25 | Quiz attempts autosave and can be resumed only while valid and available. |
| BR-26 | Connectivity interruption does not silently extend an assessment deadline. |
| BR-27 | The system enforces configured attempt limits; authorised exceptions require a reason and audit record. |
| BR-28 | Teachers can review and override automatic marks; authorised corrections preserve history and require reasons. |
| BR-29 | Ungraded assessments are distinct from assessments awarded zero marks. |
| BR-30 | Assessment result calculations use configured marks and approved weighting rules. |
| BR-31 | Historical results must remain traceable to the weighting rules and assessment versions used. |
| BR-32 | Grade visibility follows the assessment's configured release policy. |
| BR-33 | Students access only lessons published and available to their authorised group. |
| BR-34 | Resource replacement creates a new version and preserves relevant history. |
| BR-35 | New course versions are not automatically adopted by existing groups; an Academy Administrator controls adoption. |
| BR-36 | Attendance is recorded against a learning session, not inferred from LMS login or recorded-video viewing. |
| BR-37 | Attendance corrections require a reason and create an audit record. |
| BR-38 | Teachers access only currently assigned group records unless separately authorised. |
| BR-39 | Students cannot access other students' private academic information. |
| BR-40 | Significant security, academic and administrative actions are auditable. |
| BR-41 | Students may request assignment extensions and assessment reviews through defined workflows. |
| BR-42 | Parent/guardian portal access is not included in the MVP. |
| BR-43 | Thuto Academy does not issue official school promotion decisions or represent supplementary results as official school qualifications. |
| BR-44 | Data imports are validated and previewed; existing academic records are not silently overwritten. |
| BR-45 | Reports and exports respect the user's institution, role and group permissions. |

### 6.6 Privacy, retention and lawful processing

The LMS will process information relating to learners, including minors. Data minimisation, purpose limitation, access control, security, retention and lawful processing are mandatory design concerns.

This SRS does not provide a legal determination or declare POPIA compliance. Before production use, the Academy must obtain appropriate review of lawful basis and purposes for processing; consent and guardian-authorisation procedures where applicable; notices and information provided to learners and guardians; data-subject request handling; retention and lawful disposal periods; service-provider agreements and cross-border data considerations if applicable; breach response and notification responsibilities; and permitted parent/guardian report sharing.

No real learner data should be used in public demonstrations, development fixtures or portfolio screenshots.

## 7. Non-Functional Requirements

The detailed normative non-functional requirements are reproduced below from the NFR catalogue. All identifiers, priorities, status labels, acceptance criteria and verification methods are retained. “Approved — validate” targets require technical evidence. “Policy dependent” requirements remain subject to the relevant approved policy.

### 7.1 Performance and capacity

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

### 7.2 Availability and reliability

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

### 7.3 Backup, recovery and disaster resilience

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

### 7.4 Security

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

### 7.5 Privacy and data protection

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

### 7.6 Data integrity and consistency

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

### 7.7 Connectivity and synchronisation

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

### 7.8 Accessibility and usability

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

### 7.9 Browser, device and responsive compatibility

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

### 7.10 Language and localisation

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

### 7.11 Maintainability, testability and delivery quality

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

### 7.12 Scalability and future expansion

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

### 7.13 Data portability and reporting quality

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

### 7.14 Operational support and incident handling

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

## 8. Use Cases and User-Story Coverage

### 8.1 Actor model

The approved use-case model identifies the following primary and supporting actors: Student, Teacher, Academy Administrator, Platform Administrator, Email Delivery Service and YouTube Video Service.

A person may hold multiple internal roles on one account; the roles remain distinct for permission analysis.

### 8.2 Use-case catalogue

The approved catalogue contains 45 use cases, UC-001 through UC-045. The complete catalogue and detailed flows are maintained in `use-case-model.md`. The catalogue is reproduced here for navigation.

The catalogue groups the use cases by functional area. A use case may cover more than one related functional requirement; the traceability matrix identifies the mapping.

### 8.2.1 Accounts, identity and access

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

### 8.2.2 Student, course and enrolment administration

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

### 8.2.3 Learning content

| Use Case ID | Use case | Primary actor(s) | Goal |
|---|---|---|---|
| UC-019 | Manage modules, lessons and resources | Teacher; Academy Administrator | Create, update, organise and publish authorised learning content. |
| UC-020 | Schedule lesson availability | Teacher; Academy Administrator | Configure lesson publication and availability. |
| UC-021 | Access lesson and learning resources | Student; YouTube Video Service | View published content and play embedded video where available. |
| UC-022 | Record lesson completion | Student | Mark an available lesson as completed and view learning progress. |

### 8.2.4 Assessments, submissions and grading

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

### 8.2.5 Progress, support, attendance and communication

| Use Case ID | Use case | Primary actor(s) | Goal |
|---|---|---|---|
| UC-033 | Monitor learning progress and analytics | Student; Teacher; Academy Administrator | View permitted progress, performance and learning analytics. |
| UC-034 | Manage learning goals and interventions | Teacher; Academy Administrator; Student | Set goals, record support interventions and review outcomes. |
| UC-035 | Manage learning sessions and attendance | Teacher; Academy Administrator; Student | Create sessions, record/correct attendance and view permitted records. |
| UC-036 | Publish and view announcements | Teacher; Academy Administrator; Student | Publish group/Academy announcements and view announcements addressed to the user. |
| UC-037 | Manage notifications | Student; Teacher; Academy Administrator; Email Delivery Service | Deliver in-platform/email notifications and manage permitted preferences. |
| UC-038 | Share authorised report externally | Academy Administrator; authorised Teacher | Share an approved report with a verified parent/guardian using an approved channel, where policy permits. This is not a parent portal use case. |

### 8.2.6 Reporting, imports, audit and operations

| Use Case ID | Use case | Primary actor(s) | Goal |
|---|---|---|---|
| UC-039 | View and export academic reports | Student; Teacher; Academy Administrator | View permitted individual/group/subject reports and export authorised data. |
| UC-040 | Import administrative data | Academy Administrator | Import validated student, teacher, group and enrolment records through supported CSV processes. |
| UC-041 | Review audit history | Academy Administrator; Platform Administrator | Review audit events within the actor's authority. |
| UC-042 | Submit technical support request | Student; Teacher | Report a technical problem and view the request status. |
| UC-043 | Manage support incidents | Academy Administrator; Platform Administrator | Track, assign, classify and resolve support requests and incidents. |
| UC-044 | Manage Academy settings | Academy Administrator | Manage permitted institution-level settings. |
| UC-045 | Manage platform settings | Platform Administrator | Manage platform-level configuration, security and institution provisioning. |

### 8.3 User-story baseline

The project has 84 user stories, US-001 through US-084. The user-story document was approved by the Project Owner on 15 December 2026. The stories describe user outcomes and acceptance criteria; the FR catalogue remains the controlling source for detailed normative system behaviour.

### 8.4 Functional requirement to use-case traceability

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

### 8.5 Functional requirement to user-story traceability

The following matrix links each functional requirement to one or more user stories. The functional requirements remain authoritative; where a requirement has more detailed criteria than its story, those criteria must also be included in design and testing.

| Functional requirement | User story |
|---|---|
| FR-001 | US-001 |
| FR-002 | US-002 |
| FR-003 | US-003 |
| FR-004 | US-004 |
| FR-005 | US-005 |
| FR-006 | US-001, US-002, US-006 |
| FR-007 | US-007 |
| FR-008 | US-008 |
| FR-009 | US-009 |
| FR-010 | US-010 |
| FR-011 | US-001, US-002, US-011 |
| FR-012 | US-012 |
| FR-013 | US-013 |
| FR-014 | US-014 |
| FR-015 | US-015 |
| FR-016 | US-013, US-016 |
| FR-017 | US-017 |
| FR-018 | US-007, US-018 |
| FR-019 | US-019 |
| FR-020 | US-020 |
| FR-021 | US-021 |
| FR-022 | US-022, US-029 |
| FR-023 | US-023 |
| FR-024 | US-024 |
| FR-025 | US-025 |
| FR-026 | US-026 |
| FR-027 | US-027 |
| FR-028 | US-028 |
| FR-029 | US-029 |
| FR-030 | US-030 |
| FR-031 | US-030 |
| FR-032 | US-031 |
| FR-033 | US-032 |
| FR-034 | US-024, US-031 |
| FR-035 | US-030, US-031 |
| FR-036 | US-030, US-032, US-044 |
| FR-037 | US-032, US-044 |
| FR-038 | US-033 |
| FR-039 | US-034 |
| FR-040 | US-035 |
| FR-041 | US-036 |
| FR-042 | US-036 |
| FR-043 | US-037 |
| FR-044 | US-037 |
| FR-045 | US-038 |
| FR-046 | US-039 |
| FR-047 | US-040 |
| FR-048 | US-041 |
| FR-049 | US-041 |
| FR-050 | US-042 |
| FR-051 | US-042 |
| FR-052 | US-043 |
| FR-053 | US-043 |
| FR-054 | US-044 |
| FR-055 | US-045 |
| FR-056 | US-045, US-046 |
| FR-057 | US-046 |
| FR-058 | US-047 |
| FR-059 | US-048 |
| FR-060 | US-049 |
| FR-061 | US-050 |
| FR-062 | US-050 |
| FR-063 | US-051 |
| FR-064 | US-052 |
| FR-065 | US-053 |
| FR-066 | US-054 |
| FR-067 | US-055 |
| FR-068 | US-055 |
| FR-069 | US-056 |
| FR-070 | US-056 |
| FR-071 | US-057 |
| FR-072 | US-057 |
| FR-073 | US-058 |
| FR-074 | US-039, US-060 |
| FR-075 | US-059 |
| FR-076 | US-060 |
| FR-077 | US-061 |
| FR-078 | US-062 |
| FR-079 | US-063 |
| FR-080 | US-064 |
| FR-081 | US-065 |
| FR-082 | US-066 |
| FR-083 | US-067 |
| FR-084 | US-051 |
| FR-085 | US-068 |
| FR-086 | US-069 |
| FR-087 | US-070 |
| FR-088 | US-071 |
| FR-089 | US-072 |
| FR-090 | US-073 |
| FR-091 | US-074 |
| FR-092 | US-075 |
| FR-093 | US-076 |
| FR-094 | US-077 |
| FR-095 | US-001, US-002, US-007, US-009, US-054, US-065, US-078 |
| FR-096 | US-035, US-079 |
| FR-097 | US-080 |
| FR-098 | US-081 |
| FR-099 | US-082 |
| FR-100 | US-083 |
| FR-101 | US-003, US-084 |

### 8.6 UML model

The approved PlantUML use-case diagram source and modelling notes are maintained in `use-case-model.md`. The SRS adopts that approved actor model, system boundary and use-case catalogue. Future diagram changes must remain consistent with the catalogue and traceability matrix.

## 9. Verification, Validation and Acceptance

### 9.1 Verification approach

| Verification method | Typical use |
|---|---|
| Inspection | Review of requirements, policy, documentation, configuration and code. |
| Analysis | Evaluation of calculations, access rules, data relationships, performance evidence and risk. |
| Demonstration | Showing that a user workflow or system capability operates as specified. |
| Test | Executing repeatable test cases against defined inputs and expected outcomes. |
| Security assessment | Reviewing authentication, authorisation, session controls, data isolation, file handling and audit protections. |
| Accessibility evaluation | Automated and manual checks against the WCAG 2.2 AA target. |
| Load/performance test | Measuring concurrency, response time, resource delivery and error rates under documented conditions. |
| Recovery exercise | Demonstrating backup restoration and measuring actual RPO/RTO performance. |
| Policy/legal review | Confirming that policy-dependent requirements have an approved basis before production use. |

### 9.2 Requirements-to-test traceability

Each FR and NFR must be linked to one or more verification artefacts before the relevant release is accepted. Test cases should identify requirement IDs, preconditions and test data, test steps, expected result, actual result, pass/fail/blocked status, evidence reference, environment and build/version, and defect or change-request reference where applicable.

A requirement is not considered verified merely because related code exists.

### 9.3 Minimum acceptance gates

Before MVP production acceptance:
1. All Must functional requirements are implemented or formally dispositioned through approved change control.
2. All applicable Must NFRs have verification evidence or an explicitly accepted, documented exception.
3. Critical user journeys are tested across Student, Teacher, Academy Administrator and Platform Administrator roles.
4. Server-side authorisation and institution/group isolation tests pass.
5. Enrolment-state and group-transfer access tests pass, including Removed, Suspended, Archived and Completed semantics.
6. Assessment submission, autosave, resume, grading, release, appeal and correction-history tests pass.
7. Backup restoration and recovery objectives are tested.
8. Security, privacy, file-upload and session controls are reviewed.
9. Accessibility and supported-browser checks are completed.
10. Policy-dependent controls required for production use have approved policies.
11. No unresolved critical or high-severity defect is accepted without an explicit Project Owner risk decision.
12. Production deployment, monitoring, incident handling and rollback procedures are documented and tested.

### 9.4 Performance and recovery acceptance targets

The approved targets include at least 50 concurrent active users under defined normal operating conditions; 95% of ordinary requests within 2 seconds under defined test conditions; 99.5% monthly service availability excluding agreed planned maintenance windows; automated daily backups; RPO no greater than 24 hours; and RTO no greater than 8 hours.

These are requirements targets, not claims of current system performance. The technical design must establish measurable test conditions and selected service providers must be evaluated against them.

## 10. Outstanding Policy, Legal and Technical Dependencies

The following matters remain open. They are not silently decided by this SRS. Affected features must be configured, limited or deferred until the relevant decision is approved.

The following matters remain unresolved or require validation. Decisions already confirmed during discovery have been removed from this list.

### 10.1 Academic and assessment policy

- What are the Academy-approved pass thresholds, if any, for internal supplementary assessment reporting?
- What assessment weighting rules should apply to each subject/course?
- What late-submission penalties, if any, are permitted by Academy policy?
- What detailed marking rubrics and partial-credit rules should teachers use for Mathematics and Physical Sciences?
- What numerical tolerances, units, conversions and equivalent-expression rules should eventually be supported for automatic mathematical marking?
- Should a Late attendance status be added to Present, Absent and Excused?
- What types of learning sessions will be recorded given the primarily asynchronous delivery model?

### 10.2 Data governance and legal validation

- What exact personal-information retention periods apply to student profiles, academic records, submissions, audit records and removed enrolments?
- What consent and guardian-authorisation processes are legally and operationally required for learners who are minors?
- What are the Academy's documented processes for responding to personal-information breaches?
- What agreements and responsibilities are required between the Academy and platform/service providers?
- Which information may be shared with parents or guardians, by whom and through which approved channels?
- What identity-verification procedure should be used for administrator-assisted student account recovery?

### 10.3 File and operational limits

- What maximum file sizes and file counts should apply to learning-resource uploads and assignment submissions?
- Which file types should be allowed or prohibited?
- What storage and backup retention periods should apply to replaced resources and attachments?
- What incident response and resolution targets should apply to Critical, High, Medium and Low incidents?
- Which email events should be enabled by default, and which teacher notifications are necessary?

### 10.4 Technical and delivery decisions

- Which technology stack best meets the validated requirements and the developer's learning objectives?
- Which hosting, database, cloud-storage and email providers should be selected?
- What is the available budget for hosting, storage, email, backups, monitoring and video-related services?
- Can the proposed availability, performance, RPO and RTO targets be achieved within the available budget?
- What test conditions, expected user volumes and data volumes should be used to validate performance and scalability?

These questions must be resolved or explicitly accepted as documented assumptions before the relevant requirements are baselined or production policies are implemented.

### 10.5 Additional clarification and traceability observations

1. **FR-095 audit traceability:** FR-095 is cross-cutting. The current approved use-case traceability table explicitly maps it to UC-001–UC-030 and UC-041–UC-045. During RTM/test planning, confirm whether audit-relevant actions in UC-031–UC-040 also need explicit mapping. This is a traceability clarification, not a change to FR-095.
2. **Report sharing and parent portal:** FR-091 and UC-038 permit only staff-initiated sharing of an authorised report with a verified parent/guardian through an approved channel where policy permits. They do not create a parent account or portal. The sharing policy must be approved before production use.
3. **Attendance statuses and session types:** The exact attendance status set and types of learning sessions to be recorded remain policy decisions. Attendance must not be inferred from LMS login or recorded-video playback.
4. **Assessment calculation rules:** Weightings, pass thresholds, partial-credit rules, late penalties and numerical tolerances require Academy-approved assessment policy. The LMS must preserve the configured rules used to calculate historical results.
5. **Removed enrolment:** Removed is an access-revocation outcome, not an archived entitlement. Any underlying records retained for audit, academic integrity or legal obligations must not restore course access through the removed enrolment.
6. **Diagram coverage:** The use-case catalogue and detailed specifications are authoritative for the complete use-case set. The high-level UML diagram is a visual summary and must remain consistent with the catalogue if revised.

## 11. Requirements Management and Change Control

### 11.1 Baseline

Upon Project Owner approval, this SRS becomes the consolidated requirements baseline for the defined MVP, together with the detailed FR and NFR catalogues and supporting user-story/use-case artefacts.

### 11.2 Change request

A proposed change to an approved requirement must be recorded before implementation. The change assessment shall consider business need and source; affected FRs, NFRs, user stories, use cases and business rules; scope and release impact; privacy, security and safeguarding impact; technical feasibility and dependencies; cost, schedule and operational impact; test and acceptance changes; and documentation and traceability updates.

### 11.3 Version control

- Requirement identifiers remain stable.
- Withdrawn identifiers are retired and not silently reused.
- Approved changes are recorded in version control with meaningful commit messages.
- Related documentation and traceability are updated together where practicable.
- Architecture decisions are recorded separately as Architecture Decision Records.
- Public project documentation must exclude credentials, real learner information, private operational information and exploitable security-sensitive details.

### 11.4 Requirements traceability matrix maintenance

The RTM shall connect each requirement to its discovery source/business rule, user story and use case, design or architecture component when established, test case and verification evidence, implementation status, and release/change history.

The existing FR-to-US and FR-to-UC matrices provide initial traceability. Design-to-test and implementation links will be added during later SDLC activities.

## 12. SRS Review and Approval

**Current status:** Approved — Project Owner baseline, version 1.0, 15 December 2026.

Approval of this SRS confirms that the consolidated scope, system context, functional requirements, non-functional requirements, interfaces, business rules, assumptions, dependencies and acceptance approach accurately represent the intended MVP.

Approval does not by itself establish technical feasibility or implementation completion, legal compliance or sufficiency of privacy/consent arrangements, satisfaction of performance/security/accessibility/recovery targets, production readiness or release acceptance.

| Review item | Status |
|---|---|
| Project Owner review | Approved — 15 December 2026 |
| Product scope and exclusions | Approved |
| User classes and actor model | Approved |
| Functional requirements FR-001–FR-101 | Approved |
| Non-functional requirements (62 requirements) | Approved |
| Data requirements and business rules | Approved |
| External interface requirements | Approved |
| Use-case and user-story traceability | Approved |
| Verification and acceptance approach | Approved as the planned approach; execution remains outstanding |
| Outstanding dependencies and constraints | Accepted as documented; resolution remains outstanding |

## 13. Change History

| Version | Date | Change |
|---|---|---|
| 0.1 | 15 December 2026 | Initial complete SRS drafted by consolidating the requirements discovery, 101 functional requirements, 62 non-functional requirements, 84 approved user stories and approved 45-use-case model. Includes scope, actors, operating environment, interfaces, data requirements, business rules, full requirement statements and acceptance criteria, traceability, verification approach, policy dependencies and approval record. |
| 1.0 | 15 December 2026 | Approved by the Project Owner as the consolidated MVP requirements baseline. Approval covers the documented scope, requirements, interfaces, business rules, traceability and planned verification approach. Policy/legal resolution, technical validation, implementation and verification execution remain outstanding where identified. |
