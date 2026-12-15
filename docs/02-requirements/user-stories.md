# User Stories

## Document Information

- **Project:** Thuto Academy of Excellence Learning Management System (LMS)
- **Document:** User Stories
- **Version:** 0.1
- **Last updated:** 15 December 2026
- **Status:** Project Owner approved baseline — all 84 user stories (US-001–US-084) approved on 15 December 2026.
- **Source:** `docs/02-requirements/requirements-discovery.md` and `docs/02-requirements/functional-requirements.md`

## 1. Purpose

This document expresses the approved and proposed LMS capabilities from the perspective of the people who use or administer the system. It translates the functional requirements into user-centred stories that can guide use-case analysis, interface design, implementation planning and acceptance testing.

A user story describes a capability and its intended value. Its acceptance criteria define observable outcomes that can be tested. The functional requirements remain the authoritative specification where additional detail is needed.

## 2. Story Format and Conventions

Each story contains:
- **ID:** Stable identifier in the form US-###. Retired identifiers must not be reused.
- **Title:** Short description of the capability.
- **Priority:** MoSCoW priority inherited from the linked functional requirement unless explicitly stated otherwise.
- **User story:** “As a [role], I want [capability], so that [benefit].”
- **Acceptance criteria:** Observable conditions for considering the story complete.
- **Traceability:** Related functional requirement identifiers.

Priority meanings:
- **Must:** Required for the MVP.
- **Should:** Important, but may be scheduled after Must requirements if necessary.
- **Could:** Desirable if capacity permits.
- **Won't this release:** Explicitly outside the MVP.

Acceptance criteria are written as system outcomes, not implementation instructions. Policy-dependent behaviour must follow an approved Academy policy; the system must not invent policy values.

## 3. User Roles and Analytical Perspectives

The stories use the following system roles:
- **Student:** A learner enrolled in Academy courses.
- **Teacher:** A staff member assigned to teach or support authorised groups.
- **Academy Administrator:** An authorised person managing Thuto Academy's users, courses, groups and academic operations.
- **Platform Administrator:** An authorised person responsible for platform-level configuration and operations.

Project reviews may also examine stories through simulated perspectives such as Project Owner, Academy Administrator, Teacher, Student, Platform Administrator and Data Protection Officer. These are analytical viewpoints used to test completeness and risks; they do not imply that additional real-world project stakeholders exist. The Project Owner retains final decision-making authority.

## 4. Scope and Business Rules

These stories describe the MVP for a supplementary education LMS initially supporting Grades 10 and 11 Mathematics and Physical Sciences.

The LMS supports supplementary learning and records. It does not make official school promotion, retention or grade-progression decisions. The Academy records a learner's current academic placement; official progression remains the responsibility of the learner's school.

The MVP is primarily asynchronous. A parent/guardian portal, native mobile applications, AI tutoring, built-in live video conferencing, WhatsApp notifications, direct student-to-teacher messaging, central timetable management, complex billing and full offline learning are outside the MVP.

Enrolment states and access rules must follow the approved requirements-discovery decisions:
- **Active:** access to the enrolled course and its permitted activities.
- **Archived** and **Completed:** permitted read-only access; no new submissions or assessment attempts.
- **Suspended:** course access is blocked while records are preserved.
- **Removed:** the course association and access are revoked; removal is not an archived entitlement. The student account and unrelated academic records remain intact.

A student may belong to one group per course at a time. The initial group model assigns one teacher to each group. Historical records must remain attributable when group membership or teacher assignment changes.

## 5. User Stories

### 5.1 User and Account Management

#### US-001 — Create a student account

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to create a student account so that a learner can access the Academy's LMS.
- **Acceptance criteria:**
  1. Only an Academy Administrator authorised for the institution can create the account.
  2. Required student information is validated before creation.
  3. The system assigns a unique internal user identifier.
  4. The student is assigned or recorded with a unique Academy student number.
  5. Potential duplicate records are flagged for administrator investigation and are not automatically merged.
  6. A new account remains pending activation until the activation process is completed.
  7. Account creation is recorded in the audit history.
- **Traceability:** FR-001, FR-006, FR-011
- **Review status:** Approved by Project Owner.

#### US-002 — Create a teacher account

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to create a teacher account so that an authorised teacher can access the LMS and manage their assigned learning activities.
- **Acceptance criteria:**
  1. Only an authorised Academy Administrator can create teacher accounts.
  2. Required teacher information is validated.
  3. The account receives a unique internal user identifier.
  4. An institutional staff number may be recorded where applicable.
  5. Potential duplicate records are flagged for review and are not automatically merged.
  6. The account remains pending activation until securely activated.
  7. Teacher account creation is recorded in the audit history.
- **Traceability:** FR-002, FR-006, FR-011, FR-095
- **Review status:** Approved by Project Owner.

#### US-003 — Provision administrator accounts

- **Priority:** Must
- **User story:** As an authorised Platform Administrator, I want to provision Academy Administrator accounts through a controlled process so that institutional administration is restricted to authorised people.
- **Acceptance criteria:**
  1. Public administrator self-registration is unavailable.
  2. Platform Administrator accounts are created only through controlled initial setup or authorised provisioning.
  3. Platform Administrators can create or deactivate Academy Administrator accounts within their authority.
  4. Provisioning and permission changes are recorded in the audit history.
  5. A Platform Administrator role does not automatically provide unrestricted access to student academic records.
- **Traceability:** FR-003, FR-095, FR-101

#### US-004 — View and update permitted profile information

- **Priority:** Must
- **User story:** As a system user, I want to view and update the profile information I am permitted to manage so that my account details remain accurate.
- **Acceptance criteria:**
  1. Users can view profile information permitted for their role.
  2. Students can update permitted contact details.
  3. Student numbers, identity-related information and academic placement can be changed only by authorised Academy Administrators.
  4. Emergency contact information is exposed only where necessary and authorised.
  5. Important profile changes retain the previous value, new value, actor and timestamp in the appropriate history.
- **Traceability:** FR-004

#### US-005 — Verify a changed email address

- **Priority:** Must
- **User story:** As a system user, I want to verify a replacement email address so that the LMS uses an address I control.
- **Acceptance criteria:**
  1. A verification process is sent to the proposed address through an approved channel.
  2. The proposed address is not treated as verified before successful verification.
  3. After verification, the new address becomes the active verified authentication address.
  4. The previous address is retained only in restricted history according to the retention policy.
  5. The change and verification outcome are audited.
- **Traceability:** FR-005

#### US-006 — Review possible duplicate records

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to review potential duplicate student or staff records so that duplicate identities can be resolved without losing important history.
- **Acceptance criteria:**
  1. The system flags possible matches using configured identifying fields.
  2. Potential matches are presented for investigation and are not silently merged or deleted.
  3. An authorised administrator decides the appropriate action.
  4. Any permitted merge requires explicit confirmation and preserves relevant academic history.
  5. The merge action records the actor, date and reason.
- **Traceability:** FR-006

#### US-007 — Deactivate a user account

- **Priority:** Must
- **User story:** As an authorised Academy Administrator, I want to deactivate a user account so that a person who should no longer access the LMS cannot continue using it.
- **Acceptance criteria:**
  1. Only an administrator with authority over the account can deactivate it.
  2. A deactivated user cannot sign in or continue using active sessions.
  3. Existing academic, teaching, administrative and audit records are preserved according to policy.
  4. The action records the actor, timestamp and reason.
  5. Deactivation does not perform ordinary permanent deletion.
- **Traceability:** FR-007, FR-018, FR-095

#### US-008 — Reactivate a user account

- **Priority:** Must
- **User story:** As an authorised administrator, I want to reactivate a previously deactivated account so that an eligible user can regain access.
- **Acceptance criteria:**
  1. Only an administrator authorised over the account can reactivate it.
  2. The account returns to an eligible active state.
  3. Previous deactivation history remains available.
  4. The actor, timestamp and reason are recorded.
  5. Platform Administrator recovery follows a controlled process that preserves platform administration capability.
- **Traceability:** FR-008

#### US-009 — Recover a student's account

- **Priority:** Must
- **User story:** As a student who cannot access my verified email account, I want an authorised recovery process so that I can regain access without an administrator knowing my password.
- **Acceptance criteria:**
  1. An Academy Administrator follows the approved identity-verification procedure.
  2. The system provides a secure, time-limited recovery process.
  3. The student establishes their own new password.
  4. Administrators cannot view or set the student's permanent password.
  5. Recovery actions and outcomes are audited and normal authentication safeguards remain in force.
- **Traceability:** FR-009, FR-095

### 5.2 Authentication and Access Control

#### US-010 — Sign in securely

- **Priority:** Must
- **User story:** As a student, teacher or administrator, I want to sign in using my verified email address and password so that I can access the LMS according to my account status and permissions.
- **Acceptance criteria:**
  1. Valid credentials allow access only when the account is eligible to sign in.
  2. Invalid credentials do not grant access.
  3. Deactivated accounts cannot authenticate.
  4. Login responses do not reveal whether an email address is registered.
  5. Authentication events are recorded according to the security audit policy.
- **Traceability:** FR-010

#### US-011 — Activate an account

- **Priority:** Must
- **User story:** As a newly registered student or teacher, I want to activate my account securely so that I can establish my own credentials and begin using the LMS.
- **Acceptance criteria:**
  1. Activation instructions are sent through an approved contact channel.
  2. Activation tokens are time-limited and cannot be reused after successful activation.
  3. The user establishes their own password.
  4. The account becomes Active only after successful activation.
  5. Expired or invalid activation attempts are rejected and the process can be safely restarted.
- **Traceability:** FR-011

#### US-012 — Reset a password

- **Priority:** Must
- **User story:** As a system user, I want to reset my password securely so that I can regain access if I forget it or believe it has been compromised.
- **Acceptance criteria:**
  1. The reset process does not reveal whether an email address exists.
  2. Reset links or tokens are time-limited and single-use.
  3. The user chooses a new password.
  4. A successful reset invalidates the reset token and relevant compromised sessions as defined by security policy.
  5. The event is recorded and an appropriate security notification is issued.
- **Traceability:** FR-012

#### US-013 — Access functions according to assigned permissions

- **Priority:** Must
- **User story:** As a system user, I want the LMS to enforce my assigned role, institution, group responsibilities and account status so that I can access only the functions and records I am authorised to use.
- **Acceptance criteria:**
  1. Students access only their own permitted records and current course activities.
  2. Teachers access only authorised groups and records needed for their responsibilities.
  3. Academy Administrators access functions within their institution and authority.
  4. Platform Administrators access platform-level functions within their authority.
  5. Unauthorised requests are rejected by the server, including requests that bypass the interface.
  6. Permission checks apply to viewing, creating, updating, exporting and deleting or archiving data.
- **Traceability:** FR-013, FR-016

#### US-014 — Assign multiple roles to one account

- **Priority:** Must
- **User story:** As an authorised administrator, I want to assign more than one role to a user account where appropriate so that one person can perform multiple authorised responsibilities.
- **Acceptance criteria:**
  1. An authorised administrator can assign or revoke roles within their authority.
  2. A user may hold combinations such as Teacher and Academy Administrator where authorised.
  3. Role assignment changes are audited.
  4. Users cannot grant roles to themselves.
- **Traceability:** FR-014

#### US-015 — Switch between assigned roles

- **Priority:** Must
- **User story:** As a user with multiple roles, I want to switch my active role without signing out so that I can perform each of my authorised responsibilities efficiently.
- **Acceptance criteria:**
  1. The user can select only a role already assigned to the account.
  2. The active role is clearly displayed.
  3. Navigation and available actions reflect the active role.
  4. Switching roles does not grant permissions the user does not possess.
  5. Server-side permission checks remain effective after switching.
  6. Role switching is recorded where required by the audit policy.
- **Traceability:** FR-015

#### US-016 — Enforce institutional data boundaries

- **Priority:** Must
- **User story:** As an Academy Administrator, teacher or student, I want institutional and personal records isolated according to my permissions so that information is not exposed across unauthorised boundaries.
- **Acceptance criteria:**
  1. Academy Administrators manage only their assigned institution.
  2. Teachers access only authorised groups within their institution.
  3. Students access only their own permitted records and enrolments.
  4. Cross-institution requests are rejected unless an explicitly authorised platform function permits them.
  5. Relevant denied cross-boundary access attempts are logged.
  6. Restrictions are enforced by server-side and data-access controls, not only by the interface.
- **Traceability:** FR-016

#### US-017 — Use multi-factor authentication as an administrator

- **Priority:** Must
- **User story:** As an Academy Administrator or Platform Administrator, I want to use a second authentication factor so that administrator accounts receive stronger protection.
- **Acceptance criteria:**
  1. An administrator cannot complete sign-in without the configured second factor.
  2. MFA enrolment, recovery and changes follow an authorised process.
  3. MFA configuration changes are audited.
  4. Teacher MFA may be available as an optional capability.
  5. Student MFA is not required for the MVP.
- **Traceability:** FR-017

#### US-018 — Review and terminate active sessions

- **Priority:** Must
- **User story:** As an authenticated user, I want to review and terminate my active sessions so that I can control where my account remains signed in.
- **Acceptance criteria:**
  1. The user can view active sessions with available device/browser information and approximate last activity.
  2. The user can terminate an individual session or other sessions.
  3. The user can sign out of the current session.
  4. Administrators can revoke sessions within their authority.
  5. A terminated session cannot continue to be used.
  6. Account deactivation revokes active sessions.
- **Traceability:** FR-018

#### US-019 — Protect sign-in from repeated failed attempts

- **Priority:** Must
- **User story:** As a system user, I want the LMS to protect sign-in against repeated or suspicious attempts so that accounts are less vulnerable to unauthorised access.
- **Acceptance criteria:**
  1. Repeated failures trigger rate limiting or progressive delays.
  2. Temporary restrictions are preferred over permanent lockout solely due to failed attempts.
  3. Login responses do not reveal whether an account exists.
  4. Suspicious activity can trigger a security notification.
  5. Relevant events are logged without recording passwords or secrets.
- **Traceability:** FR-019

#### US-020 — Receive important account-security notifications

- **Priority:** Must
- **User story:** As a system user, I want to receive appropriate notifications about important security events so that I can recognise activity affecting my account.
- **Acceptance criteria:**
  1. Supported events include password changes, email changes, MFA changes, account recovery and relevant new or suspicious sign-ins.
  2. Notifications use an appropriate verified channel where available.
  3. Notifications do not contain passwords, reset tokens or other secrets.
  4. Notification outcomes are recorded where appropriate.
- **Traceability:** FR-020

### 5.3 Student Records

#### US-021 — Search the student directory

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to search the student directory so that I can locate and manage student records within my institution.
- **Acceptance criteria:**
  1. Administrators can search using permitted identifiers such as student number or name.
  2. Results are restricted to the administrator's institution.
  3. Sensitive fields are displayed according to permissions.
  4. Students and teachers cannot use the administrative directory to access unauthorised records.
- **Traceability:** FR-021

#### US-022 — View an academic profile

- **Priority:** Must
- **User story:** As a student, assigned teacher or Academy Administrator, I want to view the academic profile information I am authorised to access so that I can understand the learner's relevant academic history and current position.
- **Acceptance criteria:**
  1. Students can view their own permitted academic information.
  2. Teachers can view relevant information for currently assigned groups.
  3. Academy Administrators can view institution records within their authority.
  4. Previous teacher access is removed after group reassignment unless separately authorised.
  5. Emergency contact and other restricted information is limited to authorised roles.
- **Traceability:** FR-022

#### US-023 — Record a student's academic placement

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to record and update a student's current academic placement so that Academy learning records reflect the learner's current grade and context.
- **Acceptance criteria:**
  1. Placement can identify grade level and relevant academic context.
  2. The system records who changed the placement and when.
  3. Placement changes do not automatically create enrolments or determine official school progression.
  4. The LMS does not represent the Academy as the authority for official promotion or retention.
- **Traceability:** FR-023

#### US-024 — View enrolment and group history

- **Priority:** Must
- **User story:** As a student or authorised staff member, I want to view the permitted history of course enrolments and group memberships so that previous learning arrangements remain understandable.
- **Acceptance criteria:**
  1. The history shows relevant course and group membership periods.
  2. Access to the history follows role and institutional permissions.
  3. Historical records remain attributable after transfers or reassignment.
  4. The history does not grant access to course content where the enrolment state does not permit it.
- **Traceability:** FR-024, FR-034, FR-036

### 5.4 Course, Subject and Group Management

#### US-025 — Create and maintain courses

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to create and maintain courses so that the Academy can organise its supplementary Mathematics and Physical Sciences teaching.
- **Acceptance criteria:**
  1. An authorised administrator can create and update course information.
  2. A course is associated with its relevant subject, grade and academic context.
  3. Course information is available only to authorised users.
  4. Changes do not silently alter historical assessment or enrolment records.
- **Traceability:** FR-025

#### US-026 — Manage academic years and terms

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to configure academic years and terms so that courses, learning activities and reports are organised into the correct academic periods.
- **Acceptance criteria:**
  1. An authorised administrator can create and maintain academic-year and term records.
  2. Courses and relevant activities can be associated with the applicable period.
  3. Historical period information remains available for reporting.
  4. Changes respect existing academic records.
- **Traceability:** FR-026

#### US-027 — Create and manage teaching groups

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to create and manage teaching groups so that students can be organised for supplementary instruction.
- **Acceptance criteria:**
  1. A group is associated with the appropriate course and academic context.
  2. An authorised administrator can create, update and manage group information.
  3. Group membership is limited to the relevant course.
  4. Group changes preserve relevant membership and learning history.
- **Traceability:** FR-027

#### US-028 — Assign a teacher to a group

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to assign an authorised teacher to a group so that responsibility for teaching and group activities is clear.
- **Acceptance criteria:**
  1. Only an eligible teacher can be assigned.
  2. The initial group model supports one assigned teacher per group.
  3. The assignment is recorded with its effective context.
  4. Teachers gain access only to groups assigned to them or otherwise explicitly authorised.
- **Traceability:** FR-028, FR-013

#### US-029 — Replace a group's assigned teacher

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to replace a group's assigned teacher so that teaching responsibility can change without losing the group's history.
- **Acceptance criteria:**
  1. An authorised administrator can replace the assigned teacher.
  2. The current and previous assignment history remains attributable.
  3. The former teacher's access is removed unless separately authorised.
  4. The replacement teacher receives access according to the new assignment.
  5. Existing student, assessment and attendance records remain associated with the group.
- **Traceability:** FR-029, FR-022

#### US-030 — Enrol a student in a course and group

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to enrol a student in a course and its group so that the student can access the appropriate learning programme.
- **Acceptance criteria:**
  1. Only an authorised administrator can create an enrolment.
  2. The student, course and group must be valid and compatible.
  3. A student belongs to only one group per course at a time.
  4. The enrolment starts in the appropriate state and its creation is recorded.
  5. The student receives access according to the enrolment state.
- **Traceability:** FR-030, FR-031, FR-036

#### US-031 — Transfer a student between groups

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to transfer a student between groups in the same course so that group membership can change without losing learning history.
- **Acceptance criteria:**
  1. Only an authorised administrator can perform the transfer.
  2. The student has no more than one current group in that course.
  3. The previous membership period remains recorded.
  4. The new group membership takes effect according to the recorded transfer.
  5. Historical submissions, grades and attendance remain attributable to the correct context.
- **Traceability:** FR-032, FR-034

#### US-032 — Change an enrolment's status

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to manage a student's enrolment status so that access reflects the learner's current relationship with the course.
- **Acceptance criteria:**
  1. The system supports Active, Archived, Suspended, Completed and Removed states.
  2. Active enrolments permit the relevant course access and activities.
  3. Archived and Completed enrolments permit configured read-only access but prevent new submissions and assessment attempts.
  4. Suspended enrolments block course access while preserving records.
  5. Removed enrolments revoke the course association and access and do not retain archived access.
  6. Status changes record the actor, timestamp and required reason.
- **Traceability:** FR-033, FR-036, FR-037

#### US-033 — Restore or reopen an eligible enrolment

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to restore an archived enrolment or reopen a completed enrolment when authorised so that a learner can resume eligible course participation.
- **Acceptance criteria:**
  1. Only an authorised administrator can restore or reopen an enrolment.
  2. The prior state and action history remain recorded.
  3. Access changes to match the new enrolment state.
  4. Restoration does not erase historical academic records.
  5. A Removed enrolment is not treated as an archived enrolment that can simply be restored.
- **Traceability:** FR-038

#### US-034 — Remove a student's course enrolment

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to remove a student's course association when required so that the student no longer has access to that course while unrelated records remain intact.
- **Acceptance criteria:**
  1. Removal requires an authorised action and a recorded reason.
  2. Course association and access are revoked.
  3. Removal does not preserve archived course access.
  4. The student account and unrelated academic records are not deleted.
  5. The removal action is auditable.
- **Traceability:** FR-039, FR-095

#### US-035 — Review enrolment changes

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to review enrolment and group changes so that I can verify who changed a learner's course access and when.
- **Acceptance criteria:**
  1. Relevant enrolment and group changes can be reviewed by authorised staff.
  2. Records identify the action, actor, timestamp and reason where required.
  3. Review access is restricted to the administrator's institution.
  4. Historical records cannot be silently overwritten.
- **Traceability:** FR-040, FR-095, FR-096

### 5.5 Learning Content

#### US-036 — Organise course content into modules and lessons

- **Priority:** Must
- **User story:** As a teacher, I want to organise course content into modules and lessons so that students can follow a structured learning sequence.
- **Acceptance criteria:**
  1. An authorised teacher can create and maintain modules and lessons for an authorised course.
  2. Content is organised in a clear course structure.
  3. Students can access content only when their enrolment and permissions allow it.
  4. Changes to content do not grant access to unauthorised users.
- **Traceability:** FR-041, FR-042

#### US-037 — Publish learning resources

- **Priority:** Must
- **User story:** As a teacher, I want to add and publish learning resources so that students can use supporting material during independent study.
- **Acceptance criteria:**
  1. Teachers can add supported learning resources to authorised lessons.
  2. Resources can be made available to the intended course or group.
  3. Students can view resources only when authorised.
  4. Resource changes and publication status are handled consistently with course permissions.
- **Traceability:** FR-043, FR-044

#### US-038 — Embed recorded video lessons

- **Priority:** Must
- **User story:** As a teacher, I want to include supported YouTube video content in lessons so that students can watch recorded explanations as part of asynchronous learning.
- **Acceptance criteria:**
  1. An authorised teacher can add a supported YouTube video reference to a lesson.
  2. The video is presented within the relevant learning context where embedding is available.
  3. Students must have permission to access the associated course content.
  4. The MVP does not provide built-in live video conferencing.
- **Traceability:** FR-045

#### US-039 — Track lesson completion and learning progress

- **Priority:** Must
- **User story:** As a student, I want to see my lesson completion and course progress so that I can understand which learning activities I have completed and what remains.
- **Acceptance criteria:**
  1. The system records supported lesson completion or progress events.
  2. Students can view their own progress.
  3. Teachers can view progress for authorised groups.
  4. Progress information reflects available activity data and does not imply official school progression.
- **Traceability:** FR-046, FR-074

#### US-040 — Maintain learning content over time

- **Priority:** Must
- **User story:** As a teacher, I want to update course content while preserving relevant history so that learning materials can improve without silently changing the record of past learning activity.
- **Acceptance criteria:**
  1. Authorised staff can update content within their permissions.
  2. Relevant content changes are traceable.
  3. Existing assessment and submission records remain intact.
  4. Content availability follows course and enrolment permissions.
- **Traceability:** FR-047

### 5.6 Assessments and Question Banks

#### US-041 — Create an assessment

- **Priority:** Must
- **User story:** As a teacher, I want to create an assignment or quiz for an authorised course or group so that I can assess student understanding.
- **Acceptance criteria:**
  1. Only an authorised teacher can create an assessment for an assigned course or group.
  2. The assessment includes its configured instructions and relevant availability or deadline information.
  3. The assessment is available only to its intended audience.
  4. Assessment creation and relevant changes are traceable.
- **Traceability:** FR-048, FR-049

#### US-042 — Create and manage question-bank items

- **Priority:** Must
- **User story:** As a teacher, I want to create and organise reusable question-bank items so that I can build assessments efficiently.
- **Acceptance criteria:**
  1. Authorised teachers can create and manage questions within their permitted scope.
  2. Supported question types include multiple choice, multiple select, true/false, short text, numerical and long written response.
  3. Questions can be organised for later use.
  4. Access to question-bank content follows the relevant permissions.
- **Traceability:** FR-050, FR-051

#### US-043 — Reuse and revise question-bank items

- **Priority:** Must
- **User story:** As a teacher, I want to reuse questions and manage their revisions so that assessments can be prepared consistently while preserving the integrity of existing attempts.
- **Acceptance criteria:**
  1. An authorised teacher can select permitted questions for an assessment.
  2. Reuse does not expose restricted question content to students outside an assessment.
  3. Changes to a question do not silently alter the version associated with an existing attempt.
  4. Relevant question changes remain traceable.
- **Traceability:** FR-052, FR-053

#### US-044 — Attempt an online quiz

- **Priority:** Must
- **User story:** As a student with an active enrolment, I want to attempt an available quiz so that I can demonstrate my understanding of the course material.
- **Acceptance criteria:**
  1. Only eligible students can start an available quiz.
  2. The system applies the configured attempt and availability rules.
  3. Students cannot access another student's attempt.
  4. Submitted answers are associated with the correct student and assessment.
  5. Archived, Completed, Suspended and Removed enrolment states do not permit new attempts.
- **Traceability:** FR-054, FR-036, FR-037

#### US-045 — Save assessment progress and submit an attempt

- **Priority:** Must
- **User story:** As a student, I want my assessment progress to be saved and my completed attempt submitted so that my work is not unnecessarily lost and can be marked.
- **Acceptance criteria:**
  1. Supported in-progress answers are saved according to the assessment workflow.
  2. The student receives a clear indication of submission outcome.
  3. A submitted attempt is associated with its assessment and student.
  4. The system applies configured attempt limits and submission rules.
  5. Submission events are traceable.
- **Traceability:** FR-055, FR-056

### 5.7 Submissions, Grading and Feedback

#### US-046 — Submit an assignment with attachments

- **Priority:** Must
- **User story:** As a student, I want to submit assignment responses and permitted files so that my teacher can assess my work.
- **Acceptance criteria:**
  1. An eligible student can submit work for an available assignment.
  2. The system accepts multiple permitted attachments within configured file limits.
  3. File type and size validation is applied.
  4. The submission is associated with the correct student and assignment.
  5. The student receives confirmation of the submission outcome.
- **Traceability:** FR-056, FR-057

#### US-047 — Resubmit an assignment when permitted

- **Priority:** Must
- **User story:** As a student, I want to resubmit an assignment when resubmissions are permitted so that I can provide corrected or improved work.
- **Acceptance criteria:**
  1. Resubmission follows the assessment's configured rules.
  2. The system preserves the relevant submission history.
  3. The current submission is identifiable to authorised staff.
  4. Previous submissions are not silently overwritten.
- **Traceability:** FR-058

#### US-048 — Submit work after a deadline when permitted

- **Priority:** Must
- **User story:** As a student, I want the LMS to handle late submissions according to the Academy's approved assessment policy so that late work is treated consistently.
- **Acceptance criteria:**
  1. The system records the actual submission time.
  2. Late status is determined using the configured deadline and approved policy.
  3. Any penalty or exception follows an approved policy rather than an invented rule.
  4. Authorised staff can identify late submissions.
- **Traceability:** FR-059

#### US-049 — Request or receive an assessment extension

- **Priority:** Must
- **User story:** As a student, I want an authorised extension to be reflected in my assessment deadline so that approved additional time is recognised.
- **Acceptance criteria:**
  1. An authorised staff member can record an approved extension.
  2. The revised deadline is applied to the relevant student and assessment.
  3. The original deadline and extension history remain traceable.
  4. The system does not invent extension eligibility rules.
- **Traceability:** FR-060

#### US-050 — Review and grade submitted work

- **Priority:** Must
- **User story:** As a teacher, I want to review student submissions and assign marks so that student work can be assessed.
- **Acceptance criteria:**
  1. Teachers can access submissions only for authorised groups.
  2. Objective question types can be graded automatically where defined answer rules permit.
  3. Written responses can be marked by an authorised teacher.
  4. Marks are associated with the correct assessment attempt or submission.
  5. Grading actions are traceable.
- **Traceability:** FR-061, FR-062

#### US-051 — Provide private assessment feedback

- **Priority:** Must
- **User story:** As a teacher, I want to provide private feedback on an individual student's submission so that the student receives guidance without exposing it to other students.
- **Acceptance criteria:**
  1. Feedback is attached to the relevant assessment and submission.
  2. The student concerned and authorised staff can view it.
  3. Other students cannot view the feedback.
  4. Feedback history is preserved when work is resubmitted or a grade is corrected.
- **Traceability:** FR-063, FR-084

#### US-052 — Release grades and feedback

- **Priority:** Must
- **User story:** As a teacher, I want to release assessed results and feedback to eligible students so that they can review their performance.
- **Acceptance criteria:**
  1. Only authorised staff can release results.
  2. Students can view only their own released grades and feedback.
  3. Unreleased results are not exposed to students.
  4. Release actions are recorded where required.
- **Traceability:** FR-064

#### US-053 — Request an assessment review or appeal

- **Priority:** Must
- **User story:** As a student, I want to raise an assessment concern through the approved review process so that a disputed result can be considered.
- **Acceptance criteria:**
  1. A student can submit a review or appeal request for an eligible assessment.
  2. The request is associated with the relevant assessment and result.
  3. Authorised staff can review and record an outcome.
  4. The request and decision history remain traceable.
  5. The process follows Academy policy where policy details are required.
- **Traceability:** FR-065

#### US-054 — Correct a released grade

- **Priority:** Must
- **User story:** As an authorised teacher or Academy Administrator, I want to correct a grade with a recorded reason so that errors can be fixed without concealing the original result.
- **Acceptance criteria:**
  1. Only authorised roles can correct a grade.
  2. A reason is required.
  3. The previous and corrected values are retained in the history.
  4. The actor and timestamp are recorded.
  5. Relevant users are notified according to the configured process.
- **Traceability:** FR-066, FR-095

#### US-055 — View assessment history

- **Priority:** Must
- **User story:** As a student or authorised staff member, I want to view the permitted history of assessment attempts, submissions, marks and feedback so that the assessment record is understandable.
- **Acceptance criteria:**
  1. Students can view their own permitted assessment history.
  2. Teachers can view history for currently authorised groups.
  3. Academy Administrators can review records within their authority.
  4. Resubmissions and grade corrections do not silently erase earlier records.
- **Traceability:** FR-067, FR-068

#### US-056 — Manage assessment availability and attempts

- **Priority:** Must
- **User story:** As a teacher, I want to manage assessment availability and permitted attempts so that students complete assessments under the intended conditions.
- **Acceptance criteria:**
  1. Teachers can configure availability and attempt rules within supported options.
  2. The system enforces those configured rules.
  3. Students cannot start attempts outside permitted availability.
  4. Changes to important assessment settings are traceable.
- **Traceability:** FR-069, FR-070

#### US-057 — Review marking and assessment outcomes

- **Priority:** Must
- **User story:** As a teacher or Academy Administrator, I want to review assessment outcomes so that marking quality and student results can be monitored.
- **Acceptance criteria:**
  1. Authorised staff can review relevant marks and assessment outcomes.
  2. Views respect group, course and institutional permissions.
  3. Results distinguish Mathematics and Physical Sciences where applicable.
  4. The LMS does not present supplementary results as official school promotion decisions.
- **Traceability:** FR-071, FR-072

#### US-058 — Manage question and assessment corrections

- **Priority:** Must
- **User story:** As an authorised teacher, I want to correct an assessment or question issue while preserving affected attempt records so that errors can be addressed fairly.
- **Acceptance criteria:**
  1. Only authorised staff can make relevant corrections.
  2. Affected assessments, questions and attempts remain identifiable.
  3. Corrections do not silently rewrite historical student responses.
  4. The change and its reason are recorded where required.
- **Traceability:** FR-073

### 5.8 Learning Progress and Interventions

#### US-059 — Set and review learning goals

- **Priority:** Must
- **User story:** As a student with teacher support, I want to view and work towards relevant learning goals so that I can focus on improving my understanding.
- **Acceptance criteria:**
  1. Permitted learning goals can be recorded for a student.
  2. Students can view their own goals.
  3. Assigned teachers can review goals for authorised students.
  4. Goal progress can be updated without erasing prior relevant history.
- **Traceability:** FR-075

#### US-060 — Identify students who may need support

- **Priority:** Must
- **User story:** As a teacher, I want to review learning progress and assessment information so that I can identify students who may benefit from additional support.
- **Acceptance criteria:**
  1. Teachers can review relevant progress information for authorised groups.
  2. The system can present indicators based on available learning data.
  3. Indicators support human judgement and do not automatically make consequential decisions about students.
  4. Access to student information follows role permissions.
- **Traceability:** FR-074, FR-076

#### US-061 — Record and follow up on a learning intervention

- **Priority:** Must
- **User story:** As a teacher or Academy Administrator, I want to record a learning-support intervention and its follow-up so that support actions and outcomes can be reviewed.
- **Acceptance criteria:**
  1. Authorised staff can record an intervention and relevant context.
  2. A follow-up observation or outcome can be added.
  3. Earlier intervention records are preserved.
  4. Relevant assessment and progress information can be considered alongside the intervention.
  5. The system does not automatically label or make consequential decisions about a student.
- **Traceability:** FR-077

#### US-062 — Review learning analytics

- **Priority:** Should
- **User story:** As a teacher or Academy Administrator, I want to review learning analytics so that I can identify trends and possible areas where students need support.
- **Acceptance criteria:**
  1. Analytics can identify common topic difficulties and assessment-performance trends where data exists.
  2. Analytics can summarise lesson engagement and completion.
  3. Authorised staff can identify students who may benefit from support.
  4. Intervention outcomes can be reviewed where relevant data exists.
  5. Teachers see authorised group insights and Academy Administrators see permitted institution-level insights.
  6. Analytics do not make automatic promotion, retention, disciplinary or other consequential decisions.
- **Traceability:** FR-078

### 5.9 Attendance

#### US-063 — Create a learning session

- **Priority:** Must
- **User story:** As a teacher, I want to create a learning session for an assigned group so that attendance can be recorded against an actual teaching session.
- **Acceptance criteria:**
  1. The session is associated with a group the teacher is authorised to manage.
  2. The teacher can record the session date and relevant information.
  3. The session can identify a delivery context such as online or in person.
  4. The feature does not require a central Academy timetable.
  5. Session creation is traceable.
- **Traceability:** FR-079

#### US-064 — Record student attendance

- **Priority:** Must
- **User story:** As a teacher, I want to record attendance for students in a learning session so that the Academy has an accurate attendance record.
- **Acceptance criteria:**
  1. Supported initial statuses are Present, Absent and Excused.
  2. Attendance is recorded against a specific session, student and group.
  3. The recording teacher and timestamp are retained.
  4. Teachers can record attendance only for authorised groups.
  5. Login activity or recorded-video viewing does not automatically count as attendance.
- **Traceability:** FR-080

#### US-065 — Correct an attendance record

- **Priority:** Must
- **User story:** As an authorised teacher or Academy Administrator, I want to correct an attendance record with a reason so that mistakes can be fixed while preserving the original entry.
- **Acceptance criteria:**
  1. The previous attendance value is preserved.
  2. A reason is required for the correction.
  3. The corrected value, actor and timestamp are recorded.
  4. Academy Administrators can review attendance history within their institution.
  5. Students can view their own permitted attendance records.
- **Traceability:** FR-081, FR-095

### 5.10 Announcements and Notifications

#### US-066 — Publish a group announcement

- **Priority:** Must
- **User story:** As a teacher, I want to publish an announcement to an assigned group so that its students receive relevant course information.
- **Acceptance criteria:**
  1. A teacher can publish only to groups they are authorised to manage.
  2. The announcement records its author and publication date/time.
  3. Students in the target group can view it.
  4. Students outside the target group cannot access a restricted announcement.
  5. Announcement history is retained according to policy.
- **Traceability:** FR-082

#### US-067 — Publish an Academy-wide announcement

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to publish an announcement to eligible users in the institution so that important Academy information can be communicated.
- **Acceptance criteria:**
  1. The announcement is limited to the administrator's institution.
  2. The author and publication date/time are recorded.
  3. Eligible institutional users can view it.
  4. The academy-level function cannot publish across institutions.
- **Traceability:** FR-083

#### US-068 — Receive in-platform notifications

- **Priority:** Must
- **User story:** As a student or teacher, I want to receive in-platform notifications about relevant learning and account events so that I can stay informed about activity requiring my attention.
- **Acceptance criteria:**
  1. Supported events include announcements, new assignments or quizzes, upcoming deadlines, submission confirmations, feedback, released grades and relevant course updates.
  2. Notifications are delivered only to users entitled to the related information.
  3. Users can identify new or unread notifications.
  4. Notification links do not bypass normal access checks.
- **Traceability:** FR-085

#### US-069 — Receive email notifications

- **Priority:** Must
- **User story:** As a student or teacher, I want to receive configured email notifications for important learning and account events so that I can remain informed when I am not using the LMS.
- **Acceptance criteria:**
  1. Supported categories include important announcements, assignments or quizzes, deadlines, released grades or feedback and account-related messages.
  2. Notifications are sent to appropriate verified addresses.
  3. User preferences and Academy-wide policies are respected.
  4. Emails do not expose another student's private information.
  5. Delivery failures can be identified for operational follow-up.
  6. WhatsApp notifications are not part of the MVP.
- **Traceability:** FR-086

#### US-070 — Manage notification preferences

- **Priority:** Should
- **User story:** As a student or teacher, I want to manage the notification preferences the Academy permits me to control so that I receive relevant communications.
- **Acceptance criteria:**
  1. Users can view available notification preferences.
  2. Students can change eligible personal preferences.
  3. Teachers can manage settings within their authority.
  4. Academy Administrators can manage institution-wide notification policies.
  5. Mandatory security or operational messages cannot be disabled where policy requires delivery.
- **Traceability:** FR-087

### 5.11 Reporting and Analytics

#### US-071 — View an individual academic report

- **Priority:** Must
- **User story:** As a student, assigned teacher or Academy Administrator, I want to view an individual academic report within my permissions so that learning performance and progress can be understood.
- **Acceptance criteria:**
  1. The report can include assessment marks, averages, progress, attendance, lesson completion and improvement areas where data exists.
  2. Students can access only their own report.
  3. Teachers can access reports for currently assigned students.
  4. Academy Administrators can access reports within their institution.
  5. Mathematics and Physical Sciences results are distinguishable.
  6. Reports do not claim to represent official school promotion decisions.
- **Traceability:** FR-088

#### US-072 — View group performance reports

- **Priority:** Must
- **User story:** As a teacher or Academy Administrator, I want to view group performance and attendance reports so that I can understand group-level learning outcomes.
- **Acceptance criteria:**
  1. Reports can summarise group assessment performance and attendance trends.
  2. Reports can identify common learning gaps where data is available.
  3. Teachers see only their authorised groups.
  4. Academy Administrators can view groups within their institution.
  5. Student-level details are protected according to role permissions.
- **Traceability:** FR-089

#### US-073 — Filter reports by subject and date range

- **Priority:** Must
- **User story:** As an authorised teacher or Academy Administrator, I want to filter academic reports by subject and date range so that I can examine relevant learning periods and subjects.
- **Acceptance criteria:**
  1. Mathematics and Physical Sciences can be reported separately.
  2. Reports can be filtered by a selected date range.
  3. Results respect academic-year, term, course and group context where applicable.
  4. Access restrictions remain in force after filtering.
- **Traceability:** FR-090

#### US-074 — Share an authorised report with a parent or guardian

- **Priority:** Should
- **User story:** As an authorised Academy Administrator or teacher, I want to share an approved student report with a verified parent or guardian through an Academy-approved channel where authorised so that relevant learning information can be communicated.
- **Acceptance criteria:**
  1. The MVP does not provide a parent or guardian account or portal.
  2. Only approved report information may be shared.
  3. Recipient identity and sharing authority are verified according to Academy policy.
  4. The sharing action is recorded where required.
  5. The report does not expose unrelated students' information.
- **Traceability:** FR-091

### 5.12 Data Import and Export

#### US-075 — Export permitted reports

- **Priority:** Must
- **User story:** As a student, teacher or Academy Administrator, I want to export reports in supported formats so that I can retain or use information for an authorised purpose.
- **Acceptance criteria:**
  1. PDF and CSV exports are supported for applicable reports.
  2. Students can export only their own permitted reports.
  3. Teachers can export reports for assigned groups.
  4. Academy Administrators can export institution-level reports within their authority.
  5. Exported information respects role, institution and group boundaries.
  6. Sensitive and bulk administrative exports are audited.
  7. Exported files contain only fields permitted for the requesting user.
- **Traceability:** FR-092

#### US-076 — Import student records using CSV

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to import student records using an approved CSV template so that initial or updated student information can be entered efficiently.
- **Acceptance criteria:**
  1. The system provides or documents the required CSV structure.
  2. Uploaded files are validated for structure and required fields.
  3. Missing, invalid and potential duplicate records are identified.
  4. The administrator can preview the proposed import before confirmation.
  5. The system reports successful, rejected and skipped records.
  6. Existing academic records are not silently overwritten.
  7. Import activity and outcome are recorded.
- **Traceability:** FR-093

#### US-077 — Import teacher, group and enrolment data

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to import supported teacher, group-membership and enrolment data using approved CSV templates so that related administrative records can be loaded consistently.
- **Acceptance criteria:**
  1. Each supported import type has a defined template and validation rules.
  2. Referenced users, courses and groups must be valid and within the administrator's institution.
  3. Potential duplicates and invalid relationships are identified before confirmation.
  4. The administrator can preview proposed changes.
  5. The system reports successful, rejected and skipped records.
  6. The import does not silently overwrite existing academic records.
  7. Import activity is audited.
- **Traceability:** FR-094

### 5.13 Audit, Support and Administration

#### US-078 — Maintain an audit history

- **Priority:** Must
- **User story:** As the Academy, I want significant security, academic and administrative events recorded so that important actions can be traced and reviewed.
- **Acceptance criteria:**
  1. Relevant events record actor, action, target, timestamp and outcome.
  2. A reason is recorded for actions that require one.
  3. Important changes preserve previous and new values where appropriate.
  4. Failed sensitive actions are logged where appropriate.
  5. Passwords, tokens, secrets and authentication credentials are never written to audit records.
  6. Ordinary users cannot alter or delete audit history.
- **Traceability:** FR-095

#### US-079 — Review audit records

- **Priority:** Must
- **User story:** As an authorised Academy or Platform Administrator, I want to review audit records within my authority so that I can investigate relevant activity.
- **Acceptance criteria:**
  1. Academy Administrators can review relevant events for their institution.
  2. Platform Administrators can review platform-level security and operational events within their authority.
  3. Access to audit records is controlled and may itself be audited.
  4. Audit records cannot be altered through ordinary administrative interfaces.
  5. Retention follows the approved policy.
- **Traceability:** FR-096

#### US-080 — Submit a technical support request

- **Priority:** Must
- **User story:** As a student or teacher, I want to submit a technical support request through the LMS so that I can report a problem affecting my use of the platform.
- **Acceptance criteria:**
  1. The user can submit a description of a technical problem.
  2. The request is associated with the reporting user and relevant context where available.
  3. The user can view the status of their own request.
  4. Support requests do not expose unrelated users' private records.
  5. The submission is timestamped.
- **Traceability:** FR-097

#### US-081 — Manage support requests and incidents

- **Priority:** Must
- **User story:** As an authorised Academy or Platform Administrator, I want to manage support requests and technical incidents so that reported issues can be tracked through resolution.
- **Acceptance criteria:**
  1. Supported statuses are Open, In Progress, Resolved and Closed.
  2. Authorised staff can assign or update status and add resolution notes.
  3. Incident records retain relevant timestamps and responsible staff.
  4. Academy Administrators manage academy-level issues within their institution.
  5. Platform Administrators manage platform-level incidents.
  6. Users receive appropriate status updates.
- **Traceability:** FR-098

#### US-082 — Classify incident severity

- **Priority:** Should
- **User story:** As an authorised Academy or Platform Administrator, I want to classify incident severity so that issues can be prioritised for operational attention.
- **Acceptance criteria:**
  1. Supported levels are Critical, High, Medium and Low.
  2. Classification follows documented incident definitions.
  3. Staff can record progress and escalation.
  4. Severity changes and significant actions are traceable.
  5. Response and resolution targets remain subject to an approved operational policy.
- **Traceability:** FR-099

#### US-083 — Manage Academy-level settings

- **Priority:** Must
- **User story:** As an Academy Administrator, I want to manage permitted institution-level settings so that the LMS reflects the Academy's operational configuration.
- **Acceptance criteria:**
  1. Administrators can manage permitted settings such as notification policy and relevant academic configuration.
  2. They cannot change platform-wide security settings beyond their authority.
  3. Settings apply only to their institution.
  4. Significant changes are audited.
- **Traceability:** FR-100

#### US-084 — Manage platform-level settings

- **Priority:** Must
- **User story:** As a Platform Administrator, I want to manage platform-level configuration and operational controls so that the LMS can be maintained securely and consistently.
- **Acceptance criteria:**
  1. Platform functions are restricted to authorised Platform Administrators.
  2. Institution-level boundaries remain enforced.
  3. Platform administration does not automatically grant unrestricted access to student academic records.
  4. Significant platform configuration and permission changes are audited.
- **Traceability:** FR-101

## 6. Functional Requirement Traceability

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

## 7. Non-Functional Requirement Considerations

User stories describe functional outcomes. They must also comply with the approved non-functional requirements, including:
- Security, authentication, authorisation, privacy and institutional data isolation.
- Performance and concurrency targets.
- Availability, backup, recovery and data-integrity targets.
- Accessibility and responsive usability.
- Maintainability, testability, auditability and operational support.

The applicable NFR identifiers should be linked to individual stories or acceptance tests in the Requirements Traceability Matrix and test-planning artefacts. This document does not duplicate the full NFR catalogue.

## 8. Dependencies and Policy Constraints

The following areas depend on decisions or validation recorded in the requirements documents:
- Personal-information and academic-record retention periods.
- Consent and guardian-authorisation procedures for learners who are minors.
- Assessment weighting, marking rubrics, late-submission penalties and numerical marking tolerances.
- Identity-verification procedure for administrator-assisted account recovery.
- File-size, file-count and permitted-file-type limits.
- Notification defaults and incident response/resolution targets.
- Report-sharing authority and approved parent/guardian communication channels.

A story must not be treated as permission to invent these policies. Affected functionality must remain configurable or be deferred until the relevant policy is approved.

## 9. Deferred and Excluded Capabilities

The following are not represented as committed MVP user stories because they are outside the agreed MVP:
- Official school promotion, retention or grade-progression decisions.
- Parent/guardian accounts or portal.
- Native Android or iOS applications.
- Built-in live video conferencing.
- AI tutoring.
- Self-service institution registration or full multi-tenant administration.
- Complex subscriptions and billing.
- Full offline course access or advanced offline synchronisation.
- Central Academy timetable management or automated teacher rotation.
- Stable-matching or preference-based teacher allocation.
- WhatsApp notifications or direct student-to-teacher messaging.
- Automated certificate generation or certificate verification.

Any future inclusion requires separate discovery, impact analysis and approval.

## 10. Review and Approval

All 84 user stories (US-001–US-084) in this version have been reviewed and approved by the Project Owner on 15 December 2026. This establishes the user-stories baseline for the current requirements set.

The Project Owner is the final decision-maker for this project. Simulated user and operational perspectives may be used to evaluate completeness, usability, security and policy implications, but do not represent additional real-world project owners or stakeholders.

Approval confirms the intended user outcomes and acceptance criteria. It does not by itself confirm technical feasibility, legal compliance, implementation completion or release acceptance. Changes to an approved story should be managed through the project's requirements change process and traceability records.

## 11. Change History

| Version | Date | Change |
|---|---|---|
| 0.1 | 15 December 2026 | Created the user-stories document with 84 uniquely identified stories, acceptance criteria, priorities, functional-requirement traceability, scope constraints and review status. |
| 0.2 | 15 December 2026 | Recorded Project Owner approval of all 84 user stories and established the user-stories baseline. |
