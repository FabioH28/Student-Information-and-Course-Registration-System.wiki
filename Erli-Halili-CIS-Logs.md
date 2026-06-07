# Personal Log — Erli Halilaj

**Handling:** Finance and Student Services — student finance workflows, invoices, payments, financial holds, and finance support services

---

# Final Logical Flow Summary

**Week 10:** Final integration testing, finance/student services finalization, documentation review, bug fixing, presentation preparation, and final project presentation on 8 June.  
**Week 9:** Student finance account review, finance support workflow validation, invoice/payment/hold integration, and final UI improvements.  
**Week 8:** Payment processing improvements, invoice balance updates, financial hold review, and finance support request testing.  
**Week 7:** Invoice management, student balance tracking, finance dashboard data, and finance staff workflow improvements.  
**Week 6:** Student finance page improvements, finance staff dashboard expansion, validation rules, and dialog refinements.  
**Week 5:** Finance workflow testing, payment validation, REST API testing, database consistency, and frontend debugging.  
**Week 4:** ERD, BPMN, finance workflow design, database relationship planning, and system integration analysis.  
**Week 3:** Frontend pages, student finance page, finance staff dashboard, invoice/payment dialogs, holds, and support interfaces.  
**Week 2:** Finance workflow planning, REST API structure, frontend-backend integration, and role-based finance access planning.  
**Week 1:** Project idea selection, scope definition, responsibility division, and Finance and Student Services module identification.

---

## Week 10 — 2026-06-08

This week was focused on final integration testing, bug fixing, documentation review, project finalization, and the final project presentation. I reviewed the complete Finance and Student Services module, including the student finance page, finance staff dashboard, invoices, payments, financial holds, student balances, and finance support services.

A major focus this week was checking that the finance workflows worked correctly with the rest of the CIS platform. I verified that invoices were connected to students, payments updated balances correctly, financial holds reflected the correct student account status, and support requests were handled consistently through the finance-related pages.

I also reviewed frontend validation, dialog interactions, API responses, database consistency, empty states, and error messages. Final corrections were made so that the module was stable, clear, and ready to demonstrate. I also helped prepare the Finance and Student Services part for the final presentation by reviewing the main workflows, checking the documentation, and preparing the explanation for the implemented features. The project was finalized and presented on 8 June.

**Documentation/Diagrams worked on:** Final Finance and Student Services Documentation, Testing Report, Test Case Table, Bug Fixing Notes, Implementation Summary, Design Patterns, Meeting Reports, Final Personal Log, Presentation Notes.

**Tech explored:** Full integration testing, REST API validation, payment workflow validation, invoice and hold consistency checks, frontend validation, UI debugging, final documentation review, final presentation preparation.

---

## Week 9 — 2026-06-01

This week I focused on student finance account review and final improvements across the finance-related workflows. I reviewed how students and finance staff can see invoice records, payment history, active financial holds, support requests, and outstanding balances. The goal was to make the student finance information clear, accurate, and easy to understand.

I also tested how invoice, payment, and hold data worked together. When a payment was recorded, the related invoice balance needed to update correctly. When a financial hold was applied or resolved, the student account status needed to reflect that change properly. I also reviewed support request handling to make sure student finance issues could be tracked clearly.

By the end of the week, I improved small UI details, validation messages, and finance workflow behavior. This helped prepare the Finance and Student Services module for final testing and presentation.

**Documentation/Diagrams worked on:** Activity Diagram — View Student Finance Account, Activity Diagram — Handle Finance Support Request, Sequence Diagram — Load Student Balance, Object Diagram — Student with Invoices, Payments, and Holds, finance workflow validation notes.

**Tech explored:** Student finance account review, support request workflow testing, invoice/payment/hold integration, balance calculation checking, UI validation.

---

## Week 8 — 2026-05-25

This week I focused on improving payment processing, financial hold handling, and finance support request testing. I reviewed how payments are recorded against invoices, how payment amounts affect the remaining balance, and how payment status changes when an invoice becomes partially paid or fully paid.

I also worked on testing financial hold workflows. Financial holds needed to be connected to student accounts and should clearly show whether a student has an active restriction. I reviewed hold creation, hold visibility, and hold resolution behavior. In addition, I tested finance support request dialogs to make sure students could submit issues and finance staff could review them.

These improvements helped make the finance workflow more complete and connected between student-side and staff-side pages.

**Documentation/Diagrams worked on:** Activity Diagram — Record Payment, Activity Diagram — Apply Financial Hold, Activity Diagram — Resolve Financial Hold, Sequence Diagram — Payment Processing, Sequence Diagram — Hold Resolution, support request notes.

**Tech explored:** Payment processing, invoice balance updates, financial hold workflow, support request testing, React dialog validation, API integration testing.

---

## Week 7 — 2026-05-18

This week I focused on invoice management, balance tracking, and finance dashboard improvements. I reviewed how invoices are created, displayed, filtered, and connected to student records. I also checked how invoice statuses such as pending, partial, paid, and overdue should be displayed inside the finance workflow.

I also improved the way student balances are shown. The balance needed to reflect invoice totals, recorded payments, and remaining unpaid amounts. I reviewed dashboard data so finance staff could quickly see important information such as total invoices, paid amounts, unpaid balances, and active financial issues.

This work helped make the finance staff workflow more realistic and easier to use during daily finance operations.

**Documentation/Diagrams worked on:** Activity Diagram — Create Invoice, Sequence Diagram — Load Finance Dashboard, State Diagram — Invoice Status, Object Diagram — Invoice with Student Balance, dashboard workflow notes.

**Tech explored:** Invoice management, balance tracking, dashboard data review, invoice status logic, finance staff workflow improvements.

---

## Week 6 — 2026-05-11

This week I focused on improving the student finance page and finance staff dashboard. I reviewed the student-side view so students could understand their invoices, payments, balances, and possible financial holds. The goal was to make financial information clear and organized inside the student portal.

I also expanded the finance staff dashboard with more useful summary information. This included invoice totals, payment summaries, outstanding balances, and financial hold indicators. I worked on validation rules and dialog refinements so that invoice creation, payment recording, and hold management were easier to use.

Together with the team, I reviewed how finance data should appear on both student and staff sides so the same records stayed consistent across the system.

**Documentation/Diagrams worked on:** Component Diagram — Student Finance Page, Component Diagram — Finance Staff Dashboard, Activity Diagram — View Finance Dashboard, validation notes, dialog improvement notes.

**Tech explored:** Student finance UI, finance dashboard expansion, validation rules, dialog refinement, shared finance data consistency.

---

## Week 5 — 2026-05-04

This week I focused on testing and improving the Finance and Student Services module. I reviewed invoice creation, payment processing, financial hold workflows, and support request handling to ensure proper integration between frontend and backend services.

I also improved finance dashboards, validation flows, and dialog interactions related to invoices and payments. Together with the team, we reviewed API integrations, database consistency, finance workflows, and final testing before preparing the system for demonstration and release.

**Documentation/Diagrams worked on:** Finance workflow testing notes, invoice validation notes, payment validation notes, support request testing notes, API integration notes.

**Tech explored:** Finance workflow testing, payment validation, REST API testing, financial data consistency, frontend debugging.

---

## Week 4 — 2026-04-27

This week was focused mainly on analysis and workflow planning for the finance-related modules of the Student Information and Course Registration System. I participated in discussions regarding financial processes, invoice management, payment tracking, student financial holds, and support request workflows.

Together with the team, we worked on ERD diagrams, BPMN workflows, database structure planning, and integration between finance modules and the rest of the system. I also contributed to defining relationships between invoices, payments, students, holds, and finance staff operations.

**Documentation/Diagrams worked on:** ERD group contribution notes, BPMN finance workflow notes, database relationship notes, finance process notes, system integration notes.

**Tech explored:** ERD modelling, BPMN workflow design, finance system analysis, database relationship planning, workflow integration.

---

## Week 3 — 2026-04-20

This week I focused on building the frontend pages and dialogs for the Finance and Student Services module. I implemented the student finance page, finance staff dashboard, invoice dialogs, payment dialogs, financial hold management, and finance support request interfaces.

I also worked on improving shared layouts and keeping the finance workflows simple and reusable across different modules. The goal was to align the frontend structure with backend APIs and financial database requirements.

**Documentation/Diagrams worked on:** Finance frontend structure notes, student finance page notes, finance dashboard notes, invoice/payment dialog notes, financial hold interface notes.

**Tech explored:** React finance dashboards, reusable UI components, financial workflow interfaces, dialog management, frontend optimization.

---

## Week 2 — 2026-03-30

This week I focused on organizing the structure of the Finance and Student Services module while reviewing how finance workflows would function inside the system. I worked on planning features related to invoices, payments, financial holds, balance tracking, and finance support requests.

Together with the team, we discussed frontend-backend communication, API structures, role-based workflows, and how finance-related pages would interact with the database and other system modules. The week was mainly dedicated to preparing a stable finance workflow structure before starting implementation.

**Documentation/Diagrams worked on:** Finance workflow notes, finance module structure notes, API planning notes, role-based access notes, database interaction notes.

**Tech explored:** Finance workflow planning, REST API structure, frontend-backend integration planning, financial system architecture, role-based access planning.

---

## Week 1 — 2026-03-23

This week the team held the first project meetings and discussed several ideas before deciding to develop a Student Information and Course Registration System. After discussing the project scope with the professor, responsibilities were divided among team members.

My assigned area became Finance and Student Services, including finance dashboards, invoice management, payments, financial holds, and student support services. I also contributed to early functional requirement discussions and helped define finance-related workflows and user roles inside the university management system.

**Documentation/Diagrams worked on:** Functional Requirements notes, Finance and Student Services Scope, finance workflow notes, user role notes, project planning notes.

**Tech explored:** Requirements analysis, university finance workflows, full-stack project planning, finance system organization.
