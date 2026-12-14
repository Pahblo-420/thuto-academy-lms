# Project Charter

**Project:** Thuto Academy LMS  
**Document ID:** TA-LMS-PC-001  
**Version:** 0.2 — Planning draft  
**Status:** Draft for review  
**Last updated:** 14 December 2026

## 1. Project overview

Develop a web-based Learning Management System (LMS), initially for Thuto Academy of Excellence, with a foundation that can support additional educational institutions in the future.

The platform will provide a centralized environment for educators to publish structured learning content and for students to access lessons, complete assessments, and monitor learning progress.

## 2. Project vision

Provide an accessible, reliable, and secure digital learning environment that supports independent learning and effective academic administration.

## 3. Background and problem statement

Educational activities can become fragmented when learning materials, assignments, submissions, feedback, and academic records are managed through separate channels or manual processes. This can make it difficult for students to find current resources and for educators to monitor learning activities.

The LMS is intended to bring these activities into a structured platform. The specific workflows and pain points must be validated with academy stakeholders during requirements analysis.

## 4. Initial context

- **Initial institution:** Thuto Academy of Excellence.
- **Location context:** Phuthaditjhaba / QwaQwa, South Africa.
- **Initial grades:** Grade 10 and Grade 11.
- **Initial subjects:** Mathematics and Physical Sciences.
- **Learning model:** Primarily asynchronous.
- **Initial user groups:** Students, teachers, and institution administrators.
- **Device strategy:** Responsive web application for mobile phones, tablets, and desktop computers.

## 5. Objectives

1. Provide secure authentication and appropriate role-based access.
2. Allow institution administrators to manage users and academic structures.
3. Allow teachers to create and manage courses, modules, lessons, and learning resources.
4. Allow students to access enrolled courses and complete learning activities asynchronously.
5. Support assignments, quizzes, submissions, grading, and feedback.
6. Provide useful views of student progress and academic activity.
7. Establish an architecture that can later support multiple institutions with strong data isolation.

## 6. High-level scope

The proposed initial release includes authentication, user and course management, enrolments, learning content, assessments, grading, progress tracking, and basic dashboards.

The initial release excludes live video conferencing, native Android/iOS applications, AI tutoring, a parent portal, complex subscription billing, and self-service onboarding for multiple institutions. Scope will be refined and approved through requirements analysis.

## 7. Key stakeholders

- Project owner / product lead.
- Thuto Academy management.
- Teachers.
- Students.
- Parents or guardians where relevant to approved workflows.
- Future participating institutions.
- Platform administrators for a future multi-institution service.

## 8. Assumptions and constraints

### Assumptions
- The initial product will serve one institution.
- Teachers or authorized administrators will publish learning content.
- Students will normally access the platform through an internet connection.
- The first academic content focus will be Grades 10–11 Mathematics and Physical Sciences.

### Constraints
- Development capacity, budget, hosting costs, and delivery dates still need to be established.
- Student information requires careful privacy and access controls.
- The application must remain usable on a range of screen sizes and connection conditions.

## 9. Preliminary success criteria

The MVP will be considered functionally demonstrated when authorized users can sign in; administrators can manage relevant users and academic structures; teachers can publish courses and lessons; students can access their enrolled content; students can submit assessments; teachers can grade work and provide feedback; and progress information can be viewed by appropriately authorized users.

Detailed, testable acceptance criteria will be defined during requirements analysis.

## 10. Governance and approval

This charter is a planning draft. Project scope, budget, schedule, and final authorization remain subject to stakeholder review. Material decisions and changes will be recorded in the repository.

## 11. Related documents

- [Business case](business-case.md)
- [Stakeholder register](stakeholder-register.md)
- [Project scope](project-scope.md)
- [Feasibility study](feasibility-study.md)
- [Risk register](risk-register.md)
- [Project roadmap](project-roadmap.md)
