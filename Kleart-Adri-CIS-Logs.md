# Personal Log — Kleart Adri

**Handling:** Teacher and Academic Staff Services — academic workflows, instructor pages, attendance and grade management

>

---
# Final Logical Flow Summary

**Week 10:** Full integration testing, RBAC validation, bug fixing, final documentation, project finalization, and final presentation on 8 June.  
**Week 9:** Attendance, Grades Management, Students Section, and related workflow/data diagrams.  
**Week 8:** Assignments, submission review, and assignment/submission diagrams.  
**Week 7:** Teacher Course Detail, Weekly Materials, and course/material diagrams.  
**Week 6:** Instructor Dashboard, My Courses, and dashboard/course data flow diagrams.  
**Week 5:** Initial testing, API/RBAC validation, and login/dashboard diagrams.  
**Week 4:** ERD, BPMN, DFD group design, and teacher-related database/workflow contribution.  
**Week 3:** Frontend base pages and early class/object/package/component diagrams.  
**Week 2:** User scenarios, use cases, login/access flows, and RBAC planning.  
**Week 1:** Functional requirements, teacher module scope, and identification of all main sections.

## Week 10 — 2026-06-08

This week was focused on final integration testing, RBAC validation, bug fixing, final documentation review, project finalization, and the final project presentation. I tested the full Teacher and Academic Staff Services module, including Instructor Dashboard, My Courses, Teacher Course Detail Page, Weekly Materials, Teacher Assignments, Attendance, Grades Management, Students Section, and Academic Staff support pages. I checked whether each section was correctly connected with backend APIs and whether the displayed data matched the logged-in user’s role.

A major focus this week was making sure that teachers could access only their assigned courses, students, materials, assignments, attendance sessions, and grades. I also reviewed error handling, API responses, form validation, React Query cache updates, and UI consistency. Final corrections were made to the documentation so that the written report matched the real frontend sections and the final implemented workflows.

During the finalization phase, I also helped prepare the project for presentation. This included reviewing the main teacher workflows, checking the diagrams used in the documentation, preparing the explanation for the Teacher and Academic Staff Services part, and making sure the module could be clearly demonstrated. The project was finalized and presented on 8 June.

**Documentation/Diagrams worked on:** Updated Use Case Diagram with RBAC, Sequence Diagram — Protected API Access, Communication Diagram — Full Teacher Module Request Flow, Component Diagram - Full Teacher Module, Package Diagram - Final Teacher Module Structure, updated Class Diagram, updated Object Diagrams, Testing Report, Test Case Table, Bug Fixing Notes, Design Patterns, Implementation Summary, Meeting Reports, Final Personal Log, Presentation Notes.

**Design Patterns included:** Component-Based Pattern, Service Layer Pattern, Repository Pattern, DTO Pattern, Factory Pattern, Builder Pattern, RBAC Pattern, State Management/Observer-like Pattern with React Query.

**Tech explored:** REST API testing, RBAC validation, integration testing, React Query cache invalidation, UI validation, design pattern documentation, final documentation review, final presentation preparation.

---

## Week 9 — 2026-06-01

This week I focused on Attendance Management, Grades Management, and the Students Section. In Attendance Management, I worked on attendance sessions, student attendance rows, attendance status actions, and saving or updating attendance records. The attendance page needed to support statuses such as present, absent, late, and excused while keeping the data connected to the selected course and class session.

I also reviewed the behavior for past, current, and future attendance sessions. Past attendance records should be loaded from the database, current sessions should be editable when allowed, and future sessions should not be filled before the class happens. Since attendance has several states and validation rules, I expanded the documentation for the attendance workflow.

In Grades Management, I worked on filters such as faculty, program and study level, academic year and semester, and course. I also reviewed grade components such as midterm, project, quiz, and final exam, together with grade value validation, final grade calculation, and pass/fail status. In the Students Section, I reviewed student search, filtering, enrolled student lists, academic overview, attendance risk indicators, and student course registration data where applicable.

**Documentation/Diagrams worked on:** Activity Diagram - Mark Attendance, Activity Diagram — Update Attendance, State Diagram — Attendance Status, Sequence Diagram — Save Attendance, Communication Diagram - Attendance API Flow, DFD subsection — Attendance Data Flow, Object Diagram — Attendance Session with Student Records, Activity Diagram - Grade Entry, Activity Diagram - Student Filtering, Sequence Diagram — Save Grades, Sequence Diagram — Load Students by Course, State Diagram - Grade Status, Object Diagram — Student Grade Record, Component Diagram — Grades Management Components, Component Diagram - Students Section Components.

**Tech explored:** Attendance API, Grades API, registrations API, React Query mutations, form state handling, attendance validation, student filtering, grade validation, final grade calculation, academic records integration.

---

## Week 8 — 2026-05-25

This week I focused on the Teacher Assignments Page and student submission review. I worked on assignment creation and editing, due date and time handling, week/topic connection, submitted and missing submission tabs, and viewing submitted files or links. I also improved validation and feedback messages for teacher actions.

The assignment section needed to stay connected with the selected course offering and the students enrolled in that course. I reviewed how assignment data should move between the teacher interface, backend API, database, and student submissions. This helped make the assignment workflow clearer and easier to document.

**Documentation/Diagrams worked on:** Activity Diagram — Create Assignment, Activity Diagram — Review Submissions, Sequence Diagram — Assignment Creation, Sequence Diagram — Submission Review, State Diagram — Assignment Status, Object Diagram — Assignment with Submissions, Communication Diagram — Assignment API Flow, DFD subsection — Assignment and Submission Data Flow.

**Tech explored:** Assignment workflow implementation, form validation, submission review logic, protected file/link viewing, React state management.

---

## Week 7 — 2026-05-18

This week I focused on the Teacher Course Detail Page and Weekly Materials section. The Teacher Course Detail Page was important because it connects several teacher workflows under one selected course context, including Materials, Assignments, Attendance, and Grades. I improved the page structure, tab navigation, selected course loading, and the way course offering data is passed to the related sections.

I also worked on Weekly Materials, including material types such as file, link, video, and text. I reviewed material statuses such as draft, scheduled, and published, and connected the material workflow with the selected course, week, topic, and teacher-specific access. This made the materials section more connected to the actual teaching process instead of behaving like a separate static page.

**Documentation/Diagrams worked on:** State Diagram — Course Detail Tabs, Activity Diagram — Open Course Detail, Component Diagram — Course Detail with Child Sections, Package Diagram update, Activity Diagram — Upload Weekly Material, Sequence Diagram — Create/Update Material, State Diagram — Material Status, Communication Diagram — Materials API Flow, DFD subsection — Materials Data Flow.

**Tech explored:** React Router, URL search parameters, tab navigation, material API integration, form handling, material status modelling.

---

## Week 6 — 2026-05-11

This week I focused on improving the Instructor Dashboard and My Courses section. For the Instructor Dashboard, I worked on teacher-specific dashboard cards, notifications, today’s schedule, next class information, course summaries, and quick access to important teacher actions. The dashboard needed to show data related only to the logged-in teacher instead of general or hardcoded information.

I also improved the My Courses section so teachers could see only their assigned courses, together with academic year, semester, program, study level, student count, materials count, and weekly progress. The course progress logic was planned around completed weeks out of the total semester weeks. This helped make the course overview more useful and realistic for teachers.

**Documentation/Diagrams worked on:** Activity Diagram — Instructor Dashboard Loading, Sequence Diagram — Fetch Dashboard Data, Component Diagram — Dashboard Components, State Diagram — Dashboard UI States, Activity Diagram — View Assigned Courses, Sequence Diagram — Load Teacher Courses, Object Diagram — Teacher with Assigned Course Offerings, DFD subsection — Assigned Courses Data Flow.

**Tech explored:** React Query, dashboard components, notifications API, course offering API, progress bar logic, UI state handling.

---

## Week 5 — 2026-05-04

This week I focused on testing and improving the Teacher and Academic Staff Services module. I reviewed attendance workflows, grade entry, dashboard loading, protected routes, and role-based access validation to ensure proper integration between frontend and backend. I also fixed smaller UI and validation issues inside the teacher dashboard and academic pages.

Together with the team, we reviewed API connections, system workflows, and documentation before continuing with the remaining development phases. I also prepared notes for the login and dashboard sequence flow, showing how the teacher logs in, how the system validates the role, and how the dashboard loads teacher-specific academic data.

**Documentation/Diagrams worked on:** Sequence Diagram — Login and Dashboard Loading, Communication Diagram — Frontend/API/Database Interaction, Activity Diagram — Dashboard Access, State Diagram — Authentication State, initial testing notes, API connection notes.

**Tech explored:** REST API testing, RBAC validation, frontend form handling, workflow debugging, sequence and communication diagram planning.

---

## Week 4 — 2026-04-27

This week was focused more on analysis and system design. I participated in requirements gathering sessions and discussions about the university workflows that the system needed to support. Together with the team, we worked on the ERD, BPMN diagrams, DFD, and database structure for modules such as registrations, attendance, grade management, academic records, course offerings, and user roles.

My contribution in the ERD and BPMN work was focused on the Teacher and Academic Staff Services part, especially the relationships between teachers, course offerings, students, weekly materials, assignments, submissions, attendance records, grades, semesters, and academic records. I also reviewed how these relationships would later support the frontend pages and API responses for the teacher module.

**Documentation/Diagrams worked on:** ERD group contribution notes, BPMN group contribution notes, DFD Level 0, DFD Level 1 — Teacher and Academic Staff Services, updated Class Diagram, database relationship notes.

**Tech explored:** ERD modelling, BPMN workflow design, DFD modelling, database relationship planning, academic system analysis.

---

## Week 3 — 2026-04-20

This week I focused on building the main frontend base pages for the Teacher and Academic Staff Services module. I worked on the initial structure for Instructor Dashboard, My Courses, Teacher Course Detail Page, Attendance Page, Grades Management, Students Section, and academic staff pages related to semester registrations and academic records. The goal was to create reusable layouts and keep the navigation simple across the teacher module.

I also started organizing the Teacher Course Detail Page, which would later connect Materials, Assignments, Attendance, and Grades under one selected course context. I worked with reusable React components such as dashboard cards, course cards, tables, forms, filters, page headers, tabs, and status badges. At the same time, I prepared early structural documentation to show how the frontend sections and main entities would connect.

**Documentation/Diagrams worked on:** Class Diagram draft, Object Diagram draft — Teacher with Course Offering and Students, Package Diagram — Teacher Module Structure, Component Diagram — Frontend Teacher Pages, reusable component notes.

**Tech explored:** React dashboard layouts, reusable UI components, protected routes, academic workflow interfaces, class and package diagram planning.

---

## Week 2 — 2026-03-30

This week I focused on organizing the structure of the Teacher and Academic Staff Services module and reviewing how academic workflows would function inside the system. I worked on planning features related to teacher login, assigned courses, attendance management, weekly materials, assignment creation, submission review, grade entry, student filtering, and academic staff workflows. Together with the team, we also discussed frontend-backend communication, role-based access control, and how instructor and academic staff pages should interact with the database and APIs.

I also worked on teacher-related user scenarios and use cases. These included scenarios such as a teacher viewing assigned courses, opening a course detail page, uploading weekly materials, creating assignments, marking attendance, entering grades, and viewing enrolled students. This week helped connect the functional requirements with real user actions inside the system.

**Documentation/Diagrams worked on:** Use Case Diagram for Teacher and Academic Staff Services, Activity Diagram — Login, Activity Diagram — Teacher Access Flow, Activity Diagram — Academic Staff Access Flow, User Scenarios, RBAC notes.

**Tech explored:** Academic workflow planning, RBAC structure, frontend-backend integration planning, module architecture design, use case modelling.

---

## Week 1 — 2026-03-23

This week the team held the first project meetings and discussed several ideas before deciding to develop a Student Information and Course Registration System. After discussing the concept with the professor, we finalized the project scope and divided responsibilities between members. My assigned area became Teacher and Academic Staff Services, including instructor dashboards, attendance management, gradebook functionality, course materials, assignments, student lists, and academic records support.

I also contributed to the early functional requirements discussions and helped define the main user roles of the system. For my part, I started identifying the main sections that would belong to the teacher and academic staff module, including Instructor Dashboard, My Courses, Teacher Course Detail Page, Weekly Materials, Teacher Assignments, Attendance, Grades Management, Students Section, and Academic Staff support pages. This helped create a clear starting point for the module before moving into detailed workflows and implementation.

**Documentation/Diagrams worked on:** User Analysis draft, Functional Requirements notes, User Roles, Initial Actor List, Teacher Module Scope.

**Tech explored:** Requirements analysis, functional requirements gathering, university management workflows, full-stack project planning.

---


