# Personal Log — Fabjan Lika

**Handling:** System Administrator Services — user account management, semester and catalog administration, registration oversight, role-based access control, admin dashboard and analytics

---

# Final Logical Flow Summary

**Week 10:** Admin Analytics, full backend test suite, full integration testing, RBAC validation, pre-push audit, regenerated diagrams, final documentation, project finalization, and final presentation on 8 June.  
**Week 9:** Admin account protection guard, Switch toggle, and NativeSelect dropdowns.  
**Week 8:** Admin Semesters, Admin Registrations, and reusable pagination.  
**Week 7:** Admin Students, Admin Courses, and table design improvements.  
**Week 6:** Admin Dashboard, User Management, email notifications, and approval/refusal flow.  
**Week 5:** Initial backend tests, API/RBAC validation, and login/dashboard diagrams.  
**Week 4:** ERD, BPMN, DFD group design, and admin-related contribution.  
**Week 3:** Frontend base admin pages and class/object/package/component diagrams.  
**Week 2:** User scenarios, use cases, login/access/RBAC diagrams.  
**Week 1:** Functional requirements, admin module scope, and identification of all main sections.

---

## Week 10 — 2026-06-08

This week was focused on the Admin Analytics page, final backend test coverage, full integration testing, RBAC validation, final documentation review, project finalization, and the final project presentation. The Admin Analytics page provided admins with a system-wide summary including account breakdowns by role and status, registration counts by semester, course enrollment figures, and other aggregated metrics. Since the analytics were derived from the existing list endpoints rather than a dedicated analytics API, I ensured the page aggregated and displayed data correctly from the available responses.

I also completed the backend test suite for the admin routes, finalising 19 tests covering all key user management and semester management workflows. These included RBAC tests such as 401 for unauthenticated requests, 403 for non-admin roles, and the `admin` to `system_admin` role alias. I also validated that the admin deactivation guard, 404 responses for missing resources, and semester date handling all behaved correctly under the isolated test environment.

During the final testing phase, I tested Admin Dashboard, Admin Users, Admin Students, Admin Courses, Admin Semesters, Admin Registrations, Admin Analytics, Admin Settings, and Admin Profile. I verified that each page correctly connected with the backend APIs and that displayed data matched the logged-in admin role and the real database state.

A major focus this week was ensuring the final project state was clean and that no sensitive credentials, temporary files, or debug scripts were included in the committed changes. I confirmed that backend environment variables including SMTP credentials and the database URL were gitignored and not exposed in any source file. I also finalised all system-admin documentation including User Scenarios, Activity Diagrams, Sequence Diagrams, and the role-based access flow, ensuring diagrams matched the real implementation rather than an earlier design draft. The rendered PNG exports were regenerated from the accurate Mermaid sources to replace the earlier auto-generated versions. The project was finalized and presented on 8 June.

**Documentation/Diagrams worked on:** Activity Diagram — View Admin Analytics, Component Diagram — Analytics Page, Sequence Diagram — Load Analytics Data, Object Diagram — System Metrics Summary, updated Class Diagram with all admin routes, Test Case Table, Updated User Scenarios — System Admin, updated Activity Diagrams A1–A5, updated Sequence Diagrams S1–S5, Activity Diagram — System Admin Access Flow, README files for Activity and Sequence Diagram folders, pre-push audit notes, Testing Report, Bug Fixing Notes, Design Patterns, Implementation Summary, Meeting Reports, Final Personal Log, Presentation Notes.

**Design Patterns included:** Component-Based Pattern, Service Layer Pattern, Repository Pattern, DTO Pattern, RBAC Pattern, Guard Pattern (admin self-protection), Best-Effort Side-Effect Pattern (email notifications), State Management with React Query.

**Tech explored:** Client-side data aggregation, analytics dashboard patterns, pytest parametrize for role-based tests, SQLite date coercion, test fixture design, backend test coverage review, full integration testing, RBAC validation, React Query cache invalidation, Mermaid CLI diagram rendering, pre-push secret scanning, git check-ignore, gitignore audit, final documentation review, final presentation preparation.

---

## Week 9 — 2026-06-01

This week I focused on security hardening, account protection rules, and UI component improvements. I added a backend guard that prevented admin accounts from being deactivated through the update user endpoint, returning a 403 with a clear message if the request targeted a system admin or admin role. This was important because an admin accidentally or intentionally disabling the only admin account would lock out all administrative access to the platform.

I also replaced plain HTML select dropdowns across all admin pages with a styled NativeSelect component that used a consistent appearance with a chevron icon overlay. I replaced the enable/disable action buttons with a Switch toggle component for a more intuitive account active state control. Both components were built as reusable shadcn-style UI primitives and applied consistently across all pages that had dropdowns or toggle actions.

**Documentation/Diagrams worked on:** Activity Diagram — Toggle Account Active with Admin Guard, Sequence Diagram — Disable Account Rejected for Admin, State Diagram — Account Active Toggle, Component Diagram — NativeSelect and Switch Components, security guard notes.

**Tech explored:** FastAPI HTTP exception guards, RBAC protection rules, custom Switch component, NativeSelect component, shadcn component pattern, form consistency improvements.

---

## Week 8 — 2026-05-25

This week I focused on Admin Semesters and Admin Registrations pages. For Semester Management, I worked on semester creation, editing, activation and deactivation, registration deadlines, drop deadlines, and total weeks. I also implemented logic to ensure that activating a new semester would prompt the admin to deactivate the currently active one, keeping the system consistent with a single active term at a time.

For Admin Registrations, I worked on displaying all student course registrations across semesters, with filters for semester, status, and student name. I also added pagination to the registrations view since this table could contain a large number of records. The same reusable pagination component was applied to Users, Students, Courses, Semesters, and Registrations so all admin list pages behaved consistently.

**Documentation/Diagrams worked on:** Activity Diagram — Activate Semester, Sequence Diagram — Semester Activation Flow, State Diagram — Semester Active Status, Component Diagram — Semesters and Registrations, Object Diagram — Semester with Registrations, DFD subsection — Semester and Registration Data Flow.

**Tech explored:** Semester management API, registrations API, pagination hook, DataPagination component, semester activation logic, multi-page table design.

---

## Week 7 — 2026-05-18

This week I focused on Admin Students and Admin Courses pages. The Admin Students page gave admins a read-level view of all student records including program, study level, GPA, status, and enrollment details. The Admin Courses page allowed admins to view, create, edit, and manage the course catalog including course code, credits, department, and description.

I also worked on the overall admin table design, replacing earlier gradient card layouts and animated wrappers with a cleaner, more consistent structure using bordered containers, a subdued table header, and a divide-by-row layout. This made the admin pages more readable and aligned with the project design system. I also added client-side search and filtering to both pages so admins could find records quickly without waiting for additional API calls.

**Documentation/Diagrams worked on:** Activity Diagram — Manage Course Catalog, Sequence Diagram — Load Students by Admin, Component Diagram — Admin Students and Courses, Object Diagram — Admin with Student and Course Records, DFD subsection — Catalog and Student Data Flow.

**Tech explored:** React table components, client-side filtering, course catalog API, student records API, UI design system alignment.

---

## Week 6 — 2026-05-11

This week I focused on the Admin Dashboard and User Management section. For the Admin Dashboard, I worked on platform-level stat tiles showing total users, active accounts, pending approvals, total students, courses, and semesters. The dashboard needed to provide a quick overview of system state relevant to the admin role rather than showing student- or instructor-specific data.

I also improved the User Management page so admins could see the full user list with role, status, active state, and creation date. I added search and filter support, a pending accounts view for approval and refusal actions, inline role and status editing, and a password reset button. I also wired backend email notifications so that approval, refusal, account creation, role change, and password reset actions each triggered a best-effort notification email to the affected user.

**Documentation/Diagrams worked on:** Activity Diagram — Approve and Refuse Pending Account, Sequence Diagram — Approve User Flow, Component Diagram — User Management Components, State Diagram — Account Lifecycle, Activity Diagram — Admin Dashboard Loading, DFD subsection — User Account Data Flow.

**Tech explored:** React Query, admin dashboard components, users API, email notification wiring, best-effort email pattern, account lifecycle state modelling.

---

## Week 5 — 2026-05-04

This week I focused on testing and improving the System Administrator Services module. I reviewed account management workflows, RBAC validation, dashboard loading, protected routes, and role-based access checks to ensure proper integration between frontend and backend. I also fixed smaller UI and validation issues inside the admin dashboard and user management pages.

Together with the team, we reviewed API connections, system workflows, and documentation before continuing with the remaining development phases. I also began writing backend tests for the admin routes, covering list users, pending accounts, create user, update user role and status, approve, refuse, reset password, and semester management endpoints. These tests used an isolated in-memory SQLite database so the real database was never affected during test runs.

**Documentation/Diagrams worked on:** Sequence Diagram — Login and Dashboard Loading, Communication Diagram — Frontend/API/Database Interaction, Activity Diagram — Dashboard Access, State Diagram — Authentication State, initial testing notes, API connection notes.

**Tech explored:** REST API testing, RBAC validation, pytest with FastAPI TestClient, in-memory SQLite fixture, frontend form handling, workflow debugging, sequence and communication diagram planning.

---

## Week 4 — 2026-04-27

This week was focused more on analysis and system design. I participated in requirements gathering sessions and discussions about the university workflows that the system needed to support. Together with the team, we worked on the ERD, BPMN diagrams, DFD, and database structure for modules such as user management, registrations, semester management, course catalog, roles, and system analytics.

My contribution in the ERD and BPMN work was focused on the System Administrator Services part, especially the relationships between users, roles, students, semesters, course offerings, registrations, and the admin-controlled lifecycle of accounts and academic periods. I also reviewed how these relationships would later support the frontend pages and API responses for the admin module.

**Documentation/Diagrams worked on:** ERD group contribution notes, BPMN group contribution notes, DFD Level 0, DFD Level 1 — System Administrator Services, updated Class Diagram, database relationship notes.

**Tech explored:** ERD modelling, BPMN workflow design, DFD modelling, database relationship planning, academic system analysis.

---

## Week 3 — 2026-04-20

This week I focused on building the main frontend base pages for the System Administrator Services module. I worked on the initial structure for Admin Dashboard, Admin Users, Admin Students, Admin Courses, Admin Semesters, Admin Registrations, Admin Analytics, Admin Settings, and Admin Profile. The goal was to create reusable layouts and keep the navigation consistent across the admin section.

I also started organizing the User Management page, which would later become the main interface for account approval, refusal, creation, role assignment, enable/disable toggling, and password reset actions. I worked with reusable React components such as dashboard stat tiles, filterable tables, forms, search inputs, status badges, and action buttons. At the same time, I prepared early structural documentation to show how the admin sections and main entities would connect.

**Documentation/Diagrams worked on:** Class Diagram draft, Object Diagram draft — Admin with User and Semester, Package Diagram — Admin Module Structure, Component Diagram — Frontend Admin Pages, reusable component notes.

**Tech explored:** React dashboard layouts, reusable UI components, protected routes, administrative workflow interfaces, class and package diagram planning.

---

## Week 2 — 2026-03-30

This week I focused on organizing the structure of the System Administrator Services module and reviewing how platform-level administrative workflows would function inside the system. I worked on planning features related to admin login, user account lifecycle management, account approval and refusal, role assignment, semester creation and activation, course catalog maintenance, and registration oversight. Together with the team, we also discussed frontend-backend communication, role-based access control, and how admin pages should interact with the database and APIs.

I also worked on admin-related user scenarios and use cases. These included scenarios such as an admin reviewing a pending account and approving or refusing it, an admin manually creating a new user account, an admin disabling an account with role-based self-protection rules, an admin resetting a user password, and an admin activating a new semester. This week helped connect the functional requirements with real administrator actions inside the system.

**Documentation/Diagrams worked on:** Use Case Diagram for System Administrator Services, Activity Diagram — Login, Activity Diagram — Admin Access Flow, User Scenarios, RBAC notes.

**Tech explored:** Administrative workflow planning, RBAC structure, frontend-backend integration planning, module architecture design, use case modelling.

---

## Week 1 — 2026-03-23

This week the team held the first project meetings and discussed several ideas before deciding to develop a Student Information and Course Registration System. After discussing the concept with the professor, we finalized the project scope and divided responsibilities between members. My assigned area became System Administrator Services, covering all platform-level administration including user account management, role assignment, semester setup, course catalog management, registration monitoring, and system analytics.

I also contributed to the early functional requirements discussions and helped define the main user roles of the system. For my part, I started identifying the main sections that would belong to the system admin module, including Admin Dashboard, User Management, Student Records, Course Catalog, Semester Management, Registrations Overview, Analytics, and Admin Settings. This helped create a clear starting point for the module before moving into detailed workflows and implementation.

**Documentation/Diagrams worked on:** User Analysis draft, Functional Requirements notes, User Roles, Initial Actor List, Admin Module Scope.

**Tech explored:** Requirements analysis, functional requirements gathering, university management workflows, full-stack project planning.

---

