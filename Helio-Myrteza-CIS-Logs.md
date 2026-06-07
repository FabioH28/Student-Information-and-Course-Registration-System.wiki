# Personal Log — Helio Myrteza

**Handling:** Finance Staff Services — invoices, payments, student balances, account holds, dashboard reporting, and faculty-scoped finance access

> 

---
# Final Logical Flow Summary

**Week 10:** Student Account Review, full integration testing, RBAC/faculty scope validation, bug fixing, final documentation, project finalization, and final presentation on 8 June.  
**Week 9:** Account Holds, hold state modelling, and holds diagrams.  
**Week 8:** Payment Management, invoice balance updates, and payment diagrams.  
**Week 7:** Invoice Management, invoice status modelling, and invoice diagrams.  
**Week 6:** Finance Dashboard, metrics, and dashboard data flow diagrams.  
**Week 5:** Authentication testing, protected routes, and login/dashboard diagrams.  
**Week 4:** ERD, BPMN, DFD group design, and finance-related contribution.  
**Week 3:** Frontend base pages and class/object/component diagrams.  
**Week 2:** User scenarios, use cases, login/access/RBAC/faculty scope diagrams.  
**Week 1:** Functional requirements, finance module scope, and identification of all main sections.

## Week 10 — 2026-06-08

This week was focused on the Finance Students section, student account review, final integration testing, RBAC validation, bug fixing, final documentation review, project finalization, and the final project presentation. In the Finance Students section, finance staff can review students, check invoice records, view payment history, view active holds, and understand the student’s outstanding balance. I worked on student filtering, account summaries, invoice status display, and links between student records and finance records.

I also reviewed how finance staff access should be limited by faculty scope. Finance staff should only manage students whose program belongs to a department inside their assigned faculty scope, while System Admin can access finance records across all faculties. Since student accounts are strongly connected with invoices, payments, and holds, I documented these sections together.

During the final testing phase, I tested Finance Dashboard, Finance Invoices, Finance Payments, Finance Holds, Finance Students, and Finance Profile. I checked whether each section was correctly connected with backend APIs and whether the displayed data matched the logged-in user’s role and finance faculty scope. A major focus was making sure that finance staff could access only students, invoices, payments, and holds inside their assigned faculty scope.

I also reviewed error handling, API responses, form validation, React Query cache updates, UI consistency, design patterns, and final documentation. Final corrections were made so that the written report matched the real frontend sections and the final implemented workflows. The project was finalized and presented on 8 June.

**Documentation/Diagrams worked on:** Activity Diagram — View Student Account, Sequence Diagram — Load Student Finance Account, Object Diagram — Student with Invoices, Payments, and Holds, Component Diagram — Finance Students Components, Communication Diagram — Student Account API Flow, DFD subsection — Student Account Summary Data Flow, Updated Use Case Diagram with RBAC and Faculty Scope, Sequence Diagram — Protected Finance API Access, Communication Diagram — Full Finance Module Request Flow, Component Diagram — Full Finance Module, updated Class Diagram, updated Object Diagrams, Testing Report, Test Case Table, Bug Fixing Notes, Design Patterns, Implementation Summary, Meeting Reports, Final Personal Log, Presentation Notes.

**Design Patterns included:** Component-Based Pattern, Service Layer Pattern, Repository/Data Access Pattern, DTO Pattern, Factory-style Creation Pattern, Facade Pattern, RBAC Pattern, Strategy-like Faculty Scope Pattern, State Management/Observer-like Pattern with React Query.

**Tech explored:** Student finance filtering, faculty-scope validation, account summary logic, invoice/payment/hold integration, REST API testing, RBAC validation, finance faculty scope validation, integration testing, React Query cache invalidation, UI validation, design pattern documentation, final documentation review, final presentation preparation.

---

## Week 9 — 2026-06-01

This week I focused on Account Holds Management. I worked on hold creation, active hold listing, hold effects, hold reasons, and resolving holds. The holds page needed to support active and resolved states while keeping each hold connected to a student and optionally to a specific invoice.

I also reviewed the behavior for placing and resolving account holds. Active holds may block or restrict student actions such as registration depending on the selected effect. When a hold is resolved, the system marks it inactive and stores the resolver and resolution timestamp. Since holds have important state transitions and validation rules, I also expanded the documentation for the hold workflow.

**Documentation/Diagrams worked on:** Activity Diagram — Place Account Hold, Activity Diagram — Resolve Account Hold, State Diagram — Hold Status, Sequence Diagram — Resolve Hold, Communication Diagram — Holds API Flow, DFD subsection — Holds Data Flow, Object Diagram — Student with Active Hold, hold validation rules.

**Tech explored:** Holds API, React Query mutations, form state handling, hold validation, state and data flow diagrams.

---

## Week 8 — 2026-05-25

This week I focused on the Finance Payments page and payment recording workflow. I worked on listing payments, selecting an unpaid or partially paid invoice, entering payment amount, payment method, and reference number, and saving the payment record. I also reviewed how payment data should update the related invoice balance.

The payment section needed to stay connected with invoices because every recorded payment affects the invoice amount_paid and status. I reviewed the behavior where an invoice becomes partially paid if the payment does not cover the full balance, and paid if the total amount paid covers the invoice amount. This helped make the payment workflow clearer and easier to document.

**Documentation/Diagrams worked on:** Activity Diagram — Record Payment, Sequence Diagram — Record Payment, State Diagram — Invoice Payment State, Object Diagram — Invoice with Payment, Communication Diagram — Payment API Flow, DFD subsection — Payment Data Flow.

**Tech explored:** Payment workflow implementation, form validation, invoice balance update logic, React Query mutations, payment API integration.

---

## Week 7 — 2026-05-18

This week I focused on the Finance Invoices page. The invoice section was important because it connects student billing with semester information, payment status, and finance staff access control. I improved the page structure, invoice list loading, filters, search behavior, and the invoice creation form.

I also worked on the invoice workflow, including selecting a student, selecting a semester, entering invoice description, amount, and due date, and saving the invoice with an initial pending status. I reviewed invoice status behavior such as pending, partial, paid, and overdue. This made the invoice section more connected to the actual finance process instead of behaving like a static list.

**Documentation/Diagrams worked on:** Activity Diagram — Issue Invoice, Sequence Diagram — Create Invoice, State Diagram — Invoice Status, Communication Diagram — Invoice API Flow, DFD subsection — Invoice Data Flow, Object Diagram — Student with Invoice.

**Tech explored:** React forms, invoice API integration, status modelling, validation rules, finance staff scope filtering.

---

## Week 6 — 2026-05-11

This week I focused on improving the Finance Dashboard and the main finance overview. For the Finance Dashboard, I worked on dashboard cards, finance summaries, invoice totals, payment totals, outstanding balances, overdue information, and active hold counts. The dashboard needed to show meaningful finance information instead of static or hardcoded data.

I also reviewed how dashboard metrics should be calculated from invoices, payments, and holds. The dashboard needed to support finance staff decision-making by showing unpaid invoices, payment activity, and account restrictions. This helped make the finance overview more realistic and connected to the database.

**Documentation/Diagrams worked on:** Activity Diagram — Finance Dashboard Loading, Sequence Diagram — Fetch Dashboard Data, Component Diagram — Dashboard Components, State Diagram — Dashboard UI States, DFD subsection — Finance Dashboard Data Flow.

**Tech explored:** React Query, dashboard components, finance metrics, invoice/payment aggregation, UI state handling.

---

## Week 5 — 2026-05-04

This week I focused on testing and improving authentication and finance access behavior. I reviewed login workflows, protected routes, token handling, finance staff dashboard access, and role-based access validation to ensure that only authorized users could access finance pages. I also reviewed how System Admin access differs from Finance Staff access, especially where faculty restrictions are applied.

Together with the team, we reviewed API connections, system workflows, and documentation before continuing with the remaining finance features. I also prepared notes for the login and dashboard sequence flow, showing how finance staff log in, how the system validates their role, and how dashboard data is loaded according to the user’s access scope.

**Documentation/Diagrams worked on:** Sequence Diagram — Login and Finance Dashboard Loading, Communication Diagram — Frontend/API/Database Interaction, Activity Diagram — Dashboard Access, State Diagram — Authentication State, initial testing notes, API connection notes.

**Tech explored:** REST API testing, JWT token handling, RBAC validation, frontend form handling, workflow debugging, sequence and communication diagram planning.

---

## Week 4 — 2026-04-27

This week was focused more on analysis and system design. I participated in requirements gathering sessions and discussions about the university workflows that the system needed to support. Together with the team, we worked on the ERD, BPMN diagrams, DFD, and database structure for modules such as users, students, programs, faculties, semesters, invoices, payments, holds, and finance faculty scopes.

My contribution in the ERD and DFD work was focused on the Finance Staff Services part, especially the relationships between students, invoices, payments, account holds, semesters, users, faculties, departments, programs, and finance staff scope records. I also reviewed how these relationships would later support frontend pages and backend API responses for the finance module.

**Documentation/Diagrams worked on:** ERD group contribution notes, BPMN group contribution notes, DFD Level 0, DFD Level 1 — Finance Staff Services, updated Class Diagram, database relationship notes.

**Tech explored:** ERD modelling, BPMN workflow design, DFD modelling, database relationship planning, finance system analysis.

---

## Week 3 — 2026-04-20

This week I focused on building the main frontend base pages for the Finance Staff Services module. I worked on the initial structure for Finance Dashboard, Finance Invoices, Finance Payments, Finance Holds, Finance Students, and Finance Profile. The goal was to create a clean navigation flow and keep the finance module easy to use for finance staff.

I also started organizing the finance pages around common actions such as viewing invoices, filtering records, creating invoices, recording payments, and managing holds. I worked with reusable React components such as dashboard cards, tables, forms, filters, page headers, status badges, and action buttons. At the same time, I prepared early structural documentation to show how frontend pages and main finance entities would connect.

**Documentation/Diagrams worked on:** Class Diagram draft, Object Diagram draft — Finance Staff with Student, Invoice, Payment, and Hold, Component Diagram — Frontend Finance Pages, reusable component notes.

**Tech explored:** React dashboard layouts, reusable UI components, protected routes, finance workflow interfaces, class and component diagram planning.

---

## Week 2 — 2026-03-30

This week I focused on organizing the structure of the Finance Staff Services module and reviewing how finance workflows would function inside the system. I worked on planning features related to finance staff login, dashboard access, invoice creation, invoice listing, payment recording, account hold creation, hold resolution, and student finance account review. Together with the team, we also discussed frontend-backend communication, role-based access control, and how finance pages should interact with the database and APIs.

I also worked on finance-related user scenarios and use cases. These included scenarios such as a finance staff member opening the finance dashboard, issuing an invoice to a student, recording a payment, placing an account hold, resolving an account hold, and reviewing student balances. This week helped connect the functional requirements with real user actions inside the system.

**Documentation/Diagrams worked on:** Use Case Diagram for Finance Staff Services, Activity Diagram — Login, Activity Diagram — Finance Access Flow, User Scenarios, RBAC notes, Faculty Scope notes.

**Tech explored:** Finance workflow planning, RBAC structure, faculty-scoped access, frontend-backend integration planning, use case modelling.

---

## Week 1 — 2026-03-23

This week the team held the first project meetings and discussed several ideas before deciding to develop a Student Information and Course Registration System. After discussing the concept with the professor, we finalized the project scope and divided responsibilities between members. My assigned area became Finance Staff Services, including invoice management, payment tracking, student account review, account holds, and finance dashboard support.

I also contributed to the early functional requirements discussions and helped define the finance-related user roles of the system. For my part, I started identifying the main sections that would belong to the Finance module, including Finance Dashboard, Invoices, Payments, Holds, Students, and Finance Profile. This helped create a clear starting point for the module before moving into detailed workflows and implementation.

**Documentation/Diagrams worked on:** User Analysis draft, Functional Requirements notes, User Roles, Initial Actor List, Finance Module Scope.

**Tech explored:** Requirements analysis, university finance workflows, role-based access planning, full-stack project planning.

---


