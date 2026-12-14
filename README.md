# Thuto Academy LMS

A scalable Learning Management System (LMS) developed initially for Thuto Academy of Excellence, with an architecture intended to support additional educational institutions in the future.

The project is being developed as a practical software engineering exercise following the Software Development Life Cycle (SDLC). The repository records the planning, requirements, design, implementation, testing, deployment, and maintenance work—not only the application source code.

## Project status

**Current stage:** Phase 1 — Planning and Feasibility  
**Documentation status:** Initial planning drafts  
**Initial institution:** Thuto Academy of Excellence  
**Initial academic focus:** Grade 10 and Grade 11 Mathematics and Physical Sciences  
**Learning delivery:** Asynchronous  
**Initial users:** Students, teachers, and institution administrators  
**Device support:** Responsive web experience for mobile, tablet, and desktop

Project decisions and requirements are subject to review as stakeholder needs are validated. A draft in this repository should not be interpreted as a production commitment.

## Project objectives

- Provide a centralized environment for educational content and learning activities.
- Enable teachers to organize courses, lessons, resources, and assessments.
- Allow students to access learning materials and complete learning activities asynchronously.
- Support assessment submissions, grading, feedback, and progress tracking.
- Give institution administrators tools to manage users and academic operations.
- Establish a foundation that can later support multiple institutions with appropriate tenant isolation.

## Documentation

| SDLC phase | Documentation |
|---|---|
| 01 — Planning and feasibility | [Project charter](docs/01-planning/project-charter.md) · [Business case](docs/01-planning/business-case.md) · [Stakeholders](docs/01-planning/stakeholder-register.md) · [Scope](docs/01-planning/project-scope.md) · [Feasibility](docs/01-planning/feasibility-study.md) · [Risk register](docs/01-planning/risk-register.md) · [Roadmap](docs/01-planning/project-roadmap.md) |
| 02 — Requirements analysis | To be developed |
| 03 — System design | To be developed |
| 04 — Implementation | To be developed |
| 05 — Testing | To be developed |
| 06 — Deployment | To be developed |
| 07 — Maintenance | To be developed |

## Proposed initial release

The initial Minimum Viable Product (MVP) is expected to cover:

- Authentication and role-based access.
- Student, teacher, and institution administration.
- Grades, subjects, courses, and enrolments.
- Course modules, lessons, and learning resources.
- Assignments, quizzes, submissions, grading, and feedback.
- Basic student progress views and administrative reporting.

Live conferencing, native mobile applications, parent portals, AI tutoring, and multi-institution self-service onboarding are not part of the proposed initial MVP. Scope will be validated during requirements analysis.

## Engineering approach

The project will use documented requirements, explicit architectural decisions, version control, incremental implementation, and testing throughout development. Technology choices will be confirmed during system design rather than treated as fixed before requirements are understood.

## Repository structure

```text
docs/
  01-planning/
  02-requirements/
  03-system-design/
  04-implementation/
  05-testing/
  06-deployment/
  07-maintenance/
src/
tests/
public/
```

Application directories will be populated when implementation begins.

## Privacy and security

This is a public repository. Do not commit passwords, API keys, access tokens, private student or guardian information, real academic records, or sensitive operational/security details. Use synthetic data in examples and tests. Any production handling of learner information must be reviewed against applicable privacy and safeguarding obligations.

## Project decisions

Important decisions, their context, alternatives, and consequences will be recorded as the project evolves. Changes to scope and requirements should be traceable rather than silently replacing earlier decisions.

## Status disclaimer

This repository documents a project under development. Features described as proposed or planned are not yet implemented unless explicitly identified as complete.
