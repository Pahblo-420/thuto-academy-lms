# Project Scope

**Project:** Thuto Academy LMS  
**Document ID:** TA-LMS-SCP-001  
**Version:** 0.1 — Initial draft  
**Status:** Draft for review  
**Last updated:** 14 December 2026

## 1. Scope statement

Develop a responsive web-based LMS initially for Thuto Academy of Excellence. The first release will focus on asynchronous learning for Grade 10 and Grade 11 Mathematics and Physical Sciences. The system should be designed with a future path toward multi-institution operation, without implementing every multi-institution capability in the MVP.

## 2. Initial MVP — proposed inclusions

### Identity and access
- Secure sign-in and sign-out.
- Account creation or provisioning through an approved workflow.
- Password recovery.
- Role-based authorization for students, teachers, and institution administrators.

### Academic administration
- Manage grades and subjects.
- Create and manage courses.
- Enrol students in courses.
- Assign teachers to courses.
- Manage relevant student and teacher records.

### Learning content
- Organize courses into modules and lessons.
- Publish text-based lesson content.
- Attach or link PDF resources and recorded videos.
- Allow students to access content for courses in which they are enrolled.
- Record lesson completion or other defined progress events.

### Assessments
- Create assignments and quizzes.
- Allow students to submit responses or files as specified by assessment type.
- Allow teachers to review submissions, grade work, and provide feedback.
- Display results to authorized students.

### Dashboards and reporting
- Provide a student view of courses, activities, and progress.
- Provide a teacher view of assigned courses and submissions.
- Provide an institution administrator view of relevant users and academic activity.

## 3. Proposed exclusions from the initial MVP

- Built-in live video conferencing.
- Native Android and iOS applications.
- AI tutoring or automated generative feedback.
- Parent / guardian portal.
- Self-service onboarding and billing for multiple institutions.
- Complex subscription and payment processing.
- Full offline synchronization.

These exclusions may be reconsidered through a documented scope change.

## 4. Future direction

Potential later capabilities include:

- Parent / guardian access, subject to approved requirements.
- Notifications and reminders.
- Advanced analytics and academic reports.
- Question banks and richer assessment types.
- Institution registration and independent administration.
- Institution-specific branding and configuration.
- Platform-level administration and billing.
- Strong tenant isolation and institution-aware audit trails.

## 5. Constraints

- The initial delivery is a web application.
- Internet access is assumed for the initial release; low-bandwidth usability should be considered.
- Development capacity and budget are not yet established.
- Student data must be protected and accessible only to authorized users.
- Video and file storage costs may influence content limits and hosting choices.

## 6. Dependencies

- Stakeholder validation of teaching and administration workflows.
- Availability and approval of learning content.
- Selection of hosting, database, and file-storage services.
- Decisions about account provisioning and student privacy.
- Clear ownership of operational support.

## 7. Scope control

New features or changes should be recorded with:

1. The requested change and its reason.
2. The users and workflows affected.
3. Expected value.
4. Impact on schedule, cost, security, and complexity.
5. A decision to accept, defer, or reject the change.

The project owner will maintain the prioritized scope and backlog. The scope will be refined after requirements discovery.
