# UI/UX Design Document

**Project:** Thuto Academy of Excellence Learning Management System (LMS)  
**Document ID:** UX-001  
**Version:** 0.1  
**Status:** Initial design baseline — wireframes, prototypes and usability validation outstanding  
**Owner:** Project Owner, Thuto Academy of Excellence  
**Last updated:** 18 December 2026  
**Related documents:** [Software Requirements Specification](../02-requirements/software-requirements-specification.md) · [System Architecture](./system-architecture.md) · [Database Design](./database-design.md) · [API Design](./api-design.md)

---

## 1. Purpose

This document establishes the user experience (UX), user interface (UI), navigation, page structure, responsive behaviour, accessibility and visual-design direction for the Thuto Academy LMS.

It is a design specification for the approved MVP. It provides a consistent basis for later wireframes, interactive prototypes and frontend implementation using Astro, React, TypeScript and Tailwind CSS.

This document does not claim that visual designs have already been created or usability-tested. Screen-level wireframes, visual prototypes and implementation details remain future deliverables.

## 2. Product context and scope

The LMS supports Thuto Academy of Excellence's supplementary learning programmes for Grade 10 and Grade 11 Mathematics and Physical Sciences.

The interface must help learners access their learning materials and assessments, help teachers manage learning activities and review learner work, and help authorised Academy administrators manage the platform and its academic operations.

The MVP is a responsive web application. It is not a native Android/iOS application.

### 2.1 In-scope experience

- Account invitation, registration/activation, login and account recovery.
- Role-aware dashboards and navigation.
- Student profile and learning overview.
- Course, subject, group and enrolment management.
- Learning units, lessons and learning resources.
- Assessments, attempts, submissions, grading and feedback.
- Learning progress and attendance.
- Announcements and in-app/email notification preferences.
- Reports and authorised exports.
- Administrative account, settings, support and audit workflows.

### 2.2 Out-of-scope experience for the MVP

The UI must not imply that the MVP includes:
- Parent/guardian portal.
- Live video lessons or conferencing.
- Direct learner-to-learner or learner-to-teacher messaging.
- AI tutoring or automated personalised teaching.
- Native mobile applications.
- Complex billing or payment processing.
- Official school progression, promotion or certification decisions.

These capabilities require separate scope approval before being added.

## 3. UX goals and principles

1. **Learning first:** learners should quickly understand what to learn next and how to access it.
2. **Role clarity:** users should see only navigation and actions relevant to their permissions.
3. **Low cognitive load:** use clear labels, predictable layouts and focused pages.
4. **Mobile usability:** essential learning workflows must work on small screens and touch devices.
5. **Accessible by design:** accessibility is part of each component and workflow, not a final styling pass.
6. **Consistent interaction:** similar actions should look and behave consistently across modules.
7. **Visible system status:** show loading, success, empty, error and pending states clearly.
8. **Safe critical actions:** destructive or high-impact actions require appropriate confirmation and explanation.
9. **Privacy by default:** avoid exposing sensitive learner information in dashboards, notifications or shared-screen contexts.
10. **Trustworthy academic records:** show when information is pending, saved, submitted, graded or released; do not imply a result is final before it is.
11. **Progressive disclosure:** present essential information first and advanced details only where needed.
12. **Content readability:** prioritise readable lesson content, mathematical notation and science material.

## 4. User groups and interface needs

The product uses the approved hybrid role-based and contextual authorization model. The following are UX perspectives, not a replacement for the authoritative permission catalogue.

### 4.1 Student

Primary needs:
- View enrolled courses and subjects.
- Find the next lesson or learning activity.
- Read lesson content and access authorised resources.
- View assessment instructions and availability.
- Complete and submit permitted assessments or assignments.
- Review released grades and teacher feedback.
- View personal learning progress and attendance.
- Read announcements and manage permitted notification preferences.
- Manage permitted profile details and account security.

UX considerations:
- Keep the learner dashboard simple and task-oriented.
- Clearly distinguish available, upcoming, in-progress, submitted, graded and closed activities.
- Make submission status and save confirmation easy to understand.
- Do not expose another learner's records.
- Explain access restrictions in plain language without revealing private course or account information.

### 4.2 Teacher

Primary needs:
- View assigned courses and groups.
- Access teaching materials and manage permitted course content.
- Create and manage assessments.
- Review learner submissions.
- Record grades and feedback.
- Monitor relevant learner progress and attendance.
- Publish announcements to an authorised audience.

UX considerations:
- Provide a course-centred workspace.
- Make pending grading and upcoming activities easy to identify.
- Support efficient review of learner work while preserving context.
- Clearly distinguish draft, published, closed and released states.
- Restrict learner lists and records to the teacher's authorised scope.

### 4.3 Academy Administrator

Primary needs:
- Manage student and teacher accounts.
- Issue and manage invitations.
- Manage courses, subjects, groups and enrolments.
- Oversee attendance, academic activity and reports.
- Manage Academy settings and operational incidents.
- Review authorised audit information and controlled recovery workflows.

UX considerations:
- Provide clear administrative navigation and search.
- Show the impact of important actions before confirmation.
- Require reasons where the approved workflow requires them.
- Distinguish account status from enrolment status.
- Protect the last active Academy Administrator from unsafe account/role changes.
- Keep recovery and incident controls separate from routine administration.

### 4.4 Platform Administrator

Platform-level access is restricted to platform operations and approved support/security responsibilities. The interface must not automatically grant access to all Academy academic records simply because a user has a platform-level role.

UX considerations:
- Separate platform operational tools from Academy academic workflows.
- Require explicit permissions and contextual checks for sensitive access.
- Clearly identify privileged actions and record their use.
- Avoid exposing secrets, raw tokens or unnecessary student information in operational views.

### 4.5 Multiple roles

An account may hold more than one role. Where role switching is permitted:
- Provide a clear active-role indicator.
- Let the user switch only to roles actually assigned to that account.
- Require reauthentication for sensitive role transitions where policy demands it.
- Refresh the interface and permissions after switching.
- Never rely on hiding a button as the sole authorization control; the backend remains authoritative.

## 5. Information architecture and navigation

### 5.1 Shared application shell

Authenticated pages use a consistent application shell containing:
- Academy identity and application name.
- Primary navigation appropriate to the active role.
- Current page title and optional breadcrumb.
- Notification access where enabled.
- Account/profile menu.
- Active-role indicator when applicable.
- Main content region.
- Responsive navigation controls for smaller screens.

The shell must not display navigation items the current user cannot access. Direct URL access must still be protected by backend authorization.

### 5.2 Proposed student navigation

- Dashboard
- My Courses
- Assessments
- My Progress
- Attendance
- Announcements
- Notifications
- Profile & Account

### 5.3 Proposed teacher navigation

- Dashboard
- My Courses
- Learning Content
- Assessments
- Submissions & Grading
- Students / Groups (authorised scope only)
- Attendance
- Announcements
- Reports (where permitted)
- Profile & Account

### 5.4 Proposed Academy Administrator navigation

- Dashboard
- Students
- Teachers & Accounts
- Courses & Subjects
- Groups & Enrolments
- Learning Content
- Assessments
- Attendance
- Announcements
- Reports
- Incidents / Support
- Audit (permission restricted)
- Settings
- Profile & Account

### 5.5 Platform operations navigation

Platform operations should be a distinct, permission-controlled area for approved operational responsibilities. It must not be presented as an unrestricted shortcut into Academy academic data.

### 5.6 Navigation behaviour

- Desktop: persistent sidebar or equivalent clear primary navigation.
- Mobile: compact navigation using an accessible menu/drawer or bottom navigation only if usability testing supports it.
- Clearly indicate the current page.
- Keep navigation labels understandable and consistent.
- Avoid deeply nested navigation; use page-level tabs or sections where appropriate.
- Preserve useful page context when returning from a detail view.
- Do not rely on colour alone to communicate the active page or status.

The exact navigation pattern will be confirmed in wireframes and responsive prototype testing.

## 6. Page and screen inventory

The following inventory defines the principal screen families required by the MVP. It is not a final pixel-level design.

### 6.1 Public and authentication screens

| Screen | Main content and actions |
|---|---|
| Sign in | Email, password, validation feedback, recovery link |
| Forgot password | Request recovery without revealing account existence |
| Reset password | Secure token flow, password rules and confirmation |
| Invitation acceptance | Invitation context, identity setup and terms/policy links where approved |
| Email verification | Verification status and next step |
| MFA challenge | Authenticator code or approved recovery flow |
| Access denied / unavailable | Clear explanation and safe next action |

### 6.2 Student screens

| Screen | Main content and actions |
|---|---|
| Student dashboard | Welcome, enrolled courses, next learning activities, recent announcements and progress summary |
| My courses | Enrolled course cards/list, subject, teacher where appropriate and course status |
| Course overview | Course description, units, progress and available activities |
| Unit overview | Lessons and resources in learning order |
| Lesson view | Readable lesson content, resources and permitted progress action |
| Assessment details | Instructions, availability, deadline and attempt information |
| Assessment attempt | Questions, response controls, save state, remaining time if applicable and submit action |
| Submission confirmation | Submission receipt/status and timestamp |
| My submissions/results | Submission status, released grades and feedback |
| Progress | Personal progress summaries and relevant activity history |
| Attendance | Personal attendance records and summaries |
| Announcements | Announcements visible to the student |
| Notifications | Personal notification list and read state |
| Profile & account | Permitted profile details, email/security and notification preferences |

### 6.3 Teacher screens

| Screen | Main content and actions |
|---|---|
| Teacher dashboard | Assigned courses, pending grading, relevant upcoming activities and notices |
| Course workspace | Course overview, units, learner/group context and teaching actions |
| Content editor | Create/update lesson or resource metadata within permission scope |
| Assessment list/editor | Draft, publish, close and manage assessment configuration |
| Submission queue | Filter and review submissions for assigned scope |
| Submission review | Learner work, grading controls, feedback and history |
| Learner overview | Relevant learner progress, assessment and attendance information within scope |
| Group view | Group membership and permitted transfer workflows |
| Attendance workspace | Sessions, learner records and authorised corrections |
| Announcement editor | Compose and publish to a permitted audience |
| Reports | Authorised teaching reports |

### 6.4 Academy Administrator screens

| Screen | Main content and actions |
|---|---|
| Admin dashboard | Operational summary and actionable alerts |
| Student directory | Search, filter and view student profiles within permission scope |
| Student detail | Account/profile summary, enrolments, status history and permitted actions |
| Teacher/account directory | Account and role administration |
| Invitation management | Create, list, resend or revoke invitations |
| Course and subject management | Create and maintain academic structures |
| Group management | Group details, membership and transfer history |
| Enrolment management | Enrol, suspend, reinstate, archive, complete or remove according to lifecycle rules |
| Attendance oversight | Permitted session and attendance summaries |
| Reports | Generate and access authorised reports |
| Incident management | Track, update and close incidents with required permissions |
| Audit viewer | Search and inspect audit events with dedicated permission |
| Settings | Manage permitted Academy configuration |

### 6.5 Platform operations screens

Only approved operational functions should appear here, such as service health, operational incident handling and controlled recovery workflows. Academic data access remains separately permission-controlled and audited.

## 7. Key user journeys

### 7.1 Student learning journey

1. Student accepts a valid invitation and completes required account activation.
2. Student signs in and sees the student dashboard.
3. Student opens an enrolled course.
4. Student selects an available unit and lesson.
5. Student reads the content and opens an authorised resource.
6. Student opens an available assessment.
7. Student reviews instructions and begins an eligible attempt.
8. Student saves responses as supported and submits.
9. Student receives a clear submission confirmation.
10. When grading is released, the student can view the grade and feedback.

At each stage, the interface must reflect the server's authoritative access and workflow state.

### 7.2 Teacher assessment journey

1. Teacher signs in and selects the appropriate active role if necessary.
2. Teacher opens an assigned course.
3. Teacher creates an assessment and configures its approved settings.
4. Teacher reviews the assessment and publishes it.
5. Learners complete and submit eligible attempts.
6. Teacher opens the submission queue.
7. Teacher reviews a submission, records a grade and feedback.
8. Teacher releases the result through the approved workflow.
9. The system records the relevant academic and audit history.

### 7.3 Administrator enrolment journey

1. Administrator opens enrolment management.
2. Administrator selects the relevant student and course.
3. The interface displays enough context to confirm the intended operation.
4. The backend validates the actor's authority, student/account state, course and applicable enrolment rules.
5. The administrator confirms the operation.
6. The interface displays the committed result or a clear error.
7. The updated enrolment status and history are visible to authorised users.

### 7.4 Group transfer journey

1. Authorised user opens a group and selects an eligible learner/enrolment.
2. User chooses the destination group and supplies a reason if required.
3. The interface explains the proposed change.
4. The backend checks current state, permissions, compatibility and concurrency.
5. The transfer is committed atomically or rejected.
6. The interface refreshes the authoritative membership and history.

### 7.5 Account deactivation journey

1. Authorised administrator opens the account.
2. The interface distinguishes account status from enrolment status.
3. Administrator reviews the effect of deactivation.
4. Administrator supplies the required reason and confirms.
5. Backend deactivates the account and revokes sessions while preserving academic records.
6. Interface confirms the committed change and shows the updated status.

## 8. Dashboard design principles

Dashboards should prioritise the user's next useful action rather than attempting to show every available statistic.

### 8.1 Student dashboard

Recommended content order:
1. Welcome and active learning context.
2. Continue learning / next available activity.
3. Enrolled courses.
4. Upcoming or available assessments.
5. Recent announcements.
6. Progress summary.
7. Attendance summary where relevant.

Do not use competitive rankings or public comparisons of learners. Progress indicators should be informative, contextual and based on reliable underlying data.

### 8.2 Teacher dashboard

Recommended content order:
1. Assigned course overview.
2. Pending submissions requiring review.
3. Upcoming assessment or teaching tasks.
4. Recent course activity.
5. Relevant learner/group alerts.
6. Recent announcements.

Only show learner-level information within the teacher's current authorised scope.

### 8.3 Administrator dashboard

Recommended content order:
1. Operational status and important alerts.
2. Student/account tasks requiring attention.
3. Course, group and enrolment overview.
4. Academic activity summaries.
5. Incident and recovery workflow status.
6. Recent administrative activity, subject to permissions.

Dashboard metrics must be defined consistently and must not imply official academic decisions.

## 9. Visual design system

### 9.1 Design direction

The visual identity should feel:
- Professional and trustworthy.
- Supportive and welcoming to secondary-school learners.
- Clear and focused rather than visually crowded.
- Consistent across learner, teacher and administrator experiences.
- Appropriate for an educational institution.

The final colour palette, typography, icon set, spacing scale and component tokens will be documented in the UI component/design-system specification after initial wireframes.

### 9.2 Colour and status

- Use a restrained institutional palette with sufficient contrast.
- Reserve strong status colours for meaningful states.
- Pair status colours with text labels and/or icons.
- Never use colour as the only signal.
- Support visible focus states in every interactive component.
- Check contrast for text, controls, borders and focus indicators.

### 9.3 Typography and content

- Use readable body text and clear heading hierarchy.
- Avoid long unbroken text blocks in dashboards and forms.
- Use consistent line length for lesson reading.
- Ensure mathematical notation, symbols, subscripts, superscripts and scientific units render legibly.
- Provide appropriate overflow or responsive handling for wide equations, tables and diagrams.
- Use plain language for system instructions and error messages.

### 9.4 Layout and spacing

- Use a consistent spacing scale and alignment system.
- Prioritise content hierarchy and whitespace.
- Keep forms and action groups visually organised.
- Avoid dense tables on small screens; provide responsive alternatives.
- Use cards selectively where they clarify grouping, not as decoration for every item.

## 10. Responsive design

The application must support mobile, tablet and desktop layouts.

### 10.1 Mobile

- Essential student learning workflows must be usable on narrow screens.
- Use touch targets with adequate size and spacing.
- Prevent horizontal page overflow.
- Keep primary actions visible and understandable.
- Stack forms and content sections vertically.
- Convert wide tables into labelled cards, responsive rows or controlled horizontal regions where appropriate.
- Ensure assessment controls remain usable without accidental submission.
- Keep navigation accessible without obscuring content.

### 10.2 Tablet

- Use available width efficiently.
- Support compact side navigation or a responsive drawer.
- Maintain readable lesson and assessment layouts.
- Avoid simply stretching desktop tables and multi-column forms.

### 10.3 Desktop

- Use persistent navigation where appropriate.
- Use wider layouts for teacher grading and administration workflows.
- Keep content width readable rather than allowing long text lines to span the entire display.
- Support keyboard navigation and visible focus.

### 10.4 Responsive verification

Wireframes and implementation must be checked at representative narrow, medium and wide viewport sizes. Exact breakpoint values are implementation tokens to be confirmed in the frontend design system, not fixed by this document.

## 11. Accessibility requirements

The design target is **WCAG 2.2 Level AA**.

Design and implementation must consider:
- Semantic page structure and heading hierarchy.
- Keyboard access to all interactive functionality.
- Visible, unobscured focus indicators.
- Accessible names and labels for controls.
- Clear instructions and programmatically associated form errors.
- Sufficient text and non-text contrast.
- Text resizing and zoom without loss of essential content.
- Alternative text for meaningful images and diagrams.
- Captions or equivalent alternatives for any future approved media content.
- Status updates that assistive technologies can identify.
- Accessible authentication and recovery workflows.
- Error prevention and confirmation for important submissions and administrative changes.
- Reduced reliance on drag-only or gesture-only interactions.

Accessibility must be tested with automated checks and manual keyboard/screen-reader review. Automated testing alone does not demonstrate WCAG conformance.

## 12. Forms and validation UX

- Give every field a visible, meaningful label.
- Mark required fields clearly and explain requirements.
- Validate on the server even when client-side validation is provided.
- Present field-level errors next to the relevant control.
- Preserve safe user-entered values when validation fails.
- Avoid clearing an entire form because one field is invalid.
- Explain password and file requirements before submission.
- Do not reveal whether an email account exists during public recovery flows.
- Use confirmation for high-impact actions.
- Ask for a reason where the approved workflow requires one.
- Avoid unnecessary confirmation dialogs for routine, reversible actions.

## 13. Interaction and system states

Every data-driven page and component must account for the following states where applicable:

| State | UX expectation |
|---|---|
| Initial/loading | Indicate that content is loading; avoid misleading empty screens |
| Success | Confirm the completed action and show the authoritative result |
| Empty | Explain why there is no content and offer an appropriate next step |
| Error | Explain what failed in safe, understandable language |
| Offline/network issue | Preserve safe local work where possible and explain retry behaviour |
| Pending | Distinguish queued or awaiting review from completed |
| Disabled | Explain why an action is unavailable when useful |
| Expired session | Explain that the user must sign in again without losing safe unsaved work where possible |
| Access denied | Show a safe permission message without leaking protected resource details |
| Conflict | Explain that data changed and provide a safe refresh/review path |

### 13.1 Save and submission feedback

- Distinguish locally edited, saving, saved and failed-to-save states.
- Do not display “Submitted” until the server confirms the committed submission.
- Where autosave exists, show its latest confirmed status.
- If a network interruption occurs, clearly distinguish unsent changes from confirmed server data.
- Prevent accidental duplicate submissions through UI safeguards and backend idempotency.

### 13.2 Destructive and high-impact actions

For actions such as removing an enrolment, deactivating an account, changing a grade or initiating recovery:
- Explain the effect in plain language.
- Identify the affected resource.
- Collect a required reason.
- Require confirmation at the appropriate risk level.
- Display success only after server confirmation.
- Provide a safe way to inspect the resulting status/history.

The UI confirmation is an additional safeguard, not a replacement for backend authorization or transaction validation.

## 14. Content and learning presentation

- Lessons should prioritise clear reading order and structured headings.
- Support text, images, diagrams and approved downloadable resources.
- Present Mathematics notation and Physical Sciences equations clearly.
- Label downloadable resources with meaningful names and, where available, file type and size.
- Distinguish lesson content from assessment questions and instructions.
- Preserve the original meaning of scientific units, symbols and formulae.
- Provide accessible text alternatives for meaningful diagrams where possible.
- Do not rely on colour alone to explain a graph or scientific diagram.
- Indicate when a resource is unavailable, quarantined or still processing without exposing internal security details.

## 15. Data privacy and safe display

- Display only information required for the current task.
- Do not show sensitive student data in public pages or unauthenticated responses.
- Avoid exposing full personal details in dashboard notifications or browser page titles.
- Do not include sensitive data in URLs.
- Use generic public authentication messages where account enumeration is a risk.
- Ensure shared-device workflows make logout and session expiry understandable.
- Avoid retaining sensitive form values in browser state longer than needed.
- Restrict screenshots, exports and report views according to permissions and policy.
- Do not use real student records in design prototypes, screenshots or usability tests without an approved lawful basis and safeguards; use synthetic data by default.

## 16. Frontend implementation alignment

The approved frontend direction is Astro integrated with React and TypeScript.

- Astro provides application routing, layouts and suitable public/static content.
- React provides interactive authenticated application components.
- Authenticated pages and student-specific information must not be statically generated or publicly cached.
- Tailwind CSS and CSS Modules provide styling.
- React built-ins manage local component state.
- TanStack Query manages server state and cache synchronisation.
- React Hook Form and Zod support form state and client-side validation.
- Vitest and React Testing Library support component/unit testing.
- Playwright supports end-to-end workflow testing.

The UI must treat the FastAPI backend as authoritative for identity, permissions, business rules and persisted state. Client-side state is never the final source of truth for academic records.

## 17. Reusable component inventory

The frontend should establish a consistent component library. Initial component families include:

### 17.1 Application shell
- App layout
- Sidebar/navigation
- Mobile navigation
- Header/top bar
- Breadcrumbs
- Page title/action area
- Role switcher
- Account menu

### 17.2 Data display
- Course card/list item
- Status badge
- Progress indicator
- Empty state
- Data table
- Responsive data list
- Pagination controls
- Filter/search bar
- Detail panel
- Activity timeline

### 17.3 Forms and actions
- Text input
- Password input
- Select and multi-select where justified
- Checkbox/radio controls
- Date/time controls where required
- File upload control
- Form field/error message
- Primary/secondary button
- Confirmation dialog
- Toast/inline feedback

### 17.4 Learning and assessment
- Lesson content layout
- Resource item
- Equation/content display wrapper
- Assessment question types approved for MVP
- Attempt status indicator
- Save status indicator
- Submission confirmation
- Grade/feedback panel

### 17.5 Administration
- Account status panel
- Enrolment lifecycle control
- Group membership list
- Permission-aware action menu
- Audit event detail
- Incident status panel

Components must be accessible, responsive, documented and tested. Avoid building an oversized component framework before repeated needs are demonstrated.

## 18. UX research and validation plan

Before finalising high-impact workflows, validate the proposed designs with representative users where feasible and appropriate.

Suggested activities:
1. Review learner tasks: finding a course, opening a lesson and submitting an assessment.
2. Review teacher tasks: creating an assessment and grading a submission.
3. Review administrator tasks: inviting a student, enrolling a learner and transferring a group member.
4. Test mobile layouts on a real small-screen device.
5. Conduct keyboard-only navigation checks.
6. Conduct screen-reader checks on core workflows.
7. Review confusing labels, errors and status messages.
8. Record usability findings and prioritise changes.

Participation must be voluntary and age-appropriate. Use synthetic accounts and sample learning data wherever possible. Do not collect unnecessary personal information during usability testing.

## 19. UI/UX acceptance criteria

The UI/UX design baseline is ready for implementation planning when:

- All approved MVP roles have defined navigation and core screen inventories.
- The student, teacher and administrator critical journeys have been mapped.
- Wireframes exist for the highest-priority screens.
- Mobile, tablet and desktop behaviour is specified for core workflows.
- Loading, empty, error, success, pending and access-denied states are designed.
- Form validation and high-impact confirmation patterns are specified.
- Accessibility requirements are represented in component and page designs.
- No out-of-scope MVP capability is presented as available.
- UI permissions align with the approved authorization model.
- Designs are traceable to the SRS and API contracts.

Implementation acceptance additionally requires functional, responsive, accessibility, security and end-to-end testing. A completed design document alone does not demonstrate these criteria.

## 20. Open design and validation register

| ID | Item | Required next step |
|---|---|---|
| UX-01 | Visual identity and design tokens | Define palette, typography, spacing, radii and elevation in the design-system specification |
| UX-02 | Navigation validation | Wireframe role-specific navigation and test common tasks |
| UX-03 | Dashboard priorities | Validate the proposed dashboard information hierarchy |
| UX-04 | Screen wireframes | Create low-fidelity wireframes for critical MVP screens |
| UX-05 | Assessment experience | Prototype attempt, autosave, timeout/availability and submission states |
| UX-06 | Teacher grading | Prototype submission review, feedback, grade release and history |
| UX-07 | Enrolment lifecycle | Prototype suspend, archive, complete and remove distinctions |
| UX-08 | Responsive behaviour | Test representative mobile, tablet and desktop layouts |
| UX-09 | Accessibility | Review designs against WCAG 2.2 AA and plan manual testing |
| UX-10 | Mathematical/scientific content | Verify equation, diagram, table and unit readability |
| UX-11 | Privacy | Review all dashboard, notification, export and shared-device displays |
| UX-12 | Usability testing | Plan appropriate task-based testing with representative users |
| UX-13 | Component library | Define reusable components and their interaction/accessibility states |
| UX-14 | Requirements traceability | Map screens and journeys to SRS requirements, use cases and API operations |

## 21. Design tools

No paid external tool is required to create or maintain this document.

The following tools are optional and may be used when the project reaches visual prototyping:

| Tool | Intended use | Project role |
|---|---|---|
| Figma (free tier, subject to current plan limits) | Wireframes and interactive visual prototypes | Optional visual design workspace |
| Excalidraw | Quick sketches and user-flow diagrams | Optional lightweight sketching |
| diagrams.net (draw.io) | Navigation maps and workflow diagrams | Optional diagramming |
| GitHub | Version-controlled design documentation and review | Project documentation source of truth |
| VS Code | Editing frontend code and project documents | Development environment |

Tool availability, free-tier limits and terms may change. The project should not depend on a paid subscription for its core documentation. Design exports and important decisions should be stored in the repository where practical.

## 22. Approval and change control

This document records the initial UI/UX direction under the Project Owner's previously stated approval to proceed with the Phase 3 design direction. It does not mean that wireframes, prototypes, visual tokens or usability outcomes have been reviewed or technically validated.

Material changes must be assessed against the approved SRS, system architecture, database design and API design. New product capabilities outside the MVP require explicit scope approval.

---

## Appendix A — Suggested first wireframe set

The first visual design pass should focus on the workflows with the greatest user and system impact:

1. Sign-in and account activation.
2. Student dashboard.
3. Student course overview and lesson page.
4. Assessment instructions and attempt page.
5. Submission confirmation and results.
6. Teacher dashboard.
7. Teacher submission review and grading.
8. Academy Administrator dashboard.
9. Student profile and enrolment management.
10. Group transfer confirmation and result.

These screens provide a practical foundation for validating the main user journeys before designing lower-priority screens.

## Appendix B — Related project documents

- [Software Requirements Specification](../02-requirements/software-requirements-specification.md)
- [System Architecture](./system-architecture.md)
- [Database Design](./database-design.md)
- [API Design](./api-design.md)
