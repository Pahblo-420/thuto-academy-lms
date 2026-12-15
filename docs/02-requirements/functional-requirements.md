# Functional Requirements

## Document Information

- **Project:** Thuto Academy of Excellence Learning Management System (LMS)
- **Document:** Functional Requirements
- **Status:** Draft — pending review and approval
- **Version:** 0.2
- **Last updated:** 15 December 2026
- **Source:** `docs/02-requirements/requirements-discovery.md`

> This document specifies the functional behaviour expected of the LMS. It translates the current requirements-discovery decisions into uniquely identified, testable requirements. It does not prescribe the technical architecture or implementation. Requirements remain provisional until reviewed and approved by the relevant stakeholders.

## 1. Introduction

Thuto Academy of Excellence requires a responsive web-based LMS to support supplementary teaching and learning for Grades 10 and 11 Mathematics and Physical Sciences. The LMS will support student and staff accounts, course and group administration, asynchronous learning content, assessments, academic support, attendance, communication and reporting.

Thuto Academy is a supplementary education provider, not a school. The LMS may record academic placement and calculate or report supplementary assessment results, but it shall not make or represent official school promotion, retention or grade-progression decisions.

## 2. Purpose

The purpose of this document is to:

- Specify the system functions required to meet the needs recorded during requirements discovery.
- Provide a common reference for design, implementation, testing and acceptance.
- Define observable outcomes for each functional requirement.
- Support traceability from stakeholder needs to requirements and test cases.
- Make the agreed MVP boundary and deferred capabilities explicit.

## 3. Scope

### 3.1 Included in the MVP

The functional scope includes:

- User accounts, activation, authentication, role and permission management.
- Student and teacher records.
- Courses, subjects, academic years, terms and groups.
- Enrolments, group membership, transfers and teacher assignment.
- Modules, lessons, learning resources and YouTube video embeds.
- Assignments, quizzes, question banks, attempts, submissions, marking and feedback.
- Assessment extensions, resubmissions, appeals and authorised corrections.
- Learning progress, goals, interventions and analytics.
- Teacher-created learning sessions and attendance.
- Announcements, in-platform notifications and email notifications.
- Support requests and technical incident tracking.
- Dashboards, reports, PDF/CSV exports and controlled CSV imports.
- Audit history and administrative oversight.

### 3.2 Excluded from the MVP

The system shall not provide the following as MVP capabilities:

- Official school promotion, retention or grade-progression decisions.
- Native Android or iOS applications.
- Built-in live video conferencing.
- Parent/guardian portal or parent/guardian login.
- AI tutoring.
- Self-service institution registration or full multi-tenant administration.
- Complex subscriptions and billing.
- Full offline course access or advanced offline synchronisation.
- Central academy timetable management or automated teacher rotation.
- Stable-matching or preference-based teacher allocation.
- WhatsApp notifications or direct student-to-teacher messaging.
- Automated certificate generation or certificate verification.

Deferred features are not commitments and require separate validation and approval.

## 4. Requirement Specification Format

Each requirement uses the following fields:

- **ID:** Unique identifier beginning with `FR-`.
- **Requirement:** A single expected system capability, expressed using “The system shall”.
- **Priority:** MoSCoW classification:
  - **Must:** Required for the agreed MVP.
  - **Should:** Important, but may be scheduled after Must requirements if necessary.
  - **Could:** Desirable if capacity permits.
  - **Won't this release:** Explicitly excluded from the MVP.
- **Actor:** User or system process that initiates or participates in the behaviour.
- **Acceptance criteria:** Observable conditions used to verify the requirement.

A requirement may have several acceptance criteria. Criteria describe externally observable behaviour, not implementation details. Requirements that depend on unresolved Academy policy are marked as configurable or subject to policy confirmation rather than inventing a policy.

## 5. Functional Requirements

### 5.1 User and Account Management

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

### 5.2 Authentication and Access Control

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

### 5.3 Student Management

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

### 5.4 Course and Subject Management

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

### 5.5 Enrolment and Group Management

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

### 5.6 Learning Content Management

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

### 5.7 Assessment and Question Management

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

### 5.8 Submissions and Grading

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

### 5.9 Learning Progress and Interventions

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

### 5.10 Attendance Management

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

### 5.11 Announcements and Notifications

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

### 5.12 Reporting and Analytics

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

### 5.13 Data Import and Export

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

### 5.14 Audit, Support and Administration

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

## 6. Requirement Traceability

Requirements in this document originate from the decisions and needs recorded in `requirements-discovery.md`. The Requirements Traceability Matrix (RTM) will be maintained as a separate project artefact and will link each requirement to:

- Its discovery source, business rule or stakeholder need.
- Its priority and approval status.
- Relevant user stories and use cases.
- Design components or architecture references once approved.
- Test cases and acceptance-test results.
- Implementation status and release.

The FR identifiers in this document must remain stable. If a requirement is withdrawn, its identifier should be retired rather than silently reused.

## 7. Assumptions and Constraints

- Thuto Academy is a supplementary education provider; official school promotion and retention decisions remain outside the LMS.
- The MVP initially serves Thuto Academy and supports Grades 10 and 11 Mathematics and Physical Sciences.
- Administrators register students; student self-registration is excluded.
- Teachers manage only currently assigned groups unless separately authorised.
- The initial group model assigns one teacher to each group.
- Learning delivery is primarily asynchronous; YouTube is the primary recorded-video method for the MVP.
- Parent/guardian portal access, direct messaging, WhatsApp notifications and built-in live video are excluded.
- Exact retention periods, consent and guardian-authorisation procedures, assessment policies, file limits and incident targets require stakeholder or specialist validation.
- Functional requirements do not determine the technology stack, database, hosting provider or internal architecture.
- Security, privacy, performance, accessibility, availability and recovery quality requirements are specified separately in the Non-Functional Requirements document.
- The requirements are provisional until formally reviewed and approved.

## 8. Outstanding Requirements and Policy Dependencies

The following matters must be resolved or explicitly accepted as assumptions before the affected functionality is baselined or implemented:

- Academy-approved internal assessment thresholds, if any, and assessment weighting rules.
- Late-submission penalties and detailed Mathematics/Physical Sciences marking rubrics.
- Numerical tolerances, units, conversions and equivalent-expression rules for any future automatic mathematical marking.
- Whether a Late attendance status is required in addition to Present, Absent and Excused.
- Exact consent and guardian-authorisation workflows for learners who are minors.
- Personal-information and academic-record retention periods.
- Approved identity-verification procedure for administrator-assisted recovery.
- File-size, file-count and permitted-file-type limits.
- Notification defaults and incident response/resolution targets.
- Report-sharing authority and approved parent/guardian communication channels.
- Technical feasibility and policy decisions that affect the specified workflows.

A policy-dependent requirement must not be implemented using an invented policy value. The relevant setting or workflow must remain configurable or deferred until the policy is approved.

## 9. Document Approval

This document is a draft until reviewed and approved by the relevant project and Academy stakeholders.

| Approval role | Name | Decision | Date |
|---|---|---|---|
| Project owner | Pending | Pending | Pending |
| Academy representative | Pending | Pending | Pending |
| Technical reviewer | Pending | Pending | Pending |

Approval of this document establishes the functional-requirements portion of the requirements baseline only when the complete requirements set and relevant stakeholder approvals are also in place.

## 10. Change History

| Version | Date | Change |
|---|---|---|
| 0.1 | 15 December 2026 | Initial document structure and first student-account requirement. |
| 0.2 | 15 December 2026 | Expanded the draft into a complete, uniquely identified functional-requirements catalogue aligned with the consolidated requirements-discovery document. Added actors, MoSCoW priorities and acceptance criteria; documented scope boundaries, assumptions, policy dependencies, traceability and approval status. |
