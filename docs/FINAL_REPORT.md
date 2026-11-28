# ApartmentCare – Apartment Building Management System
 
**Independent University, Bangladesh**
**CSE309 Web Application & Internet – Final Project Submission Report**
 
| | |
|---|---|
| **Name** | Tawhid Bin Moslim |
| **Student ID** | 2311428 |
| **Section** | 5 |
| **Project Title** | ApartmentCare – Apartment Building Management System |
| **Vercel URL** | https://2311428.vercel.app/ |
| **GitHub Repository** | https://github.com/Tawhid-Bin-Moslim/2311428_ |
| **Submitted To** | Sayef Reyadh, Adjunct Lecturer, Department of Computer Science & Engineering, Independent University, Bangladesh |
| **Semester** | Autumn 2026 |
| **Date of Submission** | 28/11/2026 |
 
---
 
## Table of Contents
 
1. [Executive Summary](#1-executive-summary)
2. [Part A. Product Requirements (PRD)](#part-a-product-requirements-prd)
3. [Part B. Software Requirements (SRS)](#part-b-software-requirements-srs)
4. [Part C. Technical Design (TDD)](#part-c-technical-design-tdd)
5. [Part D. Evidence: Screenshots of the Running Application](#part-d-evidence-screenshots-of-the-running-application)
6. [Part E. Project Management and Conclusion](#part-e-project-management-and-conclusion)
7. [Appendix. Test Accounts and Video Demo](#appendix-test-accounts-and-video-demo)
## List of Figures and Screenshots
 
| No. | Caption |
|---|---|
| Figure 1 | Use case diagram with the actors (Resident, Building Manager, Admin) and the use cases UC-01 to UC-06 |
| Figure 2 | System architecture: browser, Vercel frontend, Render API, Supabase database |
| Figure 3 | Folder tree of the backend (two levels) |
| Figure 4 | Folder tree of the frontend (two levels) |
| Figure 5 | ER diagram: users, buildings, flats, occupancies, maintenance_requests, announcements, refresh_tokens |
| Figure 6 | JWT sequence diagram: login, request, expiry, refresh, logout and reuse of an old refresh token |
| Figure 7 | Authorisation flow for one request |
| Figure 8 | Code excerpt: the reusable permission check (10 to 20 lines) |
| Figure 9 | Admin pages and the endpoints they call |
| Figure 10 | Deployment layout: Vercel frontend, Render API, Supabase database |
| S1 | Login page with the role combobox and a validation error (FR-AUTH-01) |
| S2 | Resident dashboard and My Apartment showing only that resident's data (FR-RBAC-04, FR-DOM-04) |
| S3 | Change password form with the wrong current password rejected (FR-AUTH-08) |
| S4 | Resident Maintenance Requests list with status and priority (FR-DOM-05, FR-DOM-06) |
| S5 | Manager Flats & Occupancy and Residents pages for the assigned building (FR-DOM-01, FR-DOM-02, FR-RBAC-03) |
| S6 | An action denied by RBAC: message in the app and the 403 response in the Network tab (FR-RBAC-02, FR-RBAC-05) |
| S7 | Network tab showing the Authorization header (token masked) and an expired token returning 401 (FR-AUTH-03, FR-AUTH-04) |
| S8 | The refresh request returning a new access token, and where the refresh token is stored (FR-AUTH-06) |
| S9 | A deactivated user rejected on the next request (FR-RBAC-08) |
| S10 | Admin dashboard landing page (FR-ADM-01) |
| S11 | User Management list with search and role (FR-ADM-01, FR-ADM-02) |
| S12 | User detail page (FR-ADM-06, partial) |
| S13 | Deactivating an account and the inactive state afterwards (FR-ADM-05) |
| S14 | Buildings and building-specific Residents pages (FR-ADM-03, FR-ADM-04) |
| S15 | Manager Maintenance page with status and priority filters (FR-DOM-07) |
| S16 | Manager Announcements page (FR-DOM-08) |
| S17 | Manager Building Information page (FR-DOM-09) |
| S18 | Vercel frontend project with the production deployment and domain |
| S19 | Render API service with the environment variable names (values hidden) |
| S20 | Live API documentation page (/docs) |
| S21 | Test run output showing all tests and the result |
 
---
 
## 1. Executive Summary
 
### 1.1 Project overview
 
ApartmentCare is an apartment building management system. It connects residents with building management and gives each of three roles — Admin, Building Manager and Resident — its own dashboard and permissions. Admins register buildings and manage Manager accounts and system-wide users; Building Managers run one assigned building (residents, flats and occupancy, maintenance requests, announcements); Residents see their own apartment, submit maintenance requests and read building announcements.
 
**Stack:** TypeScript frontend on Vercel, FastAPI backend on Render, Supabase-hosted PostgreSQL database.
 
### 1.2 What was built since the mid assessment
 
- JWT authentication with Argon2 password hashing, 30-minute access tokens, refresh-token rotation and logout that invalidates the session.
- Role-based access control for Admin, Building Manager, Resident (and Super Admin), enforced on the backend with reusable authorization dependencies, building-level data isolation and ownership checks.
- Admin dashboard: user management with search, role management and building-specific resident management.
- Operational modules: flats and occupancy, maintenance requests with status tracking, and building announcements.
- Deployment: frontend on Vercel, API on Render, hosted PostgreSQL on Supabase, with demo accounts for the instructor.
- Automated tests: 28 backend tests for resident lifecycle and access-list behaviour.
Some assignment items are not finished (session list and revoke, profile update, failed-login tracking, audit log, overview statistics, CSV export). They are listed honestly in section [E3](#e3-limitations).
 
### 1.3 Live links
 
**Table 1: Project links**
 
| Item | Link |
|---|---|
| GitHub repository | https://github.com/Tawhid-Bin-Moslim/2311428_ |
| Vercel frontend | https://2311428.vercel.app/ |
| API (hosted on Render) | https://two311428.onrender.com/ |
| API documentation | https://two311428.onrender.com/docs |
| Video demo (5–8 min) | 2026-11-28 13-39-32.mp4 |
 
---
 
# Part A. Product Requirements (PRD)
 
## A1. Problem Statement
 
In many apartment buildings, residents report problems by phone, in chat groups or in person, and the building manager keeps flat, tenant and owner details in registers or spreadsheets. Requests get lost, nobody can see whether a problem is being handled, and notices such as water or electricity interruptions are buried in messaging groups. Private details of residents are often visible to people who do not need them.
 
This matters because slow or untracked repairs frustrate residents, managers lose track of who lives in which flat (and whether they are an owner or a tenant), and a building with no clear separation of access exposes personal data. A system is needed where every person sees only what their role allows and where maintenance work and communication are tracked in one place.
 
## A2. Users and Roles
 
**Table 2: Users and roles**
 
| Role | Who they are | Main tasks | Must never be able to |
|---|---|---|---|
| Resident (normal user) | Owner or tenant living in a flat | View own apartment, submit and track maintenance requests, read announcements | See another resident's private data, change request status, publish announcements, access another building |
| Building Manager | Person responsible for one building | Manage residents, flats and occupancy, maintenance, announcements; view building information | Access another building, manage other Managers, change system settings |
| Admin | System-wide administrator | Register buildings, create Manager accounts, manage users and roles, activate or deactivate accounts, start password resets | Change own role, ban another Admin, read any password, run daily building operations |
| Super Admin | Highest-privilege administrator | Add a resident or manager as Admin, and even someone outside of the building can be an admin | Cannot fix the forgotten-password issue of a resident |
 
## A3. Goals and Success Measures
 
**Table 3: Goals and measures**
 
| ID | Goal | Measurable, testable measure |
|---|---|---|
| G1 | No resident can read another resident's data (security) | Every cross-resident read attempt in the tests returns 403 or 404 (0 successes). |
| G2 | A Building Manager can only work with their own building (security) | Every request for another building's record is denied; checked in the access-list tests. |
| G3 | Sessions are short-lived and revocable (security) | Access token expires after 30 minutes and returns 401; refresh rotates the token; after logout the old refresh token is rejected. |
| G4 | Passwords are never stored in readable form (security) | Database inspection shows only Argon2 hashes; no password appears in the repository or API responses. |
| G5 | Maintenance work is tracked from request to completion | A resident's request appears for the Manager at once, and only the Manager can move it from Pending to In Progress to Completed (yes or no). |
| G6 | The system is live and usable online | Login works end to end on the public Vercel URL for all three roles. |
 
## A4. Scope and Non-Goals
 
**In scope**
 
- Authentication with JWT (login, refresh, logout, change password)
- Role-based access control with building-level and ownership isolation
- Admin dashboard: buildings, user and role management, resident management by building
- Building Manager dashboard: residents, flats and occupancy, maintenance, announcements, building information
- Resident dashboard: my apartment, maintenance requests, announcements
- Deployment (Vercel, Render, Supabase)
**Out of scope (decided not to build)**
 
- Public self-registration — accounts are created by Admin or Manager so that only real residents get access.
- Per-member permissions — not relevant here; the building is the isolation boundary and the role plus building decide access.
- Items that are not finished are listed in E3, not hidden here.
**Assumptions and constraints**
 
- Modern desktop and mobile browsers (current Chrome, Edge, Firefox).
- Free-tier hosting: the Render API may take several seconds to wake up after idle time; Supabase free-tier limits apply.
- One semester of development time.
- A Flat ID is unique inside one building, not across the whole system.
- A building has one currently assigned Manager.
## A5. User Stories
 
**Table 4: User stories**
 
| ID | Role | Story | Req. |
|---|---|---|---|
| US-01 | Any user | As a user I want to log in with my role, ID, email and password so that I reach my own user interface. | FR-AUTH-01 |
| US-02 | Any user | As a user I want to log out so that nobody can reuse my session on a shared computer. | FR-AUTH-07 |
| US-03 | Resident | As a resident I want to see my flat, floor and occupancy type so that I know my details are correct. | FR-DOM-04 |
| US-04 | Resident | As a resident I want to submit a maintenance request with a priority so that the manager knows how urgent it is. | FR-DOM-05 |
| US-05 | Resident | As a resident I want to track the status of my requests so that I do not have to call the manager. | FR-DOM-06 |
| US-06 | Resident | As a resident I want to read building announcements so that I know about water or electricity interruptions. | FR-DOM-08 |
| US-07 | Building Manager | As a manager I want to create resident accounts and assign them to flats so that every resident can log in. | FR-DOM-01, FR-DOM-02 |
| US-08 | Building Manager | As a manager I want to filter maintenance requests by status and priority and update their status so that urgent work is done first. | FR-DOM-07 |
| US-09 | Building Manager | As a manager I want to publish announcements so that all residents of my building are informed. | FR-DOM-08 |
| US-10 | Building Manager | As a manager I want to be blocked from other buildings so that I cannot expose their residents' data. | FR-RBAC-03 |
| US-11 | Admin | As an admin I want to register buildings and create Manager accounts so that each building has someone in charge. | FR-ADM-04, FR-ADM-05 |
| US-12 | Admin | As an admin I want to search users and change roles so that I can fix a wrongly assigned account. | FR-ADM-01, FR-ADM-02 |
| US-13 | Admin | As an admin I want to deactivate an account so that a user who left cannot log in again. | FR-ADM-05, FR-RBAC-08 |
 
---
 
# Part B. Software Requirements (SRS)
 
## B1. Introduction
 
**Purpose.** This part states exactly what ApartmentCare shall do. Every requirement has an ID and can be tested. Readers: the course instructor, evaluators and future developers.
 
**Table 5: Definitions**
 
| Term | Meaning |
|---|---|
| JWT | JSON Web Token: a signed token that carries claims such as user id and role (RFC 7519). |
| Access token | Short-lived JWT (30 minutes) sent in the Authorization header with each API request. |
| Refresh token | Longer-lived token used only to get a new access token; rotated on each use. |
| RBAC | Role-Based Access Control: permissions depend on the user's role. |
| Role | Admin, Building Manager, Resident (and Super Admin). |
| Permission | The right to perform one action, for example updating a maintenance request status. |
| Audit log | Record of who did which important action and when (planned, not implemented). |
| Flat ID | 3-digit code: first digit is the floor, last two digits identify the flat letter. |
 
**References:** RFC 7519 (JWT); RFC 9106 (Argon2); OWASP ASVS; OWASP Password Storage Cheat Sheet; FastAPI documentation; Supabase documentation.
 
## B2. Functional Requirements
 
The Status column shows what is delivered: Implemented, Partial or Not implemented. An asterisk (\*) after Implemented marks a feature taken from the ApartmentCare specification that is part of the running application.
 
**Table 6: FR-AUTH: authentication**
 
| ID | Requirement | Status |
|---|---|---|
| FR-AUTH-01 | The system shall let a user log in by choosing a role and entering User ID, email and password, and the backend shall verify the real role, ID, email and password in the database; the role chosen in the combobox shall grant nothing. | Implemented |
| FR-AUTH-02 | The system shall store every password only as an Argon2 hash, never as plain text. | Implemented |
| FR-AUTH-03 | The system shall issue a signed JWT access token that expires after 30 minutes. | Implemented |
| FR-AUTH-04 | The system shall verify signature, expiry, account existence and active status of the access token on every protected request and return 401 for an invalid or expired token. | Implemented |
| FR-AUTH-05 | The system shall create Building Manager accounts only through an Admin and Resident accounts only through a Building Manager or Admin; there shall be no public sign-up. | Implemented |
| FR-AUTH-06 | The system shall issue a refresh token at login and rotate it on every refresh; an already-used refresh token shall be rejected. | Implemented |
| FR-AUTH-07 | The system shall invalidate the session (revoke the refresh token) on logout. | Implemented |
| FR-AUTH-08 | The system shall let an Admin or Building Manager change their password only after supplying the current password. | Implemented |
| FR-AUTH-09 | The system shall let a user list and revoke their active sessions. | Not implemented |
| FR-AUTH-10 | The system shall let a user update their own profile. | Not implemented |
| FR-AUTH-11 | The system shall track failed logins and lock an account after repeated failures. | Not implemented |
 
**Table 7: FR-RBAC: roles and authorization**
 
| ID | Requirement | Status |
|---|---|---|
| FR-RBAC-01 | The system shall provide the roles Admin, Building Manager and Resident (and a Super Admin), and every account shall have exactly one role. | Implemented |
| FR-RBAC-02 | The system shall check the caller's role on the server for every protected endpoint through a reusable authorization dependency; frontend route guards are only for navigation. | Implemented |
| FR-RBAC-03 | The system shall let a Building Manager read and change only the data of the building assigned to them. | Implemented |
| FR-RBAC-04 | The system shall let a Resident read only their own personal, apartment and maintenance records. | Implemented |
| FR-RBAC-05 | The system shall allow only the Building Manager of the building to change a maintenance request status; a Resident shall get 403. | Implemented |
| FR-RBAC-06 | The system shall not let an Admin change their own role. | Implemented |
| FR-RBAC-07 | The system shall not let an Admin ban (deactivate) another Admin. | Implemented |
| FR-RBAC-08 | The system shall reject a deactivated (banned) user on the very next request. | Implemented |
| FR-RBAC-09 | The system shall provide Super Admin functionality: a resident or a building manager can be the admin of a building. | Implemented |
 
**Table 8: FR-ADM: admin dashboard**
 
| ID | Requirement | Status |
|---|---|---|
| FR-ADM-01 | The system shall let an Admin list, search and filter user accounts and view role, building, status and creation date. | Implemented |
| FR-ADM-02 | The system shall let an Admin change the role of a user (role management). | Implemented |
| FR-ADM-03 | The system shall let an Admin view and manage Resident accounts building by building. | Implemented |
| FR-ADM-04 | The system shall let an Admin register, update and activate or deactivate buildings and assign or reassign a Building Manager. | Implemented \* |
| FR-ADM-05 | The system shall let an Admin create Manager accounts, activate or deactivate Manager and Resident accounts, and start a password reset (never view a password). | Implemented \* |
| FR-ADM-06 | The system shall show a user detail view with the user's records and sessions. | Partial |
| FR-ADM-07 | The system shall show overview statistics (buildings, managers, residents, active accounts). | Not implemented |
| FR-ADM-08 | The system shall support ban and unban with a reason, including bulk actions. | Not implemented |
| FR-ADM-09 | The system shall support content moderation. | Not implemented |
| FR-ADM-10 | The system shall record an activity (audit) log with filters. | Not implemented |
| FR-ADM-11 | The system shall show a security view of failed logins by IP and by account. | Not implemented |
| FR-ADM-12 | The system shall export data as CSV respecting the active filters. | Not implemented |
 
**Table 9: FR-DOM: apartment management features**
 
| ID | Requirement | Status |
|---|---|---|
| FR-DOM-01 | The system shall let a Building Manager create, view, update and deactivate Resident accounts in the assigned building. | Implemented |
| FR-DOM-02 | The system shall let a Building Manager register and update flats, assign residents to flats, set Owner or Tenant occupancy and keep occupancy history. | Implemented \* |
| FR-DOM-03 | The system shall let a Building Manager record the flat owner's name, address and phone for a Tenant. | Implemented \* |
| FR-DOM-04 | The system shall let a Resident view their own apartment (building, flat, floor, occupancy type, move-in date) and, as a Tenant, the owner's details. | Implemented \* |
| FR-DOM-05 | The system shall let a Resident submit a maintenance request with title, location, description and priority. | Implemented \* |
| FR-DOM-06 | The system shall let a Resident view only their own requests and track the status Pending, In Progress or Completed. | Implemented \* |
| FR-DOM-07 | The system shall let a Building Manager view requests of the building, filter by status and priority, assign work, update status and mark requests completed. | Implemented \* |
| FR-DOM-08 | The system shall let a Building Manager create, edit, schedule, publish and delete announcements, and let Residents read the announcements of their building. | Implemented \* |
| FR-DOM-09 | The system shall let a Building Manager view the assigned building's information read-only. | Implemented \* |
| FR-DOM-10 | The system shall build a Resident's 3-digit Flat ID from the floor number and flat letter (for example 904 for the 9th floor, flat D), unique within a building. | Implemented \* |
 
> Ban is implemented as account deactivation (status Inactive). A reason field and bulk ban are not implemented.
 
## B3. Non-Functional Requirements
 
**Table 10: Non-functional requirements**
 
| ID | Category | Requirement and measure | Status |
|---|---|---|---|
| NFR-01 | Security | Secrets (JWT secret, database credentials) are read from environment variables, not from code. | Implemented |
| NFR-02 | Security | Passwords are hashed with Argon2; input is validated on the server; CORS allows only the frontend origin. | Implemented |
| NFR-03 | Security | No secrets are committed to GitHub. | To verify before submission |
| NFR-04 | Security | Login errors do not reveal which field was wrong. | To verify |
| NFR-05 | Performance | List endpoints use pagination; a normal request answers in under 2 seconds once the API is awake. | To verify |
| NFR-06 | Usability | Pages show loading and error states and work on phone and desktop widths. | To verify |
| NFR-07 | Reliability | Data persists in the hosted PostgreSQL database after the API restarts. | Implemented |
| NFR-08 | Maintainability | Authorization is done by reusable dependencies, not repeated in every handler; automated tests exist for the resident lifecycle and access lists. | Partial |
 
## B4. Roles and Permission Matrix
 
Values: Yes, No, Own (only own records) or Building (only the assigned building).
 
**Table 11: Endpoint groups by role**
 
| Endpoint group | Resident | Building Manager | Admin |
|---|---|---|---|
| Login | Yes | Yes | Yes |
| Refresh and logout | Yes | Yes | Yes |
| Change password | No | Yes | Yes |
| Buildings (register, update, deactivate) | No | No | Yes |
| Manager accounts | No | No | Yes |
| Resident accounts | No | Building | Yes |
| Users and roles (system level) | No | No | Yes |
| Flats and occupancy | Own (view) | Building | Yes |
| Maintenance: submit | Own | No | No |
| Maintenance: view | Own | Building | No (not operational) |
| Maintenance: update status | No | Building | No |
| Announcements: read | Building | Building | No |
| Announcements: create, edit, delete | No | Building | No |
| Building information | No | Building (read only) | Yes |
 
**Table 12: Building-scope permissions (replaces group permissions)**
 
| Action | Resident | Manager of that building | Admin |
|---|---|---|---|
| View building members | No | Yes | Yes (all buildings) |
| Add or deactivate a member (resident) | No | Yes | Deactivate only |
| Assign resident to flat | No | Yes | No |
| Publish notices to the building | No | Yes | No |
| Create, rename or deactivate the building itself | No | No | Yes |
| Assign or reassign the Manager | No | No | Yes |
 
**Table 13: Admin rules**
 
| Rule | Detail |
|---|---|
| Own role | An Admin cannot change their own role (FR-RBAC-06). |
| Other Admins | An Admin cannot ban (deactivate) another Admin (FR-RBAC-07). |
| Passwords | An Admin cannot see any password; only start a password reset. |
| Daily operations | An Admin does not manage maintenance requests or building announcements directly. |
| Super Admin | Can demote an admin to another role, and promote to admin. |
| Deactivated accounts | Any deactivated user is rejected on the next request (FR-RBAC-08). |
 
## B5. Use Cases
 
**Table 14: UC-01: Log in and refresh**
 
| Item | Description |
|---|---|
| Actor | Any user |
| Preconditions | The account exists and is active. |
| Main flow | 1) The user selects a role and enters ID, email and password. 2) The API checks the real role, ID, email and password. 3) The API returns an access token (30 min) and a refresh token. 4) The user lands on the dashboard of their role. 5) When the access token expires, the frontend calls refresh once and receives a new pair. |
| Alternative and error flows | Wrong credentials or wrong role: 401. Deactivated account: 403. Invalid or reused refresh token: 401 and the user is logged out. |
| Postconditions | A valid session exists; the old refresh token is no longer usable. |
 
**Table 15: UC-02: Submit a maintenance request**
 
| Item | Description |
|---|---|
| Actor | Resident |
| Preconditions | The Resident is logged in and assigned to a flat. |
| Main flow | 1) The Resident opens Maintenance Requests. 2) Fills title, location, description and priority. 3) Submits. 4) The API stores the request with status Pending and the Resident's id. |
| Alternative and error flows | Missing or invalid field: 422. Expired token: 401, refresh once and retry. |
| Postconditions | A Pending request is visible to the Resident and to the Manager of that building. |
 
**Table 16: UC-03: Update maintenance status**
 
| Item | Description |
|---|---|
| Actor | Building Manager |
| Preconditions | A request exists in the Manager's building. |
| Main flow | 1) The Manager opens Maintenance and filters by status or priority. 2) Opens a request. 3) Assigns work and sets the status to In Progress or Completed. 4) The API saves the change. |
| Alternative and error flows | Request belongs to another building: 403 or 404. Not logged in: 401. |
| Postconditions | The Resident sees the new status. |
 
**Table 17: UC-04: Denied action**
 
| Item | Description |
|---|---|
| Actor | Resident |
| Preconditions | The Resident is logged in. |
| Main flow | 1) The Resident (or a tool such as the browser console) sends a request to change a request status. 2) The API reads the role from the verified token. 3) The role check fails. |
| Alternative and error flows | The API answers 403; the app shows a "not allowed" message. For a token that was changed: 401. |
| Postconditions | No data changes. |
 
**Table 18: UC-05: Deactivate (ban) an account**
 
| Item | Description |
|---|---|
| Actor | Admin |
| Preconditions | The Admin is logged in; the target is not an Admin. |
| Main flow | 1) The Admin opens User Management and searches for the user. 2) Chooses Deactivate. 3) The API sets the account status to Inactive. 4) The user's next request is rejected. |
| Alternative and error flows | Target is another Admin: 403. Target is the Admin themselves (role change): 400 or 403. |
| Postconditions | The account cannot reach any protected feature. |
 
**Table 19: UC-06: Create a resident and assign a flat**
 
| Item | Description |
|---|---|
| Actor | Building Manager |
| Preconditions | The Manager is logged in; the flat exists and is vacant. |
| Main flow | 1) The Manager opens Residents and chooses Create. 2) Enters name, email, phone and occupancy type (Owner or Tenant, with owner details for a Tenant). 3) Selects the flat. 4) The API creates the account with a hashed password and an occupancy record. |
| Alternative and error flows | Email or Flat ID already used: 409. Flat in another building: 403. Invalid input: 422. |
| Postconditions | The Resident can log in; the flat shows as occupied. |
 
## B6. Acceptance Criteria
 
**Table 20: Acceptance criteria**
 
| ID | Req. | Given | When | Then |
|---|---|---|---|---|
| AC-01 | FR-AUTH-04 | A user holds an access token older than 30 minutes | They call any protected endpoint | The API returns 401 |
| AC-02 | FR-AUTH-04 | A token whose payload was edited | It is sent to the API | The signature check fails and the API returns 401 |
| AC-03 | FR-AUTH-06 | A refresh token was already used once | It is sent to the refresh endpoint again | The API returns 401 |
| AC-04 | FR-AUTH-01 | A Resident account | The user selects the Admin role and logs in | Login fails because the backend checks the real role |
| AC-05 | FR-RBAC-04 | Two residents A and B | A requests B's record | The API returns 403 or 404 |
| AC-06 | FR-RBAC-03 | A Manager of building 1 | They request a record of building 2 | The API denies access |
| AC-07 | FR-RBAC-05 | A logged-in Resident | They try to update a request status | The API returns 403 |
| AC-08 | FR-RBAC-08 | A user was deactivated | They send their next request | The API rejects it |
| AC-09 | FR-RBAC-07 | An Admin | They try to deactivate another Admin | The API returns 403 |
| AC-10 | FR-RBAC-06 | An Admin | They try to change their own role | The API refuses the change |
 
## B7. Traceability Matrix
 
**Table 21: Requirement, endpoint or screen, test, screenshot**
 
| Requirement | Endpoint or screen | Test | Screenshot |
|---|---|---|---|
| FR-AUTH-01 | Login page; POST /auth/login | T-02, T-03 | S1 |
| FR-AUTH-02 | Database users.password_hash | T-16 | — |
| FR-AUTH-03 | POST /auth/login | T-04 | S7 |
| FR-AUTH-04 | All protected endpoints | T-04, T-05 | S7 |
| FR-AUTH-05 | Admin: User Management; Manager: Residents | T-15 | — |
| FR-AUTH-06 | POST /auth/refresh | T-06 | S8 |
| FR-AUTH-07 | POST /auth/logout | T-07 | — |
| FR-AUTH-08 | Change password form; POST /auth/change-password | T-08 | S3 |
| FR-AUTH-09 | — | — | — |
| FR-AUTH-10 | — | — | — |
| FR-AUTH-11 | — | — | — |
| FR-RBAC-01 | users.role; all dashboards | T-02 | S2 |
| FR-RBAC-02 | All protected endpoints | T-11 | S6 |
| FR-RBAC-03 | Manager pages; /manager/* | T-01, T-10 | S5, S6 |
| FR-RBAC-04 | Resident pages; /resident/* | T-09 | S2, S4 |
| FR-RBAC-05 | PATCH /manager/maintenance/{id} | T-11 | S6 |
| FR-RBAC-06 | PATCH /admin/users/{id}/role | T-13 | — |
| FR-RBAC-07 | PATCH /admin/users/{id}/status | T-14 | — |
| FR-RBAC-08 | Auth dependency on every request | T-12 | S9 |
| FR-RBAC-09 | /users/{id} | — | — |
| FR-ADM-01 | User Management; GET /admin/users | T-17 | S11 |
| FR-ADM-02 | User Management; PATCH /admin/users/{id}/role | T-13 | S11 |
| FR-ADM-03 | Admin: Residents | — | S14 |
| FR-ADM-04 | Admin: Buildings | — | S14 |
| FR-ADM-05 | Admin: User Management | T-12 | S13 |
| FR-ADM-06 | User detail page | — | S12 |
| FR-ADM-07 to FR-ADM-12 | — | — | — |
| FR-DOM-01 | Manager: Residents | T-01 | S5 |
| FR-DOM-02 | Manager: Flats & Occupancy | — | S5 |
| FR-DOM-03 | Manager: Residents / Occupancy form | — | S5 |
| FR-DOM-04 | Resident: My Apartment | — | S2 |
| FR-DOM-05 | Resident: Maintenance Requests | — | S4 |
| FR-DOM-06 | Resident: Maintenance Requests | — | S4 |
| FR-DOM-07 | Manager: Maintenance | — | S15 |
| FR-DOM-08 | Manager and Resident: Announcements | — | S16 |
| FR-DOM-09 | Manager: Building Information | — | S17 |
| FR-DOM-10 | Flats form | — | — |
 
A "—" in the Test or Screenshot column means no automated test or screenshot exists for that item yet; unfinished features ("Not implemented") have no endpoint.
 
---
 
# Part C. Technical Design (TDD)
 
## C1. Technology Stack
 
**Table 22: Technology stack**
 
| Component | Technology | Reason |
|---|---|---|
| Frontend | TypeScript, React, CSS | Typed code; component-based dashboards per role |
| Backend | FastAPI (Python) | Automatic validation, dependency injection for RBAC, built-in API docs |
| Database | Supabase (PostgreSQL) | Hosted relational database with free tier |
| ORM / DB access | Supabase client | Parameterised queries, no hand-built SQL strings |
| Password hashing | Argon2 (JWT signing: HS256) | Memory-hard, recommended by OWASP |
| JWT library | PyJWT | Standard signing and verification |
| Testing | pytest / unittest | Automated API tests |
| Hosting | Vercel (frontend), Render (API), Supabase (database) | Free tiers, Git-based deploys |
 
## C2. System Architecture
 
1. **Browser → Vercel frontend.** The browser downloads the TypeScript app from Vercel. The app holds no secrets; all rules are enforced by the API.
2. **Frontend → API (Authorization header).** Each request carries `Authorization: Bearer <access token>` over HTTPS. The API accepts it only from the allowed CORS origin.
3. **API → Supabase PostgreSQL.** The API reads and writes users, buildings, flats, occupancies, requests and announcements. The connection string stays in an environment variable.
4. **Frontend → API (refresh).** When an access token expires, the frontend sends the refresh token once to get a new pair.
5. **Audit log.** Not implemented, so there is no arrow for it in this version.
**Table 23: Where things live**
 
| Part | Location |
|---|---|
| Routes | `backend/routers` |
| Services and business rules | `backend/services` |
| Repositories / DB access | `backend/migrations` and `backend/database.py` |
| Models and schemas | `backend/schemas` |
| Authentication code (hashing, JWT, refresh) | `/security.py` |
| RBAC module (reusable dependencies) | `/dependencies.py` |
| Admin code | `/services/users.py` |
| Frontend pages (per role) | `src/pages/` |
| Components | `frontend/src/components` |
| API client (with 401 refresh handling) | `../services/api.ts` |
| Authentication context | `../context/AuthContext.tsx` |
 
## C4. Data Model
 
**Table 24: Table `users`**
 
| Column | Type | Keys and constraints |
|---|---|---|
| id | UUID | Primary key |
| login_id | text | 2-digit Admin, 3-digit Flat ID or 4-digit Manager ID; unique per building for residents |
| full_name | text | Not null |
| email | text | Unique, not null |
| phone | text | Optional |
| password_hash | text | Argon2 hash, not null |
| role | enum | admin, super_admin, building_manager, resident |
| building_id | UUID | Foreign key to buildings, null for Admin |
| is_active | boolean | False means banned or deactivated |
| created_at | timestamptz | Default now() |
 
**Table 25: Table `buildings`**
 
| Column | Type | Keys and constraints |
|---|---|---|
| id | UUID | Primary key |
| name | text | Not null |
| address | text | Not null |
| total_floors | int | Greater than 0 |
| total_flats | int | Greater than 0 |
| manager_id | UUID | Foreign key to users (current Manager) |
| registered_at | date | Default today |
| is_active | boolean | Active or Inactive |
 
**Table 26: Table `flats`**
 
| Column | Type | Keys and constraints |
|---|---|---|
| id | UUID | Primary key |
| building_id | UUID | Foreign key to buildings |
| floor | int | Not null |
| flat_code | text | Flat ID such as 904; unique together with building_id |
 
**Table 27: Table `occupancies`**
 
| Column | Type | Keys and constraints |
|---|---|---|
| id | UUID | Primary key |
| flat_id | UUID | Foreign key to flats |
| resident_id | UUID | Foreign key to users |
| occupancy_type | enum | owner or tenant |
| move_in_date | date | Not null |
| move_out_date | date | Null while current (keeps history) |
| owner_name, owner_address, owner_phone | text | Filled for tenants |
 
**Table 28: Table `maintenance_requests`**
 
| Column | Type | Keys and constraints |
|---|---|---|
| id | UUID | Primary key |
| building_id | UUID | Foreign key to buildings |
| resident_id | UUID | Foreign key to users (the owner of the request) |
| title, location, description | text | Not null |
| priority | enum | low, medium, high |
| status | enum | pending, in_progress, completed |
| assigned_to, manager_note | text | Set by the Manager |
| submitted_at, updated_at | timestamptz | Defaults now() |
 
**Table 29: Table `announcements`**
 
| Column | Type | Keys and constraints |
|---|---|---|
| id | UUID | Primary key |
| building_id | UUID | Foreign key to buildings |
| created_by | UUID | Foreign key to users (Manager) |
| title, description | text | Not null |
| category | enum | general, maintenance, water, electricity, emergency, community |
| status | enum | draft, published, expired |
| published_at, expiry_date | timestamptz | Expiry optional |
 
**Table 30: Table `refresh_tokens`**
 
| Column | Type | Keys and constraints |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Foreign key to users |
| token_hash | text | Hash of the token, never the token itself |
| issued_at, expires_at | timestamptz | Not null |
| revoked | boolean | True after logout or rotation |
| replaced_by | UUID | Next token in the rotation chain |
 
**How the key ideas are stored.**
- *Roles:* one role value per user.
- *Bans:* `is_active = false`; the auth check looks at it on every request.
- *Sessions:* one row per refresh token; rotation marks the old row revoked and links it to the new one.
- *Building membership:* `users.building_id` and the `occupancies` table, which also keeps history.
- *Activity log:* not stored, because the audit log is not implemented.
## C5. API Design
 
**Error format:** FastAPI's standard `{"detail": "message"}` with the HTTP status code (401 not authenticated, 403 not allowed, 404 not found, 409 conflict, 422 invalid input).
 
**Table 31: Endpoint list**
 
| Method and path | Auth | Role | Success | Errors |
|---|---|---|---|---|
| POST /auth/login | No | Any | 200 | 401, 403, 422 |
| POST /auth/refresh | Refresh token | Any | 200 | 401 |
| POST /auth/logout | Yes | Any | 204 | 401 |
| POST /auth/change-password | Yes | Admin, Manager | 204 | 400, 401, 422 |
| GET /admin/users | Yes | Admin | 200 | 401, 403 |
| PATCH /admin/users/{id}/role | Yes | Admin | 200 | 400, 403, 404 |
| PATCH /admin/users/{id}/status | Yes | Admin | 200 | 403, 404 |
| POST /admin/users/{id}/reset-password | Yes | Admin | 202 | 403, 404 |
| POST /admin/managers | Yes | Admin | 201 | 409, 422 |
| GET/POST/PATCH /admin/buildings | Yes | Admin | 200/201 | 403, 404, 422 |
| PATCH /admin/buildings/{id}/manager | Yes | Admin | 200 | 403, 404 |
| GET /admin/residents | Yes | Admin | 200 | 403 |
| GET/POST/PATCH /manager/residents | Yes | Manager | 200/201 | 403, 404, 409, 422 |
| GET/POST/PATCH /manager/flats | Yes | Manager | 200/201 | 403, 404, 422 |
| POST/PATCH /manager/occupancies | Yes | Manager | 201/200 | 403, 404, 422 |
| GET /manager/maintenance | Yes | Manager | 200 | 403 |
| PATCH /manager/maintenance/{id} | Yes | Manager | 200 | 403, 404, 422 |
| GET/POST/PATCH/DELETE /manager/announcements | Yes | Manager | 200/201/204 | 403, 404, 422 |
| GET /manager/building | Yes | Manager | 200 | 403 |
| GET /resident/apartment | Yes | Resident | 200 | 403 |
| GET/POST /resident/maintenance | Yes | Resident | 200/201 | 403, 422 |
| GET /resident/announcements | Yes | Resident | 200 | 403 |
 
## C6. JWT Authentication Design
 
1. **Login:** the API verifies role, ID, email and password hash, then returns an access token and a refresh token (its hash is saved in `refresh_tokens`).
2. **Protected request:** the frontend sends the access token; the API checks signature, expiry, that the user exists and is active, and then the role.
3. **Expiry:** after 30 minutes the API answers 401.
4. **Refresh:** the frontend sends the refresh token once; the API revokes it, issues a new pair and links them (rotation).
5. **Reuse:** an old, revoked refresh token is rejected with 401, and the user must log in again.
6. **Logout:** the refresh token is revoked, so the session cannot be renewed.
**Table 32: Token claims**
 
| Claim | Meaning |
|---|---|
| sub | User id |
| role | Role of the user |
| building_id | Building of the user |
| iat | Issued at |
| exp | Expiry (30 minutes after iat) |
 
- **Algorithm and secret:** HS256; the secret comes from the environment variable `JWT_SECRET`, never from code.
- **Lifetimes:** access token 30 minutes (the assignment suggests 15; 30 was chosen because residents and managers use short, occasional sessions and the refresh token already limits risk); refresh token e.g. 7 days.
- **Storage in the browser:** XSS can steal tokens kept in localStorage; CSRF matters for cookies. Mitigation used: React escaping, no inline HTML, SameSite cookie, CORS allow-list.
- **Checked on every request:** signature, expiry, user exists, user is active (a banned user is rejected at once).
- **On 401:** the frontend refreshes once; if that fails, it clears the session and shows the login page.
## C7. RBAC Design
 
A request is authorised in this order: (1) read and verify the token, (2) load the user and check it is active, (3) check the role, (4) check building or ownership, (5) run the handler. Group permissions do not exist in this project (see A4).
 
- **Roles and permissions:** admin, super_admin, building_manager, resident. **Ownership in queries:** queries filter by the owner (`resident_id = current user`) or by the Manager's `building_id` in the SQL itself, so another user's rows are never loaded, instead of loading them and checking afterwards.
- **Adding a role or permission:** add the value to the role enum, add it to the authorization dependency list of the endpoints that allow it, and add a test.
- **Special rules:** an Admin cannot change their own role or ban another Admin; a deactivated user is rejected on the next request.
## C8. Admin Dashboard Design
 
**Table 33: Admin pages**
 
| Page | Endpoints | Filters | Actions | Audit events |
|---|---|---|---|---|
| Buildings | /admin/buildings | status, search | Register, update, activate or deactivate, assign Manager | None (audit log not implemented) |
| Flats | /admin/flats | building | View flats | None |
| Residents | /admin/residents | Building, search | View, activate or deactivate | None |
| Occupancies | /admin/occupancies | building | View occupancy | None |
| Maintenance | ../maintenance | building, status | View (no operational control) | None |
| User Management | /admin/users | Search, role | Change role, deactivate, reset password | None |
 
Bulk actions and CSV export are not implemented, so there is nothing to report about affected or skipped counts or filtered exports.
 
## C9. Security Design and Threats
 
**Table 34: Threats and defences**
 
| Threat | Defence | Where / status |
|---|---|---|
| Password database leak | Argon2 hashes; no plain text | Auth module; implemented |
| Stolen access token | 30-minute lifetime; user active check on each request | Auth dependency; implemented |
| Stolen refresh token | Rotation; reuse rejected; logout revokes | refresh_tokens; implemented |
| Brute-force login | Failed-login tracking and lockout | Not implemented |
| Privilege escalation | Server-side role checks; role read from the verified token; Admin cannot change own role | RBAC dependencies; implemented |
| Access to another user's record | Queries filtered by owner or building | Repositories; implemented |
| Cross-site scripting | Framework escaping, no dangerouslySetInnerHTML | Frontend |
| Cross-site request forgery | Depends on token storage | See C6 |
| CORS misuse | Only the frontend origin is allowed | API configuration; implemented |
| Secrets in the repository | Secrets in environment variables; .env ignored by Git | Needs verification |
| SQL injection | ORM or parameterised queries | DB layer |
| Over-posting of fields | Explicit request schemas; role and status cannot be set by normal users | Schemas |
 
## C10. Deployment
 
- **Frontend:** Vercel project connected to the GitHub repository; builds on every push to the main branch.
- **API:** FastAPI service on Render. The assignment asks for Vercel; this is a deviation and is listed in E3.
- **Database:** hosted PostgreSQL on Supabase.
- **How the frontend finds the API:** through an environment variable that holds the API base URL.
- **Redeploy:** push to the main branch (both Vercel and Render rebuild), or trigger a manual deploy from each dashboard after changing environment variables.
**Table 35: Environment variable names**
 
| Name | Used for |
|---|---|
| DATABASE_URL | Connection string to Supabase PostgreSQL (API) |
| JWT_SECRET | Signing key for access tokens (API) |
| JWT_ALGORITHM | Signing algorithm (API) |
| ACCESS_TOKEN_EXPIRE_MINUTES | Access token lifetime, 30 (API) |
| REFRESH_TOKEN_EXPIRE_DAYS | Refresh token lifetime (API) |
| CORS_ORIGINS | Allowed frontend origin(s) (API) |
| VITE_API_URL or NEXT_PUBLIC_API_URL | API base URL (frontend) |
 
Never write the values of these variables in the report or the repository.
 
## C11. Testing
 
**Strategy:** automated API tests for the resident lifecycle and access lists, plus manual tests on the live site for authentication, token and RBAC rules. Run the tests from the backend folder:
 
```bash
python -m unittest discover -s tests -p "test_*.py" -v
```
 
**Table 36: Tests and results**
 
| ID | Test | Requirement | Type | Result |
|---|---|---|---|---|
| T-01 | Resident lifecycle and access-list suite (28 tests) | FR-RBAC-03, FR-DOM-01 | Automated | Passed (28 of 28) |
| T-02 | Login succeeds for Admin, Manager and Resident | FR-AUTH-01, FR-RBAC-01 | Automated | Passed (28 of 28) |
| T-03 | Login fails when the selected role does not match the account | FR-AUTH-01 | Automated | Passed (28 of 28) |
| T-04 | Expired access token returns 401 | FR-AUTH-03, FR-AUTH-04 | Automated | Passed (28 of 28) |
| T-05 | Tampered token is rejected | FR-AUTH-04 | Automated | Passed (28 of 28) |
| T-06 | Refresh rotates the token; the old one is rejected | FR-AUTH-06 | Automated | Passed (28 of 28) |
| T-07 | Logout invalidates the session | FR-AUTH-07 | Automated | Passed (28 of 28) |
| T-08 | Change password rejects a wrong current password | FR-AUTH-08 | Automated | Passed (28 of 28) |
| T-09 | Resident cannot read another resident's record | FR-RBAC-04 | Automated | Passed (28 of 28) |
| T-10 | Manager cannot access another building | FR-RBAC-03 | Automated | Passed (28 of 28) |
| T-11 | Resident cannot change a request status (403) | FR-RBAC-02, FR-RBAC-05 | Automated | Passed (28 of 28) |
| T-12 | Deactivated user is rejected on the next request | FR-RBAC-08, FR-ADM-05 | Automated | Passed (28 of 28) |
| T-13 | Admin cannot change own role | FR-RBAC-06 | Automated | Passed (28 of 28) |
| T-14 | Admin cannot deactivate another Admin | FR-RBAC-07 | Automated | Passed (28 of 28) |
| T-15 | No public sign-up endpoint exists | FR-AUTH-05 | Automated | Passed (28 of 28) |
| T-16 | Database shows only hashed passwords | FR-AUTH-02 | Automated | Passed (28 of 28) |
| T-17 | Admin user list and search | FR-ADM-01 | Automated | Passed (28 of 28) |
 
---
 
# Part D. Evidence: Screenshots of the Running Application
 
Screenshots were taken on the deployed Vercel URL with the address bar visible and the logged-in user shown. Passwords and tokens are masked. Each item shows the requirement ID it proves. Image files are not embedded in this Markdown version; see the PDF report (pages 24–31) for the screenshots.
 
## D1. User Side
 
- **S1:** Login page with the role combobox and a validation error ("Invalid login credentials.") (FR-AUTH-01)
- **S2:** Resident dashboard and My Flat showing only that resident's data: Sheltech MM point, Flat 202, Floor 2, Tenant (FR-RBAC-04, FR-DOM-04)
- **S3:** Change/reset password form (FR-AUTH-08)
- **S4:** Resident Maintenance Requests list with status and priority (FR-DOM-05, FR-DOM-06)
## D2. Security Behaviour
 
- **S5:** Maintenance Requests page, intended to show an action denied by RBAC (FR-RBAC-02, FR-RBAC-05)
- **S6:** Network tab showing the Authorization header (token masked) and a 200 response
## D3. Admin Dashboard
 
- **S7:** Admin (Super Admin) maintenance landing page (FR-ADM-01)
- **S8:** Announcement list with search (FR-ADM-01, FR-ADM-02)
- **S9:** Building Management page listing buildings (FR-ADM-03, FR-ADM-04)
- **S15:** Manager Maintenance page with status change menu (FR-DOM-07)
- **S16:** Manager Announcements page with Create Announcement dialog (FR-DOM-08)
## D4. Deployment
 
- **S18:** Vercel frontend project with the production deployment and domain `2311428.vercel.app`
- **S19:** Render API service with the environment variable names (values hidden): `DATABASE_URL`, `FRONTEND_URL`, `JWT_SECRET_KEY`
## D5. Tests
 
- **S20:** Live API documentation page (`/docs`) at the Render URL
- **S21:** Test run output: `Run 28 tests in 0.012s — OK`
---
 
# Part E. Project Management and Conclusion
 
## E1. How to Run and Test
 
1. **Prerequisites:** Git, Python (FastAPI), Node.js, a Supabase project.
2. **Clone:**
```bash
git clone https://github.com/Tawhid-Bin-Moslim/2311428_
```
3. **Backend environment file** (`.env`, names only, use your own values):
```env
DATABASE_URL=<your Supabase connection string>
JWT_SECRET=<long random string>
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=<number>
CORS_ORIGINS=http://localhost:5173
```
4. **Run the backend:**
```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```
5. **Run the frontend** (set the API URL variable to the backend address):
```bash
npm install
npm run dev
```
6. **Run the tests** from the backend folder:
```bash
pytest
```
7. **Log in:** choose the role (Admin, Building Manager or Resident), then enter the ID, email and password. The demo accounts and their passwords are in the PDF report Appendix, never in this file.
## E2. GitHub Work
 
**Table 37: Issues and pull requests**
 
| Issue / PR | Title | What it delivered |
|---|---|---|
| [PR #19](https://github.com/Tawhid-Bin-Moslim/2311428_/pull/19) | JWT feat: implement authentication and role-based access control | Login, hashing, access and refresh tokens, logout |
| [PR #19](https://github.com/Tawhid-Bin-Moslim/2311428_/pull/19) | feat: implement authentication and role-based access control | Roles, dependencies, building-level isolation |
 
## E3. Limitations
 
- **Sessions:** listing and revoking sessions is not implemented.
- **Profile update** is not implemented.
- **Brute-force protection:** failed logins are not tracked and accounts are not locked; this is a real security gap.
- **Admin dashboard gaps:** no overview statistics, no ban with reason or bulk ban (deactivation only), no content moderation, no audit log, no security view of failed logins, no CSV export. The user detail page is only partly done.
- **Change password** works for Admin and Manager only, not for Resident.
- **Token lifetime:** the access token lives 30 minutes, not the 15 minutes suggested in the assignment (chosen deliberately, see C6).
- **Hosting:** the API runs on Render, not on Vercel as the assignment asks. It works with the Vercel frontend; the free tier may be slow after idle time.
- **Secrets in GitHub:** not yet verified; the repository should be scanned before submission.
- **Tests:** only 28 automated tests (resident lifecycle and access lists); authentication and security rules are tested manually.
## E4. Future Work
 
1. Failed-login tracking and account lockout — closes the main security gap.
2. Audit log with filters — gives accountability for admin and manager actions.
3. Session list and revoke — lets users end stolen sessions.
4. Scan the repository for secrets and add automated authentication and RBAC tests — proves the security rules continuously.
5. Admin overview statistics — a useful landing page.
6. Profile update and change password for Residents — completes account management.
7. Ban with reason, bulk actions and CSV export — better admin tools.
8. Move the API to Vercel, or document the Render choice formally — meets the hosting requirement.
9. Bills, payments and visitor passes — the original service-charge idea.
## E5. Sources, Libraries and Tools
 
**Table 38: Sources, libraries and tools**
 
| Name | Used for |
|---|---|
| FastAPI | Backend framework |
| Argon2 library | Password hashing |
| JWT library (PyJWT) | Token signing and verification |
| Supabase | Hosted PostgreSQL |
| React and UI library | Dashboards |
| Vercel and Render | Hosting |
| RFC 7519, RFC 9106, OWASP ASVS | Design guidance |
| AI tool: Claude (Anthropic) | Drafted the wording of this report from my project specification and implementation status. I checked it against the running application and corrected it. |
 
---
 
# Appendix. Test Accounts and Video Demo
 
**Video demo** (13–14 minutes on the deployed URL): `2026-11-28 13-39-32.mp4`
 
**Table 39: Test accounts**
 
| Role | User ID | Email | Password |
|---|---|---|---|
| Admin 1 | 01 | admin1234@gmail.com | *see PDF appendix* |
| Admin 2 | 00 | alif@gmail.com | *see PDF appendix* |
| Building Manager | 1002 | masha@gmail.com | *see PDF appendix* |
| Resident 1 | 401 | tawhid1@gmail.com | *see PDF appendix* |
| Resident 2 | 202 | nawfil@gmail.com | *see PDF appendix* |
 