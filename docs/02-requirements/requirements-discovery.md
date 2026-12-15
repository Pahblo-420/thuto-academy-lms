# Requirements Discovery

**Project:** Thuto Academy of Excellence Learning Management System (LMS)  
**Status:** Consolidated requirements-discovery draft — pending stakeholder validation and formal baseline approval  
**Last updated:** 15 December 2026

> This document consolidates requirements and decisions confirmed during discovery. It is not yet the formal Software Requirements Specification (SRS). Requirements remain provisional until reviewed and approved by the relevant stakeholders. Unresolved policy, legal, cost and technical decisions are identified separately.

## 1. Introduction

Thuto Academy of Excellence requires a responsive web-based Learning Management System (LMS) to support supplementary teaching and learning for Grades 10 and 11 Mathematics and Physical Sciences.

Thuto Academy operates as an extra-classes and supplementary academic-support provider, not as a school. The LMS will help teachers deliver learning materials, assignments, quizzes, feedback and additional academic support. It will help students monitor their learning and help the Academy understand where further support is needed.

Official school promotion, retention and grade-progression decisions remain the responsibility of each learner's school. The LMS must not make, imply or represent itself as making those official decisions.

The initial release focuses on asynchronous learning. Students access published lessons and resources independently, while teachers manage learning activities, assessments and support for their assigned groups.

The system will initially serve Thuto Academy. Its architecture should allow future multi-institution expansion, but complex multi-tenant administration is not part of the MVP.

## 2. Purpose of Requirements Discovery

This activity identifies user needs, system capabilities, business rules, scope boundaries, quality expectations, constraints and unresolved questions. Its outcomes inform the Software Requirements Specification (SRS), functional and non-functional requirements, user stories, use cases, acceptance criteria and subsequent system design.

This document records the agreed discovery baseline. It is intended to be reviewed and refined before requirements are formally baselined.

## 3. Project Context and Scope

### 3.1 Initial users and roles

The initial user categories are:

- Students.
- Teachers.
- Academy Administrators.
- Platform Administrators.

A user account may hold more than one role. Users with multiple roles select an active role after signing in and can switch roles without signing out. The active role must be clearly displayed, and navigation and available actions must reflect that role. Switching roles must never bypass server-side permissions.

### 3.2 Academic scope

- Grades 10 and 11.
- Mathematics.
- Physical Sciences.
- Supplementary academic instruction and support.
- Academic years and terms to organise courses, groups, assessments, attendance and reports.

### 3.3 Delivery model

- Responsive web application for mobile, tablet and desktop.
- Primarily asynchronous learning using recorded videos, PDFs, notes, text materials, images, diagrams, worksheets and exercises.
- YouTube is the primary recorded-video delivery method for the MVP.
- Teachers manage learning activities for their assigned groups.
- Students access content and activities associated with their current enrolments and permissions.
- Attendance is recorded against teacher-created learning sessions; logging in or watching a recorded video does not itself count as attendance.

### 3.4 MVP scope

The MVP is expected to include:

- Authentication, account activation, password reset and role-based access.
- Student, teacher and administrator account management.
- Institution boundary foundations for Thuto Academy and future expansion.
- Course, subject, academic year, term and group management.
- Student registration, enrolment and group placement.
- Enrolment lifecycle and group-transfer history.
- Teacher assignment and replacement.
- Modules, lessons, learning resources and YouTube video embedding.
- Resource, lesson, course and module version history.
- Assignments, quizzes, question banks, submissions, attempts and grading.
- Quiz and question sharing among authorised Thuto Academy teachers.
- Assessment deadlines, extensions, resubmissions, late-submission rules and attempt controls.
- Assessment appeals, grade reviews and authorised grade corrections.
- Learning progress, academic performance, learning goals and interventions.
- Announcements, private submission feedback and in-platform/email notifications.
- Teacher-created learning sessions and session-based attendance.
- Dashboards, analytics, reports, PDF/CSV exports and controlled CSV imports.
- Audit logging, backups, recovery, security and privacy controls.
- Student support requests and technical incident tracking.

### 3.5 Initial-release exclusions

The following are outside the MVP:

- Official school promotion, retention or grade-progression decisions.
- Native Android/iOS applications.
- Built-in live video conferencing.
- Parent/guardian portal or parent/guardian login.
- AI tutor.
- Self-service registration of additional institutions.
- Full multi-tenant administration and institution subscription management.
- Complex subscriptions and billing.
- Advanced offline course access and full offline synchronisation.
- Central academy timetable management.
- Automated teacher rotation or preference-based teacher allocation.
- Stable-matching or other preference-based teacher allocation.
- WhatsApp notifications.
- Direct student-to-teacher messaging.
- Automated certificate generation and certificate verification.

Deferred items may be reconsidered in a later release only when supported by validated stakeholder needs, policy and an agreed release plan.

## 4. User Roles and Responsibilities

### 4.1 Student

Students can:

- Sign in to their accounts and manage permitted account details.
- View courses and groups for which they have current access.
- Access published and available lessons and learning resources.
- Watch embedded videos and mark lessons as completed.
- Complete and submit assignments and quizzes.
- Attach permitted files to assignment submissions.
- Resume eligible unfinished quiz attempts.
- View released grades, feedback and their own academic history.
- View relevant group and academy announcements.
- Receive configured in-platform and email notifications.
- View their own attendance, learning progress, goals and intervention information made available to them.
- Request assignment deadline extensions.
- Request a review of a released assessment result.
- Report technical problems through the support process.

Students must not access other students' private academic records, submissions, feedback, attendance or unauthorised groups.

### 4.2 Teacher

Teachers can:

- Manage modules, lessons and resources for their assigned groups.
- Upload learning resources and add YouTube video embeds.
- Publish lessons immediately or schedule publication and, where configured, unpublication.
- Create assignments, quizzes and questions.
- Manage their own question banks and share selected quizzes/questions with authorised Thuto Academy teachers.
- Reuse shared quiz content as-is or create an independent copy and customise it.
- Configure assessment availability, deadlines, attempts, time limits, late submissions and result-release settings.
- Review submissions, grade work, override automatic marks with a reason and provide feedback.
- Review extension requests and assessment appeals for assigned groups.
- Authorise additional attempts or deadline extensions within their authority.
- Publish announcements to assigned groups.
- Create learning sessions and record/correct attendance for assigned groups.
- Monitor academic performance, progress, learning goals and interventions for assigned groups.
- View reports only for groups and students within their authorised teaching responsibilities.
- Review and respond to student technical-support requests within their authority.

Teachers may only manage assigned groups and access the academic records necessary for their current responsibilities, unless an administrator grants additional authorised access. A previous teacher loses access to a group after replacement unless separately authorised. Historical actions remain attributed to the person who performed them.

### 4.3 Academy Administrator

Academy Administrators can:

- Create, activate, deactivate and manage student and teacher accounts within their institution.
- Manage account recovery and permitted profile corrections.
- Create and manage courses, subjects, academic years and terms.
- Create groups within courses and assign teachers.
- Enrol students, place them into groups and manage transfers.
- Manage enrolment states, restore eligible enrolments and remove incorrect enrolments.
- Replace teachers while preserving group and academic history.
- Manage course and group adoption of published course versions.
- Oversee lessons, resources, assessments, shared questions and quizzes.
- Oversee academic activity, attendance, learning progress, interventions and reports.
- Publish academy-wide announcements.
- Review extension requests, appeals, escalations and authorised grade corrections.
- Import and export authorised academic and administrative information.
- Review audit records and technical support incidents within their authority.
- Manage academy-level notification policies and operational settings.

Academy Administrators are restricted to their assigned institution.

### 4.4 Platform Administrator

Platform Administrators manage platform-level technical and administrative functions, including:

- Platform configuration and security.
- Institution provisioning and institution-level boundaries.
- Creation, deactivation and controlled recovery of Academy Administrator accounts.
- Platform-wide permissions and predefined role configuration.
- Platform-wide operational monitoring and incident management.
- Platform-level audit and security oversight.

Platform Administrator status does not automatically grant unrestricted access to student academic information. Access to institutional or student data must be justified, authorised, limited and auditable.

Platform Administrator accounts are created through controlled initial setup or authorised provisioning. There is no public administrator registration.

### 4.5 Multiple roles and role switching

- A user may hold multiple roles on one account, for example Teacher and Academy Administrator.
- A user with multiple roles selects an active role after sign-in.
- The user can switch active roles without signing out.
- The interface clearly identifies the active role.
- Navigation and actions reflect the active role.
- Role switching does not grant permissions the user does not possess.
- The backend enforces permissions for every protected action.
- Relevant role and permission changes, and role switching where appropriate, are recorded in audit history.

### 4.6 Institutional boundaries

- Each institution is a distinct administrative and data-access boundary.
- Academy Administrators operate only within their assigned institution.
- Teachers access only authorised groups within their institution.
- Students access only their own permitted records and current enrolments.
- Platform Administrators manage platform operations without automatic unrestricted access to student records.
- Institutional isolation is enforced by backend and data-layer controls, not merely by the user interface.
- Cross-institution access must be rejected unless a specifically authorised platform function permits it, and relevant attempts must be logged.

## 5. Student Needs and Requirements

### 5.1 Registration, identity and account activation

- Administrators register students; students do not self-register in the MVP.
- Registration creates a student account. Enrolment associates that account with a course and group. These are separate processes.
- Students receive secure account activation instructions, such as a time-limited email activation link.
- Students establish their own password through the activation process.
- Permanent passwords must never be sent in plain text.
- Each user has a unique internal system identifier.
- Each student also has a unique Academy-assigned student number.
- Verified email addresses are unique for authentication.
- Potential duplicates are flagged for administrative investigation; matching names or contact details must not trigger automatic merging.
- Any approved duplicate-account merge requires explicit administrator confirmation, preservation of relevant academic records and an audit record identifying who performed it, when and why.

### 5.2 Student profile information

The student profile may include:

- Academy student number.
- Full name.
- Email address and verification status.
- Contact number.
- Grade level or current academic placement.
- Account status.
- Registration date.
- Emergency contact information only where necessary, authorised and justified.

Students may update permitted contact details. Student number, identity-related information, grade level and academic placement are administrator-controlled. Changes to important profile information record the previous and new values, actor and timestamp. A new email address must be verified before it becomes the active verified address. The previous address is retained only in restricted audit history according to the retention policy and cannot continue authenticating after the change is completed.

### 5.3 Academic placement and historical access

Thuto Academy provides supplementary education. Official academic promotion, retention and grade-progression decisions remain the responsibility of the learner's school. The LMS must not make or claim to make these decisions.

- The LMS records the student's current academic placement as provided or confirmed by an authorised Academy Administrator.
- Students may receive supplementary instruction for different grade levels and subjects according to their academy enrolments.
- A change in academic placement does not itself constitute an official school promotion decision by Thuto Academy.
- Access to previous course materials and academic history is governed by the enrolment state.
- Completed enrolments provide permitted read-only access to historical learning materials and academic records.
- New submissions, assessment attempts and other interactive activities are not permitted under completed enrolments.
- Authorised administrators may reopen a completed enrolment to Active. The actor, date, reason and action are recorded.
- Historical submissions, assessment results, feedback and lesson-completion records must be preserved.

### 5.4 Enrolment lifecycle and course access

Administrators control enrolments. Students see courses for which they are enrolled and authorised.

The LMS distinguishes the following enrolment states:

- **Active:** access to currently available course materials, lessons and permitted activities.
- **Archived:** read-only access to permitted historical course materials and academic history; no new interactive activities.
- **Suspended:** temporary restriction of access to course materials and activities; records are preserved.
- **Completed:** course requirements have been marked complete by an authorised administrator; read-only access to permitted materials and academic history; no new submissions or assessment attempts.
- **Removed:** the enrolment association and access are revoked. Removal is not an archived state and does not retain student access to that course through the removed enrolment.

Additional rules:

- Registration and enrolment are separate.
- Removing an incorrect enrolment must not delete the student's account or unrelated academic records.
- Removing an enrolment requires a reason and creates an audit record.
- Administrators may restore an Archived enrolment to Active, with actor, date and reason recorded.
- Administrators may suspend and reactivate an enrolment, with actor, date and reason recorded.
- Administrators may reopen a Completed enrolment to Active, preserving history and recording actor, date and reason.
- Administrators manually mark enrolments Completed after confirming the applicable Academy course requirements. Automatic completion criteria are not part of the initial requirement.
- Backend access checks enforce enrolment status. Hiding interface elements alone is insufficient.
- Retention and lawful disposal of records are governed by an approved retention policy.

### 5.5 Group membership and transfers

- A student may belong to only one group per course at a time, but may belong to different groups in different courses.
- Administrators manage group placement.
- A transfer ends the previous group membership and starts membership in the destination group.
- Previous submissions, grades, feedback and completed-lesson history are preserved.
- After transfer, the student cannot access the previous group's future activities.
- The student cannot access other students' private records in either group.
- Group membership history and academic records are represented separately.
- The student receives access to the destination group's currently available content and activities according to the destination enrolment and permissions.

### 5.6 Account deactivation and reactivation

- All user account types support Active and Deactivated states.
- An authorised administrator can deactivate an account within their authority.
- Deactivation prevents login and revokes active sessions.
- Deactivation preserves academic, teaching, administrative and audit records as required by the retention policy.
- An authorised administrator may reactivate an account.
- Deactivation is the normal account-lifecycle action; ordinary administrative workflows do not permanently delete accounts.
- Personal-information deletion or anonymisation is handled separately under approved legal and retention policies.
- Platform Administrator deactivation and recovery must be controlled to avoid loss of platform administration capability.

### 5.7 Learning progress

Students can see:

- Lessons viewed.
- Lessons marked completed.
- Course and module completion progress.
- Assignments and quizzes completed, submitted or outstanding.
- Assessment marks and feedback when released.
- Their own attendance records.
- Their own learning goals and permitted intervention information.

Viewing a lesson is not proof of understanding and is distinct from marking it completed or achieving an assessment result. Engagement indicators must not be presented as proof of mastery.

### 5.8 Assessments and submissions

- Students access assessments assigned to their current groups while available.
- Quiz answers are automatically saved as students work.
- Eligible unfinished attempts can be resumed while the assessment remains available and the attempt remains valid.
- The system indicates whether answers are saved, pending synchronisation or failed to synchronise.
- Submitted attempts are protected against accidental overwriting.
- Submission timestamps and attempt history are retained.
- Students may attach multiple permitted PDF and image files to one assignment submission, including images of handwritten Mathematics and Physical Sciences workings.
- File count, file size and file type are subject to configured limits and validation.
- Attachments remain associated with the relevant submission and inherit its access permissions.
- Results and feedback are visible according to the teacher-configured release policy.

### 5.9 Resubmissions, late submissions and extensions

- Teachers configure whether an assignment allows resubmission and the permitted resubmission rules.
- Previous submissions are preserved; a new submission must not silently overwrite the history of an earlier submission.
- The system identifies the applicable submission version for grading and records submission timestamps.
- Teachers configure whether late submissions are accepted.
- Late submissions are clearly identified.
- Any late penalty must follow an Academy-approved policy and be visible to authorised users.
- Administrators may authorise individual deadline extensions.
- Students may request an extension and provide a reason.
- Teachers review requests for their assigned groups and approve or reject them.
- Academy Administrators may override a decision when authorised.
- An approved extension changes only the relevant student's deadline.
- Requests, decisions, reasons, revised deadlines and responsible users are recorded.
- Extension and grading adjustments are auditable.

### 5.10 Assessment appeals and grade disputes

- Students may request a review of a released assessment result and provide a reason.
- The responsible teacher reviews the request and may uphold or correct the result.
- An Academy Administrator may escalate or independently review a dispute when authorised.
- Original and revised grades are preserved.
- Decisions, reasons, actors and timestamps are recorded.
- Students are notified of the outcome through configured channels.
- Authorised teachers may also correct a grade independently of a student appeal.
- Independent corrections require a reason, preserve the original result and record the revised result, actor and timestamp.
- Students are notified when a released grade is corrected, subject to notification policy.
- Academy Administrators provide oversight of grade corrections.

### 5.11 Learning goals and targets

- Teachers can set learning goals for individual students and groups.
- Goals may be subject-specific or topic-specific.
- Examples include mastering a Mathematics topic, improving understanding in Physical Sciences, completing outstanding learning activities or improving assessment performance.
- Students can view their own goals and progress.
- Teachers can update goals and record outcomes.
- Completed, revised and historical goals remain traceable.
- Goals support learning and motivation; they do not determine official school promotion.

### 5.12 Student performance interventions

The LMS must support the Academy's supplementary-support model by allowing authorised teachers to identify learning needs and record interventions.

- Teachers can identify subject- and topic-specific learning difficulties.
- Teachers can record recommended support actions, such as extra exercises, revision activities or additional tutoring.
- Teachers can record follow-up observations and outcomes.
- The system can track whether a student's performance or understanding improves after an intervention.
- Authorised teachers and administrators can review relevant intervention history.
- Students may view appropriate information about their own learning goals and support activities.
- Intervention records are private, access-controlled and retained according to policy.
- The system supports professional judgement and must not automatically label a student as a failure.

### 5.13 Communication and support

Students can:

- View relevant group and academy-wide announcements.
- View private feedback on their own submissions.
- Receive configured in-platform and email notifications.
- Manage eligible notification preferences where Academy policy permits.
- Submit technical support requests and view their status.

Direct student-to-teacher messaging is excluded from the MVP. Parent/guardian login and a parent portal are also excluded from the MVP.

## 6. Teacher Needs and Requirements

### 6.1 Group and teacher assignment

- Administrators assign teachers to course groups.
- Each group has one assigned teacher in the initial model.
- Teachers manage and monitor only their authorised groups.
- An administrator can replace Teacher A with Teacher B while retaining the existing group, students, assignments, submissions, grades, feedback and learning history.
- The replacement teacher inherits management responsibility for the group and its existing activities.
- The previous teacher loses access unless separately authorised.
- Historical authorship and grading attribution remain preserved.
- Teacher account deactivation does not delete teaching records. Administrators can reassign existing groups while previous actions remain attributed to the original teacher.

### 6.2 Course content management

The content hierarchy is:

**Course → Modules → Lessons → Learning Resources**

Administrators create and manage courses and groups. Teachers manage modules, lessons and resources within their authorised teaching responsibilities.

Teachers can:

- Create and edit modules and lessons.
- Add learning resources.
- Reorder modules and lessons.
- Save drafts before publication.
- Publish immediately or schedule publication for a future date/time.
- Optionally schedule unpublication.
- Edit or change publication schedules.
- Archive content that is no longer active.

Students only access lessons that are published and currently available to their group. Draft, published and archived content are distinct states. The backend enforces availability dates and group permissions. When a lesson becomes unavailable, access is blocked while learning progress and assessment records are retained.

### 6.3 Learning resources, secure storage and YouTube

Supported resource types include PDFs, text/notes, images/diagrams, worksheets/exercises and recorded videos.

- Actual files are stored in secure cloud/object storage, not directly in the application database.
- The database stores file metadata and storage references.
- Access is controlled by institution, course, group, enrolment and user permissions.
- Knowing a file URL must not be sufficient to access a restricted resource; secure, time-limited links may be used.
- File uploads require type and extension validation, configurable size limits, safe server-generated filenames and appropriate security checks.
- Malware scanning should be used where practical.
- Upload, replacement and deletion events are auditable.
- Backups must include learning resources as well as database records.
- Teachers can add standard YouTube or YouTube embed URLs to lessons.
- Videos are embedded directly in the LMS and organised by course, module and lesson.
- Teachers can provide video titles and descriptions and update or replace links.
- Submitted URLs are validated and YouTube embedding restrictions are respected.
- Unavailable or non-embeddable videos produce a helpful message.
- Access to the lesson and its video remains subject to course and group permissions.
- YouTube is the primary video delivery provider for the MVP; other providers may be considered later.

### 6.4 Resource versioning

- Replacing a learning resource creates a new version.
- Previous versions remain inspectable by authorised teachers and administrators, subject to retention policy.
- The system records who created or replaced a version and when.
- Historical learning and assessment records are preserved.
- The system should be able to identify which resource version was available at a given time.
- Storage and retention rules for old versions remain subject to the approved policy.

### 6.5 Course and module versioning

- Published course structures are versioned when structural changes are made.
- Structural changes are traceable.
- Student completion history is associated with the relevant course structure/version.
- Historical versions are inspectable by authorised users.
- Updating a course must not silently invalidate student progress.
- Ordinary content edits must be distinguished from structural changes.
- Publishing a new course version does not automatically change the version used by existing groups.
- An Academy Administrator controls when a group adopts a new published course version.
- Each group has an identifiable active course version.
- Version adoption is recorded.
- Existing progress, submissions, grades and feedback remain preserved when a group changes course version.

### 6.6 Assignments, quizzes and sharing

Teachers create and manage assignments and quizzes for assigned groups.

The system distinguishes:

- **Question:** an individual question, its content, answer options, marking rules and metadata.
- **Question bank:** a managed collection of questions.
- **Quiz:** reusable quiz content and its selected questions/marking rules.
- **Assessment assignment/instance:** an assignment or quiz allocated to a specific group, with its own availability, deadline, settings and student activity.
- **Attempt/submission:** an individual student's work on an assessment instance.

Teachers may share selected quizzes and questions with other authorised teachers within Thuto Academy. Only authenticated and authorised academy teachers may browse and reuse shared content. Administrators can oversee shared content.

A receiving teacher can either use shared content as-is or create an independent copy and customise questions, answers and marking rules. Reuse creates a separate assessment instance for the receiving teacher's group. Student attempts, submissions, grades and feedback remain independent between groups.

### 6.7 Quiz and question versioning

- If a teacher edits source quiz content after another teacher has reused it, the existing reused assessment remains on the version originally selected.
- A new edit creates a newer version.
- New reuse uses the latest available version unless the teacher selects another permitted version.
- Existing attempts, grades and feedback remain associated with the version used for that assessment.
- Editing a shared question creates a new version.
- Existing assessments retain the question version they were assigned.
- The exact question and answer-option order presented to a student is recorded for each attempt.

### 6.8 Question bank management and question types

- Teachers create, edit and manage their own questions.
- Teachers may share selected questions with authorised Thuto Academy teachers.
- Shared questions may be reused as-is or copied and customised.
- Academy Administrators oversee shared question banks.
- Question metadata includes subject, grade, topic, difficulty and question type.

The MVP question types are:

- Multiple choice with one correct answer.
- Multiple select.
- True/false.
- Short text.
- Numerical response.
- Long written response.

Teachers configure marks and partial-mark rules where appropriate. Objective questions can be automatically graded. Written responses and questions requiring judgement are manually graded.

Detailed mathematical equivalence rules, numeric tolerances, units and conversion handling are not yet finalised. Manual marking remains available, and original student answers must be preserved.

### 6.9 Assessment configuration and integrity

Teachers configure settings for each assessment instance, including:

- Permitted number of attempts.
- Opening and closing dates.
- Submission deadlines.
- Time limits, where applicable.
- Whether students can review answers after submission.
- Whether correct answers and feedback are visible.
- Whether late submissions are accepted.
- Whether resubmissions are allowed.
- Whether results are released immediately, after marking or on a scheduled date.
- Whether question randomisation is enabled.
- Whether answer options are shuffled where appropriate.
- Whether questions are selected randomly from an authorised question bank.

Additional rules:

- The system enforces configured attempt limits.
- Teachers may authorise extra attempts for individual students; Academy Administrators may override when authorised.
- Additional attempts require a reason and audit record.
- Previous attempts, grades and feedback are preserved.
- Randomisation must not disrupt dependent or sequential questions.
- Marking rules remain consistent across randomised attempts.
- Each attempt records its exact question and answer order.
- Teachers can configure automatic submission when a time limit expires.
- Students receive a warning before configured time expiry.
- Automatic submission preserves the latest successfully saved answers and records the submission timestamp.
- Connectivity interruptions are handled according to the assessment policy; the system must not silently extend deadlines.
- The system records interruptions where technically possible.
- Teachers or administrators investigate unusual circumstances and may authorise an extension or additional attempt with a recorded reason.
- Final submissions are protected from unintended changes except through an authorised process.

### 6.10 Autosave and interrupted attempts

- Quiz answers are automatically saved as students work.
- Unfinished attempts are preserved when a student leaves the assessment or temporarily loses connectivity, to the extent that answers have been successfully saved or synchronised.
- Students can resume an unfinished attempt while it remains within the permitted availability and attempt window.
- The interface clearly shows saved, pending and failed synchronisation states.
- The system avoids duplicate submissions when connectivity returns.
- The latest successfully synchronised answers are preserved.
- Submission timestamps and attempt history are retained.
- A connectivity interruption does not automatically extend an assessment deadline.
- Teachers and administrators can investigate exceptions and authorise extensions or additional attempts where appropriate.
- Interventions and adjustments are audited.

### 6.11 Grading and feedback

The LMS supports hybrid grading:

- Automatically grade objectively markable questions.
- Allow manual marking of written responses and questions requiring judgement.
- Support partial marks and teacher-defined marking criteria, particularly for Mathematics and Physical Sciences.
- Allow teachers to review and override automatic marks.
- Require a reason for an authorised mark override or correction.
- Preserve original and revised marks, feedback, actor and timestamps.
- Allow private individual feedback on submissions.
- Keep feedback accessible only to the relevant student and authorised staff.

### 6.12 Assessment result calculations

- The LMS automatically calculates assessment totals.
- Percentages are calculated using the available marks for the assessment.
- Teachers can configure assessment weightings within approved Academy rules.
- Overall course results are calculated using the applicable approved weighting rules.
- Ungraded assessments are distinguished from assessments awarded zero marks.
- Changes to assessment weightings must not silently rewrite historical results.
- Historical results and the weighting rules used to calculate them remain traceable.
- Authorised corrections require a reason and audit history.

The Academy's final grading and weighting policy must be documented before production use.

### 6.13 Grade release

Teachers configure one of three release policies per assessment:

- **Immediate:** automatically graded results become available after submission, where configured.
- **After marking:** results become available after the teacher completes required manual marking.
- **Scheduled:** results become available at a teacher-selected date and time.

Unreleased grades remain hidden from students. Teachers can review marks before release. The system preserves grading history and can notify students when results become available, subject to notification settings. Corrections to released grades trigger an appropriate notification.

### 6.14 Announcements, feedback and notifications

- Teachers publish announcements to assigned groups.
- Academy Administrators publish academy-wide announcements.
- Announcements display publication date and author.
- Teachers provide private feedback on individual submissions.
- In-platform notifications cover new announcements, assignments/quizzes, upcoming deadlines, submission confirmations, feedback, released grades and course updates.
- Email notifications cover important announcements, new assignments/quizzes, deadlines, released grades/feedback and account-related messages.
- Students manage eligible notification preferences within Academy policy.
- Teachers configure relevant notification settings where permitted.
- Administrators manage academy-wide notification policies.
- WhatsApp notifications are deferred to a future release.
- Direct student-to-teacher messaging is excluded from the MVP.

### 6.15 Learning sessions and attendance

- Teachers create and manage learning sessions for assigned groups, online or in person.
- Attendance is recorded against a specific session.
- Attendance statuses in the initial model are Present, Absent and Excused.
- Logging into the LMS or viewing a recorded lesson does not count as attendance.
- Each attendance record identifies the date/session, group and recording teacher.
- Teachers view attendance history for their assigned groups.
- Academy Administrators can view academy-wide attendance.
- Students can view their own permitted attendance records.
- Teachers can correct attendance after submission.
- Corrections require a reason and preserve the previous value, new value, actor and timestamp.
- Central academy timetable management and automated teacher rotation are outside the MVP.

### 6.16 Student support and technical incidents

- Students and teachers can report technical problems through the LMS.
- Academy Administrators manage issues within academy operations.
- Platform Administrators manage platform-level incidents.
- Incident statuses are Open, In Progress, Resolved and Closed.
- Records include timestamps and resolution notes.
- Users receive updates on relevant status changes.
- Severity levels are Critical, High, Medium and Low.
- Administrators assign severity, track progress and escalate incidents.
- Detailed response and resolution targets remain to be agreed.

## 7. Administrator and Academy Operations Needs

### 7.1 Courses and groups

- Administrators create, edit and archive courses.
- Administrators define subjects and grade levels.
- Each group belongs to exactly one course.
- A course may contain multiple groups.
- Each group has one assigned teacher in the initial model and its enrolled students.
- A student may belong to only one group per course at a time.
- Administrators create groups, assign teachers and manage student placement.
- Administrators oversee course content, academic activity, attendance and assessment operations.

### 7.2 Academic years and terms

- Administrators can define academic years and terms.
- Courses and groups can be associated with an academic year.
- Assessments, attendance and reports can be organised by academic period.
- Historical academic records remain accessible after a term or year ends.
- Academic calendar functionality is for organising supplementary Academy activity; it does not make the Academy a school or transfer official school promotion responsibilities to the LMS.

### 7.3 Account and permission administration

- Administrators manage accounts within their authority.
- Platform Administrators create and deactivate Academy Administrator accounts.
- Platform Administrator accounts are provisioned through controlled setup or authorised processes.
- No public administrator registration is permitted.
- Account creation, deactivation, reactivation and permission changes are audited.
- Predefined role-based access control (RBAC) roles and permissions are used in the MVP.
- A custom permission builder or user-defined granular role designer is deferred.
- Teachers and students cannot grant themselves privileges.
- Administrators cannot view or set a user's permanent password.

### 7.4 Reporting and analytics

The LMS provides reports and insights appropriate to the user's permissions.

**Individual student reports** may include:
- Assessment marks, totals, percentages and averages.
- Mathematics and Physical Sciences performance separately.
- Lesson and course progress.
- Attendance.
- Completed and outstanding learning activities.
- Learning goals and progress.
- Interventions and follow-up outcomes.
- Areas needing improvement.

**Group reports** may include:
- Group performance trends.
- Attendance trends.
- Common topic-level learning gaps.
- Assessment completion and performance.
- Students who may need additional support.

**Subject reports** show Mathematics and Physical Sciences performance independently.

**Date-range reports** show progress over a selected period.

Analytics may:
- Identify topics where students commonly struggle.
- Show assessment performance trends.
- Track lesson engagement and completion.
- Identify students who may need additional support.
- Show whether interventions are associated with improvement.

Analytics inform human decisions and do not automatically label students as failures or make consequential academic decisions. Lesson views and engagement indicators are not proof of understanding.

Access rules:
- Students view their own permitted reports.
- Teachers view reports for their assigned groups.
- Academy Administrators view academy-wide reports within their institution.
- Platform Administrators do not automatically receive unrestricted access to student academic reports.

### 7.5 Data export and portability

- Students may export their own permitted academic reports.
- Teachers may export reports for assigned groups.
- Academy Administrators may export academy-wide reports.
- PDF and CSV are supported export formats.
- Bulk exports are restricted to authorised roles.
- Sensitive exports are recorded in audit history.
- Exports must respect the same privacy, institution and group permissions as the LMS.
- Exported information must not expose records the user cannot access within the application.

### 7.6 Data import

Academy Administrators can import existing information using controlled CSV templates.

The MVP import process may support:
- Student records.
- Teacher records where appropriate.
- Group membership.
- Course enrolment information.

Import controls include:
- Template and field validation.
- Validation of required and permitted values.
- Detection of missing, invalid and potentially duplicate records.
- Preview before final confirmation.
- A summary of successful, rejected and skipped records.
- Clear error details to support correction and retry.
- No silent overwriting of existing academic records.
- Appropriate permissions and audit records for imports.

### 7.7 Parent and guardian information

- No parent/guardian portal or parent/guardian login is included in the MVP.
- Parent/guardian contact details may be recorded only where necessary, authorised and justified.
- Authorised staff may generate and share student progress reports with parents or guardians through approved communication channels, subject to appropriate authority and privacy safeguards.
- A secure parent/guardian portal may be considered in a future release; it is not an MVP commitment.

### 7.8 Certificates

- Automated certificate generation and certificate verification are deferred.
- The MVP does not issue certificates through an automated certificate feature.
- A future release may consider certificates of participation or supplementary course completion.
- Any future certificate must not imply an official school qualification or nationally recognised academic credential unless independently authorised under applicable requirements.

## 8. Initial System Capabilities

The initial release is expected to provide:

1. Secure authentication, account activation, password reset and account recovery.
2. Role-based access for Students, Teachers, Academy Administrators and Platform Administrators.
3. Multiple roles per account and explicit active-role switching.
4. Institution boundary foundations and server-side access isolation.
5. Student, teacher and administrator account management.
6. Unique user identifiers, student numbers and duplicate detection.
7. Course, subject, academic year, term and group management.
8. Student registration, enrolment, group placement and group transfers.
9. Enrolment states: Active, Archived, Suspended, Completed and Removed.
10. Account deactivation and controlled reactivation.
11. Teacher assignment and replacement with history preservation.
12. Course, module, lesson and resource management.
13. Draft, immediate, scheduled and archived learning content.
14. Resource, course and module version history.
15. Secure cloud storage for learning resources and student attachments.
16. YouTube video embedding.
17. Assignments, quizzes, question banks, questions and assessment instances.
18. Quiz/question sharing, reuse, independent copies and version preservation.
19. Teacher-configurable assessment settings, deadlines and attempt limits.
20. Autosaved quiz attempts, interruption handling and controlled automatic submission.
21. Multiple-file assignment submissions.
22. Resubmissions, late submissions and extension requests.
23. Assessment appeals, grade reviews and authorised corrections.
24. Automatic and manual grading, teacher overrides and partial marks.
25. Assessment totals, percentages and configurable weighting calculations.
26. Teacher-configurable grade-release policies.
27. Group and academy-wide announcements.
28. Private feedback on submissions.
29. In-platform and email notifications.
30. Lesson, course, assessment and subject progress tracking.
31. Student learning goals and targets.
32. Student performance interventions and follow-up tracking.
33. Student, group, subject and date-range analytics and reports.
34. Teacher-created learning sessions.
35. Session-based attendance recording and correction with audit history.
36. PDF/CSV report exports with permission checks and audit records.
37. Controlled CSV imports with validation and preview.
38. Technical support requests and incident tracking.
39. Role-appropriate student, teacher and administrator dashboards.
40. Central audit logging, backups, monitoring and recovery controls.

This is a capability inventory, not yet a complete set of uniquely identified, testable functional requirements. Those will be developed in the formal requirements documents.

## 9. Non-Functional Requirements and Quality Expectations

The following targets are the current discovery baseline. Targets must be validated against hosting, cost, operational capacity and test conditions before production commitments are made.

### 9.1 Security and access control

- Enforce role, institution, course, group and enrolment permissions on the server.
- Deny access by default where permission is absent.
- Protect student academic records and stored resources from unauthorised access.
- Use secure activation and password-management processes.
- Require multi-factor authentication (MFA) for administrators.
- Support MFA for teachers; initially optional.
- Student MFA may be considered in a future release.
- Use secure one-way password hashing; never store passwords in plain text.
- Apply rate limiting and protection against repeated or automated login attempts.
- Use progressive delays or temporary restrictions after suspicious repeated failures; do not permanently lock accounts solely because of failed login attempts.
- Use generic authentication responses that do not reveal whether an email address is registered.
- Require fresh authentication for sensitive account changes where appropriate.
- Revoke sessions when an account is deactivated or a user logs out.
- Never commit credentials, API keys, secrets or private student information to the public repository.

### 9.2 Password and account recovery

- Minimum password length is 12 characters.
- Long passphrases are supported.
- Password managers and password paste are supported.
- New passwords are checked against commonly compromised passwords.
- Arbitrary periodic password changes are not required without evidence of compromise.
- A password must be changed when compromise is suspected or confirmed.
- Password reset uses a secure, time-limited process sent to a verified email address.
- Admin-assisted recovery requires identity verification and an auditable process.
- Administrators cannot view or set a user's permanent password.
- Recovery allows the user to establish their own new password.
- Security notifications are sent for important account events through verified channels where appropriate.

### 9.3 Session security

- Users can view active sessions, including device/browser information and approximate last activity where available.
- Users can terminate an individual session and log out other sessions.
- Users can explicitly log out.
- Administrators can revoke compromised sessions within their authority.
- Session termination invalidates the relevant session.
- Deactivated users cannot retain active access.
- Session inactivity expiration is enforced.
- Sensitive changes may require fresh authentication.

### 9.4 Auditability

A central audit facility records significant security, administrative and academic events.

Audit records should include, as appropriate:
- Actor.
- Action.
- Target or affected record.
- Timestamp.
- Outcome.
- Reason where required.
- Previous and new values for important changes.

Rules:
- Restrict audit-log access to authorised users.
- Ordinary users cannot alter or delete audit records.
- Protect audit records against unauthorised alteration.
- Record relevant failed sensitive actions.
- Never log passwords, authentication secrets or other sensitive credentials.
- Apply an approved retention policy to audit records.

### 9.5 Privacy and data protection

- Collect only information necessary for educational and administrative purposes.
- Define access rights, lawful purposes and retention rules.
- Investigate applicable South African privacy and child-data obligations, including POPIA, before production.
- Determine appropriate consent, guardian authorisation and institutional processes where required.
- Record relevant consent/authorisation, its source, date, status and any withdrawal or update where required.
- Restrict access to emergency contact and other sensitive information.
- Establish responsibilities between the Academy as the party determining educational purposes and the platform's service providers or operators acting under authorised instructions.
- Manage personal-information breaches through a documented incident process.
- Use synthetic or anonymised data in development, testing and public demonstrations.
- Never expose real student records in public repositories, screenshots, documentation or portfolio demonstrations.
- Do not retain personal information indefinitely without a valid purpose and approved policy.
- Legal requirements and exact retention periods remain subject to specialist review.

### 9.6 Encryption and secrets management

- Use HTTPS/TLS to protect data in transit.
- Encrypt databases and stored files at rest.
- Encrypt backups independently.
- Store encryption keys separately from the protected data.
- Restrict access to keys and secrets.
- Define key rotation and recovery procedures during system design.
- Keep secrets outside source control and public documentation.

### 9.7 File upload and download security

- Validate file types and extensions.
- Apply configurable file-size and file-count limits.
- Reject prohibited or dangerous file types.
- Use safe server-generated filenames.
- Perform malware scanning where practical.
- Store files privately.
- Check user, institution, enrolment and group permissions before providing downloads.
- Use secure, time-limited access links where appropriate.
- Audit uploads, replacements and deletions.
- Back up learning resources and attachments.

### 9.8 Performance

Initial performance targets under normal operating conditions:

- Ordinary pages should load within 3 seconds.
- Common user interactions should respond within 1 second.
- Dashboards should load within 3 seconds.
- Large files and videos should load progressively rather than requiring the entire resource to download first.
- Performance must be tested on mobile devices and slower network connections.
- Test conditions, dataset size and measurement method must be specified during formal requirements and design.

### 9.9 Connectivity and synchronisation

- Provide a clear indication when connectivity is lost or restored.
- Preserve unsaved work locally where safe and technically appropriate.
- Retry synchronisation when connectivity returns.
- Show whether data is saved, pending or failed.
- Avoid duplicate assignment and quiz submissions.
- Preserve unfinished quiz attempts to the extent that answers have been successfully saved or synchronised.
- Allow resumption only while the assessment remains valid and available.
- Full offline course access and advanced offline synchronisation are outside the MVP.

### 9.10 Availability, backups and disaster recovery

- Target monthly availability: 99.5%, excluding agreed planned maintenance windows.
- Monitor service availability and record incidents.
- Provide administrators with relevant availability and incident reports.
- Perform automated database backups.
- Back up learning resources and attachments.
- Store backups securely, encrypted and separately from the primary application environment.
- Perform backup integrity checks.
- Restrict access to backup infrastructure.
- Document recovery procedures and conduct periodic restoration tests.

Current recovery objectives:

- **Recovery Point Objective (RPO):** no more than 24 hours of data loss.
- **Recovery Time Objective (RTO):** restore service within 8 hours.

These are targets, not guarantees, and must be validated against hosting, architecture, operational capacity and cost.

### 9.11 Accessibility and usability

- Target WCAG 2.2 Level AA.
- Support keyboard navigation.
- Provide readable text and sufficient contrast.
- Use clear form labels and validation messages.
- Provide meaningful alternative text for informative images.
- Support screen readers and accessible interaction patterns.
- Provide captions or transcripts for recorded content where available.
- Conduct automated and manual accessibility testing.
- Make common tasks understandable to users with different levels of technical experience.

### 9.12 Browser and device compatibility

Support current mainstream browsers, targeting the latest two stable major versions where practical:

- Chrome desktop and Android.
- Edge desktop.
- Firefox desktop.
- Safari on macOS and iOS.
- Modern mobile browsers.

The responsive interface must support mobile, tablet and desktop layouts.

### 9.13 Language

- English is the MVP interface language.
- Interface text should be separated from application logic to support future translation.
- Learning content may be supplied in other languages.
- Additional interface languages are deferred.

### 9.14 Reporting and data portability

- Reports must respect role, institution and group permissions.
- Support PDF and CSV exports.
- Audit sensitive administrative and bulk exports.
- Provide import validation and preview before committing imported records.
- Prevent silent overwriting of existing academic records.

### 9.15 Maintainability and technical quality

- Use a modular architecture with clear responsibilities.
- Apply consistent naming, coding and documentation conventions.
- Use automated unit and integration tests and end-to-end tests for critical workflows.
- Include security, usability, performance and accessibility testing.
- Use version control and meaningful commits.
- Record significant technical choices in Architecture Decision Records (ADRs).
- Review significant changes.
- Avoid duplicated business logic.
- Use TypeScript if the technology stack decision confirms it.
- Keep development, staging and production environments separate.
- Use controlled database migrations.
- Provide deployment rollback and recovery procedures.
- Keep secrets outside the repository.
- Never use real student records for development or testing.

### 9.16 Scalability and future expansion

- The MVP is designed for Thuto Academy.
- Database and file-storage choices should support growth in users, courses and learning resources.
- The architecture should preserve a path to future multi-institution support.
- Future institution boundaries must provide strict data isolation.
- Avoid implementing complex multi-tenant features before validated requirements justify them.

## 10. Consolidated Business Rules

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

## 11. Remaining Open Questions and Decisions

The following matters remain unresolved or require validation. Decisions already confirmed during discovery have been removed from this list.

### 11.1 Academic and assessment policy

- What are the Academy-approved pass thresholds, if any, for internal supplementary assessment reporting?
- What assessment weighting rules should apply to each subject/course?
- What late-submission penalties, if any, are permitted by Academy policy?
- What detailed marking rubrics and partial-credit rules should teachers use for Mathematics and Physical Sciences?
- What numerical tolerances, units, conversions and equivalent-expression rules should eventually be supported for automatic mathematical marking?
- Should a Late attendance status be added to Present, Absent and Excused?
- What types of learning sessions will be recorded given the primarily asynchronous delivery model?

### 11.2 Data governance and legal validation

- What exact personal-information retention periods apply to student profiles, academic records, submissions, audit records and removed enrolments?
- What consent and guardian-authorisation processes are legally and operationally required for learners who are minors?
- What are the Academy's documented processes for responding to personal-information breaches?
- What agreements and responsibilities are required between the Academy and platform/service providers?
- Which information may be shared with parents or guardians, by whom and through which approved channels?
- What identity-verification procedure should be used for administrator-assisted student account recovery?

### 11.3 File and operational limits

- What maximum file sizes and file counts should apply to learning-resource uploads and assignment submissions?
- Which file types should be allowed or prohibited?
- What storage and backup retention periods should apply to replaced resources and attachments?
- What incident response and resolution targets should apply to Critical, High, Medium and Low incidents?
- Which email events should be enabled by default, and which teacher notifications are necessary?

### 11.4 Technical and delivery decisions

- Which technology stack best meets the validated requirements and the developer's learning objectives?
- Which hosting, database, cloud-storage and email providers should be selected?
- What is the available budget for hosting, storage, email, backups, monitoring and video-related services?
- Can the proposed availability, performance, RPO and RTO targets be achieved within the available budget?
- What test conditions, expected user volumes and data volumes should be used to validate performance and scalability?

These questions must be resolved or explicitly accepted as documented assumptions before the relevant requirements are baselined or production policies are implemented.

## 12. Deferred Features and Later Releases

The following are intentionally deferred from the MVP:

- Parent/guardian portal and parent/guardian login.
- Automated certificate generation and certificate verification.
- WhatsApp notifications.
- Direct student-to-teacher messaging.
- Native Android/iOS applications.
- AI tutoring.
- Built-in live video conferencing.
- Advanced offline course access and synchronisation.
- Central academy timetable management.
- Automated teacher rotation and preference-based teacher allocation.
- Stable-matching algorithms for teacher allocation, unless a future validated scheduling problem justifies them.
- Self-service multi-institution onboarding.
- Full multi-tenant administration and institution subscription management.
- Complex subscriptions and billing.
- Custom permission builder and user-defined role designer.
- Additional video providers beyond the MVP's YouTube-based approach.
- Additional interface languages.
- Student MFA, subject to future risk and usability review.
- Automated academic completion criteria.
- Automated official school promotion or grade progression, which is outside the Academy's authority and must not become an LMS responsibility.

Deferred capabilities are not commitments to build. They require future stakeholder validation, impact assessment and release approval.

## 13. Requirements Management and Change Control

- Each formal requirement will receive a unique identifier.
- Requirements will identify their source or stakeholder, priority, rationale and acceptance criteria where applicable.
- Requirements will be classified using MoSCoW: Must, Should, Could or Won't this release.
- A Requirements Traceability Matrix (RTM) will connect requirements to their source, design references, test cases and implementation status.
- Requirements remain provisional until the formal baseline is reviewed and approved.
- Changes to an approved requirement require a documented change request and impact assessment.
- Impact assessment considers scope, schedule, cost, security, privacy, technical feasibility and affected requirements.
- Approved changes must update the relevant documentation and preserve version history.
- Significant technical decisions will be documented separately in Architecture Decision Records.
- Public project documentation must not include credentials, real student information, private operational data or exploitable security-sensitive details.

## 14. Requirements Discovery Exit Criteria

Discovery and consolidation are sufficiently complete when:

- Administrator, teacher and student needs have been reviewed.
- The supplementary-education context and scope boundaries are explicit.
- MVP scope and exclusions have been agreed.
- Important workflows and business rules are documented.
- Major exceptional scenarios and access-control rules have been considered.
- Remaining open questions are resolved or explicitly accepted as assumptions.
- Functional and non-functional requirements can be written in testable form.
- Requirements are prioritised and traceable.
- Relevant stakeholders have reviewed and approved the requirements baseline.

The next requirements deliverables are:

- Functional Requirements.
- Non-Functional Requirements.
- User Stories.
- Use Cases.
- Software Requirements Specification (SRS).
- Requirements Traceability Matrix (RTM), maintained alongside the formal requirements.

System design and implementation should begin only after the requirements baseline is sufficiently complete and approved.

---

## Change History

| Date | Change |
|---|---|
| 14 December 2026 | Initial requirements-discovery baseline compiled from decisions made during discovery discussions. |
| 15 December 2026 | Consolidated approved discovery decisions, clarified Thuto Academy's supplementary-education role, expanded user roles and institutional boundaries, enrolment/account lifecycle, assessment and grading workflows, academic support, reporting, analytics, imports/exports, security, privacy, availability, backup/recovery and deferred scope. Removed resolved questions and retained outstanding policy and technical decisions. |