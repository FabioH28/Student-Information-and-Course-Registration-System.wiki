# Weekly Progress Log — Student Academic Services

Personal weekly log for the Student Academic Services module of the CIS (Campus Information System), 
covering the student dashboard, course registration, timetable, grades, attendance, materials, and AI chatbot.

---

## Week 1 — 2026-03-23

This week the team held the first project meetings and discussed several ideas before deciding to develop a Student Information and Course Registration System. After discussing the project concept with the professor, responsibilities were divided between members. My assigned area became Student Academic Services, including student dashboards, course registration, timetable management, grades, and AI chatbot functionality. I also contributed to early functional requirements discussions and helped define student-related workflows and user interactions inside the platform.

**Tech explored:** Requirements analysis, student system workflows, full-stack project planning.

---

## Week 2 — 2026-03-30

This week I focused on organizing the structure of the Student Academic Services module and reviewing how student workflows would function inside the system. I worked on planning features related to course browsing, registrations, timetable management, grade tracking, and AI chatbot support. Together with the team, we also discussed frontend-backend communication, API structures, and role-based access requirements for student pages and workflows.

**Tech explored:** Student workflow planning, frontend-backend integration planning, RBAC structure, module architecture design.

---

## Week 3 — 2026-04-20

This week I focused on building the main frontend pages for Student Academic Services. I completed the initial structure for the student dashboard, profile, course catalog, registration, timetable, grades, and AI chatbot pages. I also connected several student pages with backend APIs and worked on creating reusable layouts and simple navigation between modules. The main goal was improving the overall student experience and organizing academic information clearly inside the dashboard.

**Tech explored:** React dashboard layouts, reusable UI components, API integration, AI chatbot interfaces.

---

## Week 4 — 2026-04-27

This week was focused more on analysis and system design. I participated in requirements gathering sessions and discussions regarding student workflows and academic processes inside the platform. Together with the team, we worked on the ERD, BPMN diagrams, and database structure for students, enrollments, courses, offerings, grades, attendance records, and AI chatbot sessions. I also helped review how student registration and academic workflows would interact with the rest of the system.

**Tech explored:** ERD modelling, BPMN workflow design, database relationship planning, academic system analysis.

> *(Diagrams: ERD v1, BPMN — Student Registration Flow. To be edited and embedded later.)*

---

## Week 5 — 2026-05-04

This week I focused on testing and improving the Student Academic Services module. I reviewed student workflows related to course browsing, registration, timetable generation, grade viewing, and AI chatbot interactions to ensure proper frontend-backend integration. I also fixed smaller UI and validation issues across the student dashboard and improved API response handling for registration and chatbot features. Together with the team, we reviewed system workflows, documentation, and API stability before continuing with the next development stages.

**Tech explored:** Student API testing, AI chatbot workflow validation, frontend form handling, workflow debugging.

---

## Week 6 — 2026-05-11

This week I focused on expanding the student experience and making the dashboard feel more complete. I worked on improving the Course Registration flow so that students could browse available subjects, request enrollment, and have those requests routed through academic staff for approval. I also worked on the Available Subjects and Selected Subjects pages, making sure they correctly reflected each student's program, year, and faculty. Together with the team, we discussed how electives should behave differently from required subjects and refined the rules around semester windows and registration deadlines.

**Tech explored:** Course registration workflow, elective vs. required subject rules, semester window handling, approval routing.

---

## Week 7 — 2026-05-18

This week I focused on the academic content pages and a broader logic overhaul of the student side. I improved the Attendance page with summary cards and a color-coded table, removed the older Recommendations page, and rebuilt the Risk Warning page so it combines attendance risk and grades below the pass mark. I also made the AI chatbot data-aware so it can answer questions about the student's own courses, grades, and attendance, and reworked the TopBar search into a role-aware page jumper. The Course Detail page also got the full assignment-submission flow so students can submit work and later see the teacher's score and feedback.

**Tech explored:** AI chatbot data-awareness (Ollama), Risk Warning logic, attendance UI redesign, assignment submission round-trip, role-aware global search.

> *(Diagrams: updated ERD v2, BPMN — Assignment Submission & Grading. To be edited and embedded later.)*

---

## Week 8 — 2026-05-25

This week was about testing, polish, and tying everything together. I went through every student page end-to-end with the team — login, dashboard, course browsing, registration, timetable, materials, assignment submission, attendance, grades, and the AI chatbot — making sure each one talked to the backend correctly and respected the rules on the teacher and academic-staff sides. I also polished the dark mode across all student pages, cleaned up duplicate timetable entries in the dashboard UI, and added small validation and UX fixes across the module. By the end of the week the Student Academic Services module was stable and ready for review.

**Tech explored:** End-to-end testing, dark mode polish, UI-level data deduplication, cross-role integration testing (student / teacher / academic staff).

---

## Diagrams Index

These were prepared / updated during the weeks listed — to be embedded as images later.

| Diagram | Description | Prepared / Updated |
|---|---|---|
| ERD v1 | Initial entity-relationship diagram covering students, enrollments, courses, offerings, registrations, grades, attendance, sessions, materials | Week 4 |
| ERD v2 | Updated ERD with `is_elective`, refined FK relationships, finalized session/timetable linkage | Week 7 |
| BPMN — Student Registration Flow | Subject selection → academic-staff approval → final registration | Week 4 |
| BPMN — Assignment Submission & Grading | Student submits → teacher reviews → grade published → student notified | Week 7 |
| Use Case Diagram — Student Role | Student actor mapped against all student nav items | (to add) |
| Sequence Diagram — Course Registration | Frontend → `/api/student/course-selections` → staff approval → `registrations` table | (to add) |
