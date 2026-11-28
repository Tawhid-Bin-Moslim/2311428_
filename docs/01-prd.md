# Product Requirements Document (PRD) — ApartmentCare
 
| Field | Value |
|---|---|
| Product | ApartmentCare — Apartment Building Management System |
| Version | MVP + Beta |
| Releases | MVP — Mid-term, Beta — Final |
| Status | Updated to match the final project report |
| Related docs | [Software Requirements Specification (SRS)](02-srs.md), [Technical Design Document (TDD)](03-tdd.md) |
 
This document covers **both releases**. Every goal, feature, and user story has a **Release** column, and every Beta item also has a **Delivery status** so the PRD agrees with what the final report says was actually built.
 
**Documents in this set**
 
| Short form | Full form | Purpose | File |
|---|---|---|---|
| PRD | Product Requirements Document | What we build and why (this document) | [01-prd.md](01-prd.md) |
| SRS | Software Requirements Specification | Exact requirements, permissions, and acceptance criteria | [02-srs.md](02-srs.md) |
| TDD | Technical Design Document | How we build it: architecture, data model, and API | [03-tdd.md](03-tdd.md) |
 
## 0. Release plan
 
| Release | When | Focus |
|---|---|---|
| **MVP** | Mid-term | Core apartment operations: maintenance-request CRUD, building announcements, database, and REST API running locally |
| **Beta** | Final | JWT authentication, role-based access control (RBAC) for Admin, Building Manager and Resident, building-level data isolation, flats and occupancy management, maintenance workflow, Admin dashboard, security hardening, and deployment |
 
```mermaid
flowchart LR
    subgraph MVP["MVP — Mid-term"]
        M1[M1 Docs] --> M2[M2 Data layer] --> M3[M3 Core REST APIs] --> M4[M4 Frontend integration] --> M5[M5 Mid demo]
    end
    subgraph Beta["Beta — Final"]
        B1[B1 Authentication] --> B2[B2 RBAC and isolation] --> B3[B3 Role workflows] --> B4[B4 Admin dashboard] --> B5[B5 Security and tests] --> B6[B6 Deployment and final demo]
    end
    M5 --> B1
```
 
## 1. Purpose
 
ApartmentCare is a web application for coordinating routine operations of apartment buildings. It was developed in two steps:
 
1. **MVP (mid-term):** a small, working application with REST APIs for maintenance-request CRUD and building announcements, backed by a database and usable through a React + TypeScript frontend.
2. **Beta (final):** the MVP extended into a multi-role system with user accounts, JWT sessions, RBAC, building-level data isolation, flats and occupancy management, a maintenance workflow, an Admin dashboard, and deployment.
The project prioritizes a complete and understandable application over a large set of unfinished features.
 
## 2. Problem statement
 
In many apartment buildings, residents report problems by phone, in chat groups or in person, and the building manager keeps flat, tenant and owner details in registers or spreadsheets. Requests get lost, nobody can see whether a problem is being handled, notices such as water or electricity interruptions are buried in messaging groups, and private details of residents are often visible to people who do not need them.
 
ApartmentCare brings these tasks into one web application. Each type of user sees only what their role allows, maintenance work is tracked from request to completion, and private information is protected by backend-enforced authentication and authorization.
 
## 3. Goals
 
| ID | Goal | Release | Status |
|---|---|---|---|
| G-1 | Provide REST APIs to create, view, update, and delete maintenance requests using consistent conventions. | MVP | Done |
| G-2 | Store maintenance requests and announcements in a database so data persists across application restarts. | MVP | Done |
| G-3 | Provide building-announcement management through REST APIs. | MVP | Done |
| G-4 | Provide API documentation through FastAPI's OpenAPI/Swagger interface. | MVP | Done |
| G-5 | Provide a React + TypeScript frontend connected to the FastAPI backend. | MVP | Done |
| G-6 | Give users authenticated accounts with secure password storage and short-lived, revocable sessions. | Beta | Done |
| G-7 | Enforce roles, building-level isolation and resource ownership on the backend, so no resident reads another resident's data and no manager reaches another building. | Beta | Done |
| G-8 | Let Building Managers run their building: residents, flats and occupancy, maintenance requests and announcements. | Beta | Done |
| G-9 | Let Admins register buildings, create Manager accounts, and manage users and roles at system level. | Beta | Partial |
| G-10 | Protect user information with secure configuration (secrets outside source control, hashed passwords, input validation, restricted CORS). | Beta | Partial — secrets-in-repository check still to be verified |
| G-11 | Deploy the application for the final demonstration. | Beta | Done — API hosted on Render, frontend on Vercel |
 
## 4. Target users
 
| User | Need | Release |
|---|---|---|
| Resident (owner or tenant) | View their own apartment, submit maintenance requests, track their status, and read building announcements. | MVP/Beta |
| Building Manager | Manage residents, flats and occupancy, maintenance requests and announcements for one assigned building. | MVP/Beta |
| Admin | Register buildings, create Manager accounts, manage users and roles, and activate or deactivate accounts system-wide. | Beta |
| Super Admin | Highest-privilege administrator (extra rights as described in the SRS). | Beta |
| Instructor / reviewer | Try the API through its documentation interface and review the project implementation. | MVP/Beta |
 
In the **MVP**, the application is a controlled local demonstration and does not yet enforce the complete account and permission model. In the **Beta**, authenticated users receive role-appropriate access, and private records are restricted by role, building and ownership.
 
## 5. Scope
 
### In scope — MVP (mid-term)
 
- Create, list, view, update, and delete maintenance requests.
- Track a maintenance request's status (Pending, In Progress, Completed).
- Create, list, update, and delete building announcements.
- Validate inputs and return clear API error responses.
- Store application data in PostgreSQL.
- Provide interactive API documentation through FastAPI.
- Connect the React + TypeScript frontend to the FastAPI REST API.
- Run the application locally for the mid-term demonstration.
### In scope — Beta (final)
 
- **Authentication:** login and logout, Argon2 password hashing, JWT access token (30 minutes), refresh token with rotation, change password for Admin and Manager. Accounts are created by Admin or Manager; there is no public sign-up.
- **RBAC:** Admin, Building Manager, Resident and Super Admin roles, checked on the backend with reusable authorization dependencies.
- **Data isolation:** a Building Manager reaches only the assigned building; a Resident reaches only their own records; a deactivated user is rejected on the next request.
- **Admin dashboard:** user management with search, role management, building-specific resident management, building registration, Manager assignment, account activation and deactivation.
- **Building Manager dashboard:** resident accounts, flats and occupancy (Owner or Tenant, with owner details for tenants), maintenance requests with status and priority filters, announcements, and read-only building information.
- **Resident dashboard:** My Apartment, maintenance requests with status tracking, and announcements.
- **Security:** server-side authorization, input validation, restricted CORS, secrets in environment variables.
- **Deployment:** Vercel (frontend), Render (API), Supabase PostgreSQL (database).
### Out of scope for this semester
 
- Public self-registration.
- Visitor entry/exit records, security-guard, maintenance-staff and committee-member roles. *(Present in the earlier plan; dropped to keep the project focused on a complete three-role system.)*
- Building-expense recording and committee review. *(Dropped for the same reason.)*
- Shared groups with per-member permissions; the building and the role decide access instead.
- Bills, service charges, online payments and payment-gateway integration.
- Smart locks, biometric entry, CCTV integration, or hardware access control.
- Native Android/iOS applications.
- AI, machine learning, chatbots, or predictive analytics.
- Multi-building SaaS billing; one Manager is assigned per building at a time.
- SMS, email, or push notifications.
### Planned but not delivered (listed honestly in the final report)
 
Session list and revoke, profile update, failed-login tracking and lockout, Admin overview statistics, ban with reason and bulk ban (only activate/deactivate exists), content moderation, audit log and security view, and CSV export.
 
## 6. Features and priority (MoSCoW)
 
Priorities are per release: a Beta **Must** is required for the final demonstration, not necessarily for the mid-term.
 
| ID | Feature | Release | Priority | Status |
|---|---|---|---|---|
| F-1 | Create a maintenance request | MVP | Must | Done |
| F-2 | List and view maintenance requests | MVP | Must | Done |
| F-3 | Update a request and its status | MVP | Must | Done |
| F-4 | Delete a maintenance request in the controlled MVP environment | MVP | Should | Done |
| F-5 | Create, list, update, and delete building announcements | MVP | Must | Done |
| F-6 | Input validation and clear error responses | MVP | Must | Done |
| F-7 | PostgreSQL persistence and database schema | MVP | Must | Done |
| F-8 | API documentation and health-check endpoint | MVP | Should | Done |
| F-9 | React + TypeScript pages integrated with the API | MVP | Must | Done |
| F-10 | Login, logout and secure (Argon2) password storage; accounts created by Admin or Manager | Beta | Must | Done |
| F-11 | JWT access token (30 min), refresh-token rotation, logout invalidates the session, change password (Admin and Manager) | Beta | Must | Done |
| F-12 | Admin, Building Manager, Resident (and Super Admin) roles with backend RBAC checks | Beta | Must | Done |
| F-13 | Building-level isolation and resource ownership checks; deactivated users rejected | Beta | Must | Done |
| F-14 | Admin: user management with search, role management, resident management by building | Beta | Must | Done |
| F-15 | Admin: register buildings, create Manager accounts, assign Managers, activate or deactivate | Beta | Must | Done |
| F-16 | Manager: resident accounts, flats and occupancy, owner details for tenants | Beta | Must | Done |
| F-17 | Manager: view, filter, assign and update maintenance requests; Resident tracks own requests | Beta | Must | Done |
| F-18 | Resident dashboard: My Apartment, maintenance requests, announcements | Beta | Must | Done |
| F-19 | Admin overview statistics, user detail with records and sessions | Beta | Should | Not done / Partial |
| F-20 | Session list and revoke, profile update, failed-login tracking and lockout | Beta | Should | Not done |
| F-21 | Ban with reason, bulk actions, audit log, security view, CSV export | Beta | Could | Not done |
| F-22 | Automated tests for core workflows and authorization | Beta | Must | Partial — 28 backend tests (resident lifecycle and access lists); authentication and RBAC rules also tested manually |
| F-23 | Deploy application for final demonstration | Beta | Must | Done — API on Render |
 
## 7. User stories
 
### MVP
 
| ID | Story | Feature |
|---|---|---|
| US-01 | As a resident, I want to submit a maintenance request, so the building manager knows what needs fixing. | F-1 |
| US-02 | As a user, I want to view maintenance requests, so I can check the recorded issues. | F-2 |
| US-03 | As a building manager, I want to update a request's details or status, so the information stays current. | F-3 |
| US-04 | As a building manager, I want to publish a building announcement, so residents learn about important updates. | F-5 |
| US-05 | As a frontend developer, I want consistent API responses and validation errors, so I can handle results clearly in the interface. | F-6 |
| US-06 | As an instructor or reviewer, I want API documentation and a health check, so I can inspect and verify the running backend. | F-8 |
| US-07 | As a resident or building manager, I want a simple web interface connected to the API, so I can use the core features without manually sending API requests. | F-9 |
 
### Beta
 
| ID | Story | Feature |
|---|---|---|
| US-08 | As a user, I want to log in with my role, ID, email and password, so I reach only my own dashboard. | F-10 |
| US-09 | As a user, I want to log out, so nobody can reuse my session on a shared computer. | F-11 |
| US-10 | As a resident, I want to see only my own apartment and maintenance requests, so my information is not exposed to other residents. | F-13, F-18 |
| US-11 | As a resident, I want to track the status of my requests, so I do not have to call the manager. | F-17, F-18 |
| US-12 | As a building manager, I want to create resident accounts and assign them to flats, so every resident can log in. | F-16 |
| US-13 | As a building manager, I want to filter maintenance requests by status and priority and assign and update them, so urgent work is done first. | F-17 |
| US-14 | As a building manager, I want to be blocked from other buildings, so I cannot expose their residents' data. | F-13 |
| US-15 | As an admin, I want to register buildings and create Manager accounts, so each building has someone in charge. | F-15 |
| US-16 | As an admin, I want to search users and change roles, so I can fix a wrongly assigned account. | F-14 |
| US-17 | As an admin, I want to deactivate an account, so a user who left cannot log in again. | F-13, F-15 |
| US-18 | As an authorized user, I want the system to reject actions outside my permissions, so private records and restricted operations remain protected. | F-12, F-13 |
| US-19 | As a project reviewer, I want automated tests for important workflows and access rules, so I can verify that the application behaves as expected. | F-22 |
| US-20 | As an instructor or reviewer, I want the Beta application deployed, so I can test it without setting up the whole project locally. | F-23 |
 
## 8. Success metrics
 
### MVP
 
- Maintenance-request create, read, update, and delete operations work through the REST API.
- Building announcements can be created and retrieved through the API.
- Data persists in PostgreSQL after the application restarts.
- The React + TypeScript frontend can complete the core workflows using the FastAPI backend.
- FastAPI's API documentation displays the available endpoints and request schemas.
### Beta
 
- Each role (Admin, Building Manager, Resident) can perform its permitted actions and is denied restricted actions.
- A resident cannot read or modify another resident's records by changing a record ID.
- A Building Manager cannot read or modify records of another building.
- Only the Building Manager can change a maintenance request's status; a Resident receives 403.
- An access token older than 30 minutes returns 401; a used refresh token is rejected; after logout the session cannot be renewed.
- A deactivated user is rejected on the next request; an Admin cannot change their own role or deactivate another Admin.
- Passwords are not stored or returned in plaintext, and secrets are not committed to GitHub (to be verified before submission).
- Login works end to end on the public Vercel URL for all three roles.
- Core workflows and critical authorization rules have test coverage (28 automated backend tests plus manual security tests).
## 9. Assumptions and constraints
 
- The system supports several buildings, each with one currently assigned Building Manager; a Flat ID is unique within a building, not across the whole system.
- The required stack is React with TypeScript for the frontend and FastAPI with Python for the backend.
- Supabase-hosted PostgreSQL is the database.
- The MVP runs locally; Beta is deployed (frontend on Vercel, API on Render, database on Supabase).
- The roles are Admin, Building Manager and Resident (plus Super Admin). The Resident is the "normal user" of the course assignment.
- Role, building and ownership checks are enforced on the backend; hiding buttons in the frontend is not sufficient.
- Free-tier hosting: the Render API can take several seconds to wake up after idle time.
- The project must remain small enough to complete within the course timeline.
- The project is shared as a domain idea across courses, but each course's team, authorship, and submission rules must still be followed.
## 10. Milestones
 
### MVP — Mid-term
 
| Milestone | Deliverable |
|---|---|
| M1 — Docs | PRD, SRS, and TDD covering both MVP and Beta reviewed |
| M2 — Data layer | PostgreSQL connection and models for maintenance requests and announcements |
| M3 — Core API | REST endpoints with validation and useful error responses |
| M4 — Frontend integration | React + TypeScript pages connected to the API |
| M5 — Mid-term demo | Core workflows run locally and can be demonstrated |
 
### Beta — Final
 
| Milestone | Deliverable | Status |
|---|---|---|
| B1 — Authentication | User accounts, login, Argon2 hashing, JWT access and refresh tokens, logout | Done |
| B2 — RBAC and isolation | Roles, reusable authorization dependencies, building-level and ownership checks | Done |
| B3 — Role workflows | Residents, flats and occupancy, maintenance workflow, announcements, Resident dashboard | Done |
| B4 — Admin dashboard | User and role management, buildings, Managers, account activation | Partial (no statistics, audit log or CSV export) |
| B5 — Security and testing | Validation, authorization tests, configuration review | Partial (lockout and secrets scan outstanding) |
| B6 — Final demo | Application deployed and final documentation updated | Done |
 
## 11. Release dependencies
 
- The Beta builds on the MVP; the core maintenance and announcement API concepts remain, while protected operations gain authentication and authorization.
- The database schema evolved as accounts, buildings, flats, occupancies and refresh tokens were added.
- Frontend role-aware navigation depends on the backend exposing the authenticated user's role, but the backend remains the authority for permissions.
- Admin dashboard extras (statistics, audit log, CSV export, lockout) depend on the stable authentication and RBAC base and are listed as future work in the final report.
- Final API paths and field names are recorded consistently in the SRS and TDD.
 