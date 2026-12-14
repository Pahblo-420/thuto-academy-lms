# Feasibility Study

**Project:** Thuto Academy LMS  
**Document ID:** TA-LMS-FEA-001  
**Version:** 0.1 — Preliminary assessment  
**Status:** Draft; validation required  
**Last updated:** 14 December 2026

## 1. Purpose

Assess whether the proposed LMS appears achievable from technical, economic, operational, schedule, and legal/privacy perspectives. This is an initial qualitative assessment, not a final investment decision.

## 2. Technical feasibility

**Preliminary assessment: Feasible, subject to architecture and security validation.**

A modern responsive web application backed by a relational database can support the proposed workflows: user accounts, courses, enrolments, lessons, assessment submissions, grading, and progress records.

Technical questions to resolve during design include:

- Authentication, session management, and role-based authorization.
- Secure file uploads and access-controlled resource delivery.
- Database design for academic records and future institution boundaries.
- Video and document storage, bandwidth, and delivery.
- Backups, monitoring, and recovery.
- Accessibility, responsive behavior, and low-bandwidth performance.
- Automated testing and deployment practices.

Technology choices should be finalized after requirements and architecture trade-offs are understood.

## 3. Economic feasibility

**Preliminary assessment: Potentially feasible; costs are not yet quantified.**

A phased MVP can limit initial infrastructure and feature costs. A realistic budget still needs estimates for:

- Development and testing effort.
- Application hosting and database services.
- File and video storage and bandwidth.
- Domain, email, and notification services.
- Backups, monitoring, and security maintenance.
- Training and ongoing support.

The project should compare the cost and fit of building a dedicated LMS with adopting or adapting an existing LMS before substantial implementation begins. No savings or financial return are assumed without evidence.

## 4. Operational feasibility

**Preliminary assessment: Feasible if workflows and support responsibilities are validated.**

Teachers and administrators will need clear workflows for account management, course publishing, assessment handling, and student support. Students need a simple, mobile-friendly way to find lessons and submit work.

Operational preparation should include:

- Teacher and administrator onboarding.
- Content publishing responsibilities.
- Account recovery and support procedures.
- Guidance for students using the platform.
- A process for correcting academic records.
- Clear ownership of platform maintenance.

## 5. Schedule feasibility

**Preliminary assessment: A staged delivery is realistic; dates cannot yet be committed.**

A reliable schedule depends on requirements, available development time, stakeholder availability, infrastructure decisions, and the complexity of assessment workflows.

The project should use milestones and short development iterations. A detailed schedule will be prepared after requirements are prioritized and estimated.

## 6. Legal, privacy, and safeguarding considerations

The platform is intended for school-age learners and may process personal information and academic records. Before production use, the project must review applicable South African privacy and child-safeguarding obligations, including the Protection of Personal Information Act (POPIA), and obtain appropriate institutional guidance.

Design considerations include data minimization, purpose limitation, access controls, retention and deletion rules, secure processing, incident response, and appropriate consent or authorization processes. This document is not legal advice or a compliance certification.

## 7. Connectivity and accessibility

Asynchronous learning reduces dependence on live attendance but does not remove the need for internet access. The design should consider:

- Lightweight pages and compressed resources.
- Clear file-size guidance.
- Downloadable documents where permitted.
- Video alternatives such as transcripts or notes where practical.
- Responsive layouts and accessible controls.
- Helpful error and retry behavior for interrupted submissions.

## 8. Preliminary conclusion

The project appears feasible as a phased web application, provided that requirements are validated, operating costs are estimated, privacy and safeguarding obligations are reviewed, and the MVP is kept under control.

## 9. Evidence and actions still required

- Compare suitable existing LMS products with a custom build.
- Obtain realistic hosting and storage estimates.
- Validate workflows with academy management and teachers.
- Establish development capacity and a delivery schedule.
- Review privacy, consent, retention, and safeguarding requirements.
- Confirm operational ownership and support arrangements.

Reassess this study before approving substantial implementation.
