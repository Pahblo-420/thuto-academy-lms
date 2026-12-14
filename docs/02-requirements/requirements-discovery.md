# Requirements Discovery

**Project:** Thuto Academy of Excellence Learning Management System (LMS)  
**Status:** Initial discovery baseline — draft, pending stakeholder validation  
**Last updated:** 14 December 2026

> This document records decisions confirmed during requirements discovery. It is not yet the formal Software Requirements Specification (SRS). Open questions are listed separately and must be resolved or explicitly accepted before the requirements baseline is approved.

## 1. Introduction

Thuto Academy of Excellence requires a responsive web-based Learning Management System (LMS) to support teaching and learning for Grades 10 and 11 Mathematics and Physical Sciences. The initial release focuses on asynchronous learning: students access published lessons and resources independently, while teachers manage learning activities and assessments for their assigned groups.

The system will initially serve one academy but should be designed so that future expansion is possible without implementing complex multi-institution functionality in the MVP.

## 2. Purpose of Requirements Discovery

This activity identifies user needs, system capabilities, business rules, scope boundaries, quality expectations and unresolved questions. Its outcomes will inform the Software Requirements Specification (SRS), functional and non-functional requirements, user stories, use cases and system design.

## 3. Project Context and Initial Scope

### 3.1 Initial users
- Administrators.
- Teachers.
- Students.

### 3.2 Academic scope
- Grades 10 and 11.
- Mathematics.
- Physical Sciences.

### 3.3 Delivery model
- Responsive web application for mobile, tablet and desktop.
- Primarily asynchronous learning using recorded videos, PDFs, notes, images, worksheets and other learning resources.
- Teachers manage learning activities for assigned groups.
- Students access content and activities associated with their current enrolments.

### 3.4 Initial-release exclusions
- Native Android/iOS applications.
- Built-in live video conferencing.
- Parent portal.
- AI tutor.
- Self-service registration of additional institutions.
- Complex subscriptions and billing.
- Advanced offline synchronisation.
- Central academy timetable management and automated teacher rotation.
- Stable-matching or other preference-based teacher allocation.
- WhatsApp notifications.
- Direct student-to-teacher messaging.

These items may be reconsidered for later releases if stakeholder needs justify them.

## 4. Identified User Roles

### 4.1 Administrator
Administrators:
- Create and manage student and teacher accounts.
- Manage account activation and access.
- Create, edit and archive courses.
- Define grade levels and subjects.
- Create groups within courses.
- Assign and replace teachers.
- Enrol students, place them into groups and manage transfers.
- Manage enrolment states and remove incorrect enrolments.
- Oversee learning content, assessments, attendance and academic activity.
- Publish academy-wide announcements.
- View academy-wide progress and attendance.
- Oversee shared quizzes and relevant audit records.

### 4.2 Teacher
Teachers:
- Manage modules, lessons and resources within their authorised teaching responsibilities.
- Upload learning resources and add YouTube video embeds.
- Publish lessons immediately or schedule publication.
- Create assignments and quizzes.
- Share quizzes with authorised teachers and reuse shared quizzes.
- Configure assessment settings.
- Review submissions, grade work, override automatic marks and provide feedback.
- Publish announcements to assigned groups.
- Schedule learning sessions and record attendance for their groups.
- Monitor progress and assessment performance for their assigned groups.

Teachers may only manage assigned groups unless an administrator grants additional access.

### 4.3 Student
Students:
- Sign in to their accounts.
- View courses in which they have current access.
- Access published and available lessons and resources.
- Watch embedded videos and mark lessons as completed.
- Complete and submit assignments and quizzes.
- Resume eligible unfinished quiz attempts.
- View grades and feedback when released.
- View relevant group and academy announcements.
- Receive notifications.
- Track their own learning progress and view their own attendance.

Students must not access other students' private academic records or unauthorised groups.

## 5. Student Needs

### 5.1 Registration and account activation
- Administrators create student accounts; students do not self-register in the initial release.
- Account registration and course enrolment are separate processes.
- Students receive a secure activation/invitation process and establish their own password.
- Permanent passwords must not be sent in plain text.

### 5.2 Enrolment and course access
- Administrators control enrolments.
- Students see courses for which they are enrolled and authorised.
- Backend access checks must enforce enrolment and group permissions; hiding interface elements alone is insufficient.
- The system distinguishes active, archived, suspended and removed enrolments.
- Active enrolment provides access to currently available content and activities.
- Archived enrolment provides permitted read-only access to historical course materials and academic history; new interactive activities are not allowed.
- Suspended enrolment temporarily restricts access according to the suspension policy.
- Removing an incorrect enrolment revokes the course association and access; it is distinct from archiving.
- Removing an enrolment must not delete the student's account or unrelated academic records.
- Retention of academic records must follow an approved retention policy.

### 5.3 Progression and historical access
When a student progresses from Grade 10 to Grade 11, the student retains permitted read-only access to Grade 10 materials and academic history. New Grade 10 interactive activities are locked. Grade 11 enrolment is managed separately. The precise policy for completed enrolments remains open.

### 5.4 Group membership and transfers
- A student may belong to only one group per course at a time, but may belong to different groups in different courses.
- Administrators manage group placement.
- A transfer ends the previous group membership and starts membership in the destination group.
- Previous submissions, grades, feedback and completed-lesson history are preserved.
- After transfer, the student cannot access the previous group's future activities.
- Existing destination-group student records remain private and unchanged.
- Group membership history and academic records should be represented separately.

### 5.5 Learning progress
Students can see:
- Lessons viewed.
- Lessons marked completed.
- Course/module completion progress.
- Assignments and quizzes completed, submitted or outstanding.
- Assessment marks and feedback when available.

Viewing a lesson is not proof of understanding and is distinct from marking it completed or achieving an assessment result.

### 5.6 Assessments
- Students access assessments assigned to their current groups while available.
- Quiz answers are automatically saved as students work.
- Eligible unfinished attempts can be resumed while the assessment remains available and the attempt remains valid.
- Submitted attempts are protected against accidental overwriting.
- Results and feedback are visible according to the teacher-configured release policy.

### 5.7 Communication
Students view relevant group and academy-wide announcements, private feedback on their own submissions, and in-platform/email notifications for configured important events. Notification preferences may be managed where academy policy permits. Direct messaging is excluded from the initial release.

## 6. Teacher Needs

### 6.1 Group and teacher assignment
- Administrators assign teachers to course groups.
- Teachers manage and monitor only their authorised groups.
- An administrator can replace Teacher A with Teacher B while retaining the existing group, students, assignments, submissions, grades, feedback and learning history.
- The replacement teacher inherits management responsibility.
- The previous teacher loses access unless separately authorised.
- Historical authorship and grading attribution remain preserved.

### 6.2 Course content management
The content hierarchy is:

**Course → Modules → Lessons → Learning Resources**

Administrators create and manage courses and groups. Teachers manage modules, lessons and resources within their authorised teaching responsibilities.

Teachers can:
- Create and edit modules and lessons.
- Add learning resources.
- Reorder modules and lessons.
- Save drafts.
- Publish immediately or schedule publication for a future date/time.
- Archive content that is no longer active.

Students only access lessons that are published and currently available to their group. Draft, published and archived content are distinct states.

### 6.3 Learning resources and YouTube
Supported resource types include PDFs, text/notes, images/diagrams, worksheets/exercises and recorded videos.

- Actual files are stored in secure cloud/object storage, not directly in the application database.
- The database stores file metadata and storage references.
- Access is controlled by course and user permissions.
- Knowing a file URL must not be sufficient to access a restricted resource; secure, time-limited links may be used.
- Teachers can add YouTube links to lessons and embed videos in the LMS.
- Submitted URLs are validated and YouTube embedding restrictions are respected.
- Unavailable or non-embeddable videos produce a helpful message.
- Access to the lesson remains subject to course permissions.

### 6.4 Assignments, quizzes and sharing
Teachers create and manage assignments and quizzes for assigned groups. Quiz content is separate from its group-specific assessment assignment and from each student's attempt.

- **Quiz:** reusable questions, answer options and marking rules.
- **Quiz assignment:** a quiz allocated to a particular group, with its own settings and availability.
- **Quiz attempt:** an individual student's attempt at that assignment.

Teachers may share quizzes with other authorised teachers within Thuto Academy. Only authenticated and authorised academy teachers may browse and reuse shared quizzes; administrators can oversee shared quizzes.

A receiving teacher can either:
- Use the shared quiz as-is; or
- Create an independent copy and customise it.

Reuse creates a separate assessment instance for the receiving group. Attempts, submissions, grades and feedback remain independent between groups. Teachers retain control of their original quizzes.

**Quiz versioning:** If the original teacher edits a quiz after another teacher has reused it, the existing reused assessment remains on the version originally selected. New reuse uses the latest available version. Existing attempts and results remain associated with the version used for that assessment.

### 6.5 Assessment configuration
Teachers configure settings for each group assessment, including:
- Permitted number of attempts.
- Opening/closing dates and submission deadlines.
- Time limits, where applicable.
- Whether students can review answers after submission.
- Whether correct answers and feedback are visible.
- Whether late submissions are accepted.
- Whether results are released immediately, after marking or on a scheduled date.

### 6.6 Grading and feedback
The LMS supports hybrid grading:
- Automatically grade objectively markable questions such as multiple-choice and true/false.
- Allow manual marking of written responses and questions requiring judgement.
- Allow teachers to review and override automatic marks.
- Support partial marks and teacher-defined marking criteria, particularly for Mathematics and Physical Sciences.
- Allow private individual feedback on submissions.
- Preserve marks, feedback and grading history.

### 6.7 Grade release
Teachers configure one of three release policies per assessment:
- **Immediate:** automatically graded results become available after submission.
- **After marking:** results become available after the teacher completes required manual marking.
- **Scheduled:** results become available at a teacher-selected date and time.

Unreleased grades remain hidden from students. Teachers can review marks before release. The system preserves grading history and can notify students when results become available, subject to notification settings.

### 6.8 Announcements and notifications
- Teachers publish announcements to assigned groups.
- Administrators publish academy-wide announcements.
- Announcements display publication date and author.
- Teachers provide private feedback on individual submissions.
- In-platform and email notifications cover configured important events.
- Direct student-to-teacher messaging is deferred.

### 6.9 Learning sessions and attendance
- Teachers can create learning sessions for assigned groups, online or in person.
- Attendance is recorded against a specific session.
- Logging into the LMS or viewing a recorded lesson does not count as attendance.
- Teachers view attendance history for their groups.
- Teachers can correct authorised attendance records.
- Each correction records who changed the record, when and why.

## 7. Administrator Needs

Administrators manage user accounts, courses, subjects, groups, enrolments, teacher assignments, group transfers and account access. They oversee learning content, assessments, shared quizzes, progress and attendance; publish academy-wide announcements; and review relevant audit records.

Each group belongs to exactly one course. A course may contain multiple groups. Each group has an assigned teacher and enrolled students. A student may be in only one group per course at a time.

## 8. Initial System Capabilities

The initial release is expected to provide:

1. Secure authentication and account activation.
2. Role-based access for administrators, teachers and students.
3. Student and teacher account management.
4. Course, subject and group management.
5. Student enrolment and group placement.
6. Enrolment states: active, archived, suspended and removed.
7. Group transfers with academic-history preservation.
8. Teacher assignment and replacement with history preservation.
9. Course/module/lesson/resource management.
10. Draft, immediate, scheduled and archived learning content.
11. Secure cloud storage for learning resources.
12. YouTube video embedding.
13. Assignments and quizzes.
14. Teacher-configurable assessment settings.
15. Quiz sharing, reuse, independent copies and version preservation.
16. Automatic and manual grading, teacher overrides and partial marks.
17. Teacher-configurable grade-release policies.
18. Student submissions, quiz attempts and autosaving of unfinished quiz progress.
19. Group and academy-wide announcements.
20. Private feedback on submissions.
21. In-platform and email notifications.
22. Lesson, course and assessment progress tracking.
23. Teacher-created learning sessions.
24. Session-based attendance recording and correction with audit history.
25. Role-appropriate student, teacher and administrator dashboards.

This is an initial capability inventory, not yet a complete set of testable functional requirements.

## 9. Initial Non-Functional Requirements and Quality Expectations

Measurable targets will be defined during formal specification.

### 9.1 Security
- Enforce role, course and group permissions on the server.
- Protect student academic records and stored resources from unauthorised access.
- Use secure activation and password-management processes.
- Keep audit records for important administrative and academic changes.
- Never commit credentials, API keys or secrets to the public repository.

### 9.2 Privacy and data protection
- Collect only information necessary for educational and administrative purposes.
- Define access rights and data-retention rules.
- Investigate applicable South African privacy and child-data obligations, including POPIA, before production.
- Determine appropriate consent, guardian and institutional processes where required.
- Use synthetic or anonymised data in development and public demonstrations.

### 9.3 Usability and accessibility
- Support mobile, tablet and desktop layouts.
- Make common tasks understandable to users with different levels of technical experience.
- Provide clear validation, error and confirmation messages.
- Show whether quiz answers and file uploads have successfully saved or synchronised.
- Consider accessibility during design and testing.

### 9.4 Reliability and data integrity
- Preserve submissions, grades, feedback and attendance history.
- Prevent one group's assessment activity from affecting another group's records.
- Preserve quiz versions used by existing assessment instances.
- Protect submitted attempts from accidental overwriting.
- Define backup, recovery and availability expectations before production.

### 9.5 Performance and connectivity
- Accommodate mobile devices and variable network conditions.
- Avoid unnecessary transfer of large resources.
- Use suitable cloud storage and video delivery.
- Make quiz autosave resilient to temporary connectivity loss and clearly indicate synchronisation status.
- Define measurable response-time and upload limits during formal specification.

### 9.6 Maintainability and expansion
- Keep the application modular and documented.
- Use version control for code and project documentation.
- Consider future multi-institution expansion without implementing complex multi-tenancy in the MVP unless validated requirements demand it.
- Keep public documentation separate from credentials, student data and security-sensitive operational details.

## 10. Initial Business Rules

| ID | Business rule |
|---|---|
| BR-01 | Administrators create student accounts; students do not self-register in the initial release. |
| BR-02 | Registration and course enrolment are separate. |
| BR-03 | Administrators control enrolments. |
| BR-04 | A student may belong to only one group per course at a time. |
| BR-05 | A student may belong to different groups across different courses. |
| BR-06 | Each group belongs to exactly one course; a course may have multiple groups. |
| BR-07 | Teacher replacement preserves the group and its academic history. |
| BR-08 | Teachers manage only groups for which they are authorised. |
| BR-09 | Removing an enrolment is distinct from archiving it. |
| BR-10 | Archived enrolments provide permitted read-only access and prohibit new interactive activities. |
| BR-11 | Group transfers preserve the student's academic history but end access to the previous group's future activities. |
| BR-12 | Quiz content, quiz assignments and quiz attempts are separate concepts. |
| BR-13 | Reusing a quiz creates a separate assessment instance for the receiving group. |
| BR-14 | Existing reused assessments retain the quiz version originally selected. |
| BR-15 | Teachers configure settings for their group assessments. |
| BR-16 | Eligible unfinished quiz attempts autosave and can be resumed while valid and available. |
| BR-17 | Teachers can review and override automatic marks. |
| BR-18 | Grade visibility follows the assessment's configured release policy. |
| BR-19 | Students access only lessons published and available to their group. |
| BR-20 | Attendance is recorded against a scheduled learning session, not inferred from LMS login or recorded-video viewing. |
| BR-21 | Attendance corrections require a reason and create an audit record. |
| BR-22 | Direct messaging and central timetable management are outside the initial release. |

## 11. Open Questions Requiring Stakeholder Validation

These matters have not yet been decided. They should be resolved or explicitly accepted as assumptions before the requirements baseline is approved.

### 11.1 Enrolment and academic history
- What access should a student have when an enrolment is marked completed?
- What is the retention period for records after an enrolment is removed?
- Can an administrator restore a removed enrolment, and under what conditions?
- What happens to unfinished assessments when a student transfers groups?

### 11.2 Group transfers and teacher changes
- Does a transferred student immediately receive the destination group's current lesson and assessment schedule?
- Can teachers view a transferred student's previous-group work, or is explicit authorisation required?
- What notifications should be sent when a student or teacher is reassigned?

### 11.3 Assessments and grading
- Which question types beyond multiple-choice and true/false are required in the first release?
- Are reusable question banks needed, or is quiz sharing sufficient for the MVP?
- What happens if a deadline passes while a student is disconnected?
- Can teachers reopen an attempt or grant an individual student an additional attempt?
- Is grade moderation or approval required before release?
- What detailed partial-credit and marking criteria are required for Mathematics and Physical Sciences?

### 11.4 Course content
- Can teachers publish the same lesson to multiple groups, or is content managed separately per group?
- What happens to lesson completion status when published content changes materially?
- Can students download all resources, or are some view-only?
- What file types and maximum file sizes are permitted?

### 11.5 Attendance and sessions
- What types of learning sessions will be recorded given the primarily asynchronous delivery model?
- Who may correct attendance after a defined period?
- Do administrators need to approve corrections, or is an audit trail sufficient?
- Is a Late status required in addition to Present, Absent and Excused?

### 11.6 Notifications
- Which events trigger email by default?
- Can students disable non-essential email notifications?
- Which submission, deadline and activity events should notify teachers?

### 11.7 Administration, privacy and operations
- What exact student details are necessary at registration?
- What account-recovery process should be used?
- What reports and exports do administrators require?
- What are the academy's retention, backup and recovery expectations?
- What consent and safeguarding processes apply to learners who are minors?
- What budget is available for hosting, storage, email and video-related services?

### 11.8 Technical and delivery decisions
- Which technology stack best meets the validated requirements and the developer's learning objectives?
- Which hosting, cloud-storage and email providers should be selected?
- What availability, performance and recovery targets are appropriate?
- What automated testing and audit logging are required before launch?

## 12. Deferred Decisions and Later Releases

The following are deliberately deferred:
- Central academy timetable management.
- Automated teacher rotation or preference-based teacher allocation.
- Stable-matching algorithm research or implementation, if future scheduling needs justify it.
- Direct student-to-teacher messaging.
- WhatsApp notifications.
- Parent portal.
- Native mobile applications.
- AI tutoring.
- Advanced offline synchronisation.
- Self-service multi-institution onboarding and full multi-tenant administration.
- Subscription and billing.
- Built-in live video conferencing.

Deferred capabilities should be reconsidered only when supported by validated stakeholder needs and an agreed release plan.

## 13. Requirements Discovery Exit Criteria

Discovery is sufficiently complete when:
- Administrator, teacher and student needs have been reviewed.
- Initial scope and exclusions have been agreed.
- Important workflows and business rules are documented.
- Major exceptional scenarios and access-control rules have been considered.
- Open questions have been answered or explicitly accepted as assumptions.
- Functional and non-functional requirements can be written in testable form.
- Relevant stakeholders have reviewed and approved the requirements baseline.

The next requirements deliverables will include:
- Software Requirements Specification (SRS).
- Functional requirements.
- Non-functional requirements.
- User stories.
- Use cases and acceptance criteria.

---

## Change History

| Date | Change |
|---|---|
| 14 December 2026 | Initial requirements-discovery baseline compiled from decisions made during discovery discussions. Pending stakeholder validation. |
