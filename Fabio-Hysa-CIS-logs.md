# Weekly Progress Log — Student Academic Services

Personal weekly log for the Student Academic Services module of the CIS (Campus Information System), covering the student dashboard, course registration, timetable, grades, attendance, materials, assignment submissions, and AI chatbot.

---

# Final Logical Flow Summary

**Week 10:** Final integration testing, student module finalization, documentation review, bug fixing, presentation preparation, and final project presentation on 8 June.  
**Week 9:** Grades, attendance, materials, assignment feedback, AI chatbot validation, and final student workflow improvements.  
**Week 8:** End-to-end testing, dark mode polish, timetable cleanup, cross-role integration testing, and review readiness.  
**Week 7:** Academic content pages, Attendance redesign, Risk Warning logic, AI chatbot data-awareness, TopBar search, and assignment submission flow.  
**Week 6:** Student dashboard improvements, Course Registration flow, Available Subjects, Selected Subjects, semester windows, deadlines, and approval routing.  
**Week 5:** Student workflow testing, API response handling, chatbot validation, registration validation, and UI fixes.  
**Week 4:** ERD, BPMN, database relationship planning, student registration workflow analysis, and academic system design.  
**Week 3:** Main student frontend pages, reusable layouts, API integration, and AI chatbot interface setup.  
**Week 2:** Student workflow planning, frontend-backend integration, RBAC planning, and module architecture design.  
**Week 1:** Project idea selection, scope definition, responsibility division, and Student Academic Services module identification.

---

## Week 10 — 2026-06-08

This week was focused on final integration testing, bug fixing, documentation review, project finalization, and the final project presentation. I reviewed the complete Student Academic Services module, including the Student Dashboard, Course Catalog, Course Registration, Selected Subjects, Timetable, Course Detail page, Materials, Assignments, Attendance, Grades, Risk Warning, Profile, and AI Chatbot.

A major focus this week was checking that the student module worked correctly with the teacher and academic staff modules. I verified that course registration requests were displayed correctly after approval, assigned courses appeared properly for students, materials and assignments were visible in the correct course context, attendance records matched teacher input, and grades were displayed according to the final grade calculation rules.

I also reviewed the AI chatbot behavior to make sure it answered student-related questions using the correct academic data, such as enrolled courses, grades, attendance, timetable, and registration status. Final UI checks were completed across light mode and dark mode, and smaller issues related to layout, validation messages, empty states, duplicate data, and navigation were corrected before presentation.

During the finalization phase, I helped prepare the Student Academic Services part for the project presentation. This included reviewing the main student workflows, preparing the explanation for the module, checking the diagrams and documentation, and making sure the module could be clearly demonstrated. The project was finalized and presented on 8 June.

**Documentation/Diagrams worked on:** Final Student Module Documentation, Student Workflow Summary, Testing Report, Test Case Table, Bug Fixing Notes, Implementation Summary, Design Patterns, Presentation Notes, final review of ERD/BPMN connections, final student module screenshots.

**Tech explored:** Full integration testing, student workflow validation, RBAC validation, API response checking, UI validation, React Query cache validation, AI chatbot validation, final documentation review, final presentation preparation.

---

## Week 9 — 2026-06-01

This week I focused on improving the final academic pages of the Student Academic Services module, especially Grades, Attendance, Materials, Assignments, and the AI Chatbot. I reviewed how students view their academic progress, including midterm, project, quiz, final exam, total score, final grade, and pass/fail status. The goal was to make the grades page clear and consistent with the grading model used by the system.

I also reviewed the Attendance page to make sure students could understand their attendance records by course, date, and status. The page needed to show attendance information clearly, including present, absent, late, and excused records where applicable. I also checked that future attendance records were not shown as completed before the teacher had marked them.

For the Materials and Assignments sections, I checked that students could access uploaded materials, view weekly course content, submit assignments, and later see teacher feedback and scores. I also tested the AI chatbot with student-specific questions to make sure it could provide helpful answers about courses, grades, attendance, timetable, and registration status without showing information that belongs to other users.

**Documentation/Diagrams worked on:** Activity Diagram — View Grades, Activity Diagram — View Attendance, Activity Diagram — Access Course Materials, Activity Diagram — Submit Assignment, Sequence Diagram — Load Student Grades, Sequence Diagram — Load Attendance Records, AI Chatbot workflow notes, final academic workflow notes.

**Tech explored:** Grades API validation, attendance data validation, materials access logic, assignment submission testing, teacher feedback display, AI chatbot data-awareness, student-specific access validation.

---

## Week 8 — 2026-05-25

This week was about testing, polish, and tying everything together. I went through every student page end-to-end with the team — login, dashboard, course browsing, registration, timetable, materials, assignment submission, attendance, grades, and the AI chatbot — making sure each one talked to the backend correctly and respected the rules on the teacher and academic-staff sides.

I also polished the dark mode across all student pages, cleaned up duplicate timetable entries in the dashboard UI, and added small validation and UX fixes across the module. By the end of the week, the Student Academic Services module was stable and ready for review.

**Documentation/Diagrams worked on:** Final student workflow review notes, testing notes, UI polish notes, cross-role integration notes, student module review summary.

**Tech explored:** End-to-end testing, dark mode polish, UI-level data deduplication, cross-role integration testing between student, teacher, and academic staff modules.

---

## Week 7 — 2026-05-18

This week I focused on the academic content pages and a broader logic overhaul of the student side. I improved the Attendance page with summary cards and a color-coded table, removed the older Recommendations page, and rebuilt the Risk Warning page so it combines attendance risk and grades below the pass mark.

I also made the AI chatbot data-aware so it can answer questions about the student's own courses, grades, and attendance, and reworked the TopBar search into a role-aware page jumper. The Course Detail page also received the full assignment-submission flow so students can submit work and later see the teacher's score and feedback.

**Documentation/Diagrams worked on:** Updated ERD v2, BPMN — Assignment Submission and Grading, Attendance workflow notes, Risk Warning logic notes, AI chatbot interaction notes.

**Tech explored:** AI chatbot data-awareness with Ollama, Risk Warning logic, attendance UI redesign, assignment submission round-trip, role-aware global search.

---

## Week 6 — 2026-05-11

This week I focused on expanding the student experience and making the dashboard feel more complete. I worked on improving the Course Registration flow so that students could browse available subjects, request enrollment, and have those requests routed through academic staff for approval.

I also worked on the Available Subjects and Selected Subjects pages, making sure they correctly reflected each student's program, year, and faculty. Together with the team, we discussed how electives should behave differently from required subjects and refined the rules around semester windows and registration deadlines.

**Documentation/Diagrams worked on:** Course Registration workflow notes, Available Subjects notes, Selected Subjects notes, registration approval flow notes, semester window and deadline notes.

**Tech explored:** Course registration workflow, elective vs. required subject rules, semester window handling, approval routing.

---

## Week 5 — 2026-05-04

This week I focused on testing and improving the Student Academic Services module. I reviewed student workflows related to course browsing, registration, timetable generation, grade viewing, and AI chatbot interactions to ensure proper frontend-backend integration.

I also fixed smaller UI and validation issues across the student dashboard and improved API response handling for registration and chatbot features. Together with the team, we reviewed system workflows, documentation, and API stability before continuing with the next development stages.

**Documentation/Diagrams worked on:** Student workflow testing notes, registration validation notes, chatbot workflow validation notes, API stability notes, UI bug fixing notes.

**Tech explored:** Student API testing, AI chatbot workflow validation, frontend form handling, workflow debugging.

---

## Week 4 — 2026-04-27

This week was focused more on analysis and system design. I participated in requirements gathering sessions and discussions regarding student workflows and academic processes inside the platform. Together with the team, we worked on the ERD, BPMN diagrams, and database structure for students, enrollments, courses, offerings, grades, attendance records, and AI chatbot sessions.

I also helped review how student registration and academic workflows would interact with the rest of the system. This design work helped connect the student module with teacher, academic staff, and backend database processes.

**Documentation/Diagrams worked on:** ERD v1, BPMN — Student Registration Flow, database relationship notes, student workflow notes, academic process notes.

**Tech explored:** ERD modelling, BPMN workflow design, database relationship planning, academic system analysis.

---

## Week 3 — 2026-04-20

This week I focused on building the main frontend pages for Student Academic Services. I completed the initial structure for the student dashboard, profile, course catalog, registration, timetable, grades, and AI chatbot pages.

I also connected several student pages with backend APIs and worked on creating reusable layouts and simple navigation between modules. The main goal was improving the overall student experience and organizing academic information clearly inside the dashboard.

**Documentation/Diagrams worked on:** Student frontend page structure notes, dashboard layout notes, course catalog notes, registration page notes, AI chatbot interface notes.

**Tech explored:** React dashboard layouts, reusable UI components, API integration, AI chatbot interfaces.

---

## Week 2 — 2026-03-30

This week I focused on organizing the structure of the Student Academic Services module and reviewing how student workflows would function inside the system. I worked on planning features related to course browsing, registrations, timetable management, grade tracking, and AI chatbot support.

Together with the team, we also discussed frontend-backend communication, API structures, and role-based access requirements for student pages and workflows. This helped define how the student module would connect with the rest of the CIS platform.

**Documentation/Diagrams worked on:** Student workflow notes, student module structure notes, frontend-backend communication notes, API planning notes, RBAC notes.

**Tech explored:** Student workflow planning, frontend-backend integration planning, RBAC structure, module architecture design.

---

## Week 1 — 2026-03-23

This week the team held the first project meetings and discussed several ideas before deciding to develop a Student Information and Course Registration System. After discussing the project concept with the professor, responsibilities were divided between members.

My assigned area became Student Academic Services, including student dashboards, course registration, timetable management, grades, and AI chatbot functionality. I also contributed to early functional requirements discussions and helped define student-related workflows and user interactions inside the platform.

**Documentation/Diagrams worked on:** Functional Requirements notes, Student Module Scope, student workflow notes, early user interaction notes, project planning notes.

**Tech explored:** Requirements analysis, student system workflows, full-stack project planning.
