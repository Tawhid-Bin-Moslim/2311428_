# Software Requirements Specification (SRS) — ApartmentCare
 
| Field | Value |
|---|---|
| Product | Apartment Building Management System (ApartmentCare) |
| Version | MVP + Beta |
| Releases | MVP — Mid-term, Beta — Final |
| Status | Updated to match the final project report |
| Related docs | [Product Requirements Document (PRD)](01-prd.md), [Technical Design Document (TDD)](03-tdd.md) |
 
Every requirement has a **Release** column: **MVP** is built for the mid-term; **Beta** is added for the final. The **Status** column shows what was delivered: **Done**, **Partial** or **Not done**.
 
**Documents in this set**
 
| Short form | Full form | Purpose | File |
|---|---|---|---|
| PRD | Product Requirements Document | What we build and why | [01-prd.md](01-prd.md) |
| SRS | Software Requirements Specification | Exact requirements, permissions and acceptance criteria (this document) | [02-srs.md](02-srs.md) |
| TDD | Technical Design Document | How we build it: architecture, data model and API | [03-tdd.md](03-tdd.md) |
 
## 1. Introduction
 
### 1.1 Purpose
This document defines the functional and non-functional requirements for ApartmentCare. The MVP covers maintenance requests and building announcements. The Beta adds JWT authentication, the roles Admin, Building Manager and Resident (plus Super Admin), backend-enforced RBAC with building-level data isolation, flats and occupancy management, a maintenance workflow, and an Admin dashboard.
 
### 1.2 Scope
- **MVP:** a locally running React + TypeScript frontend and FastAPI REST API backed by PostgreSQL. Maintenance requests and announcements can be created, viewed, updated and, where applicable, deleted. The MVP is a controlled demonstration and does not yet provide complete user authentication.
- **Beta:** authenticated users receive permissions based on their role, building and record ownership. Admins manage buildings, Manager accounts and users; Building Managers run their building; Residents use their own apartment, maintenance and announcement pages. The application is deployed.
- **Out of scope:** public self-registration, visitor records, expense records, security-guard, maintenance-staff and committee-member roles, shared groups with member permissions, bills and online payments, smart locks, CCTV integration, native mobile apps, AI features, and notifications by SMS or email.
- **Planned but not delivered:** session list and revoke, profile update, failed-login lockout, Admin overview statistics, ban with reason and bulk ban, content moderation, audit log, security view and CSV export (see the status column in section 3).
### 1.3 Definitions
 
| Term | Meaning |
|---|---|
| CRUD | Create, Read, Update, Delete |
| REST | An API style using HTTP methods to work with resources |
| Resident | An owner or tenant living in a flat; the "normal user" of the system |
| Building Manager | The person managing one assigned building |
| Admin | System-wide administrator who manages buildings, Managers and users |
| Super Admin | Highest-privilege administrator (see FR-37) |
| Flat ID | 3-digit code: first digit is the floor, last two digits identify the flat letter (for example 904); unique within a building |
| Occupancy | The link between a Resident and a flat, with type Owner or Tenant and a move-in date |
| RBAC | Role-Based Access Control: access depends on a user's role |
| Building-level isolation | A Building Manager can reach only the data of the assigned building |
| JWT | JSON Web Token used to authenticate API requests |
| Access token | Short-lived JWT (30 minutes) sent with each API request |
| Refresh token | Longer-lived token used only to obtain a new access token; rotated on each use |
| Deactivation (ban) | Setting an account to Inactive so it is rejected on every protected request |
| API | Application Programming Interface |
| MVP / Beta | Mid-term release / final release |
 
## 2. Overall description
 
### 2.1 System context
 
```mermaid
flowchart LR
    User[Admin, Building Manager or Resident] --> FE[React + TypeScript Frontend on Vercel]
    FE -->|JSON over HTTPS, Bearer token| API[FastAPI REST API on Render]
    API --> DB[(Supabase PostgreSQL)]
```
 
The frontend calls the backend API. The backend validates requests, applies business rules, checks identity, role, building and ownership in the Beta release, and reads or writes data in PostgreSQL. In the MVP everything runs locally.
 
### 2.2 Users and roles
 
| Role | Release | Description |
|---|---|---|
| Demo operator / client | MVP | Uses the controlled local demonstration; full role enforcement is not yet enabled |
| Guest (not logged in) | Beta | Can open the login page only; cannot register and cannot reach any data |
| Resident | Beta | Views own apartment, submits and tracks own maintenance requests, reads announcements of the own building |
| Building Manager | Beta | Manages residents, flats and occupancy, maintenance requests and announcements of the assigned building; views building information |
| Admin | Beta | Registers buildings, creates Manager accounts, manages users and roles, activates or deactivates accounts; does not run daily building operations |
| Super Admin | Beta | Highest-privilege administrator; extra rights described in FR-37 |
 
In the Beta, each account has exactly one role. The backend checks permissions on every protected request. The frontend may hide unavailable actions for usability, but frontend visibility is not a security boundary.
 
### 2.3 Use cases
 
**MVP**
- Create, list, view, update, and delete maintenance requests.
- Create, list, update, and delete building announcements.
- Check backend health and inspect interactive API documentation.
**Beta**
- Log in with role, ID, email and password; refresh the session; log out.
- Resident: view own apartment, submit a maintenance request, track its status, read announcements.
- Building Manager: create resident accounts and assign flats, filter and update maintenance requests, publish announcements.
- Admin: register buildings, create Manager accounts, search users, change roles, deactivate accounts.
- Reject unauthorized requests with appropriate HTTP status codes.
### 2.4 Constraints
- C-1: Frontend uses React with TypeScript.
- C-2: Backend uses Python and FastAPI.
- C-3: PostgreSQL (hosted on Supabase) is the persistent database.
- C-4: Frontend-backend communication uses REST endpoints and JSON.
- C-5: API routes use the `/api` prefix; business routes use `/api/v1`.
- C-6: The MVP runs locally; the Beta is deployed (frontend on Vercel, API on Render, database on Supabase).
- C-7: Beta authorization must be enforced on the backend.
- C-8: Secrets and database credentials must not be committed to source control.
- C-9: The access token lifetime is 30 minutes. The course assignment suggests 15 minutes; 30 was chosen deliberately because residents and managers use short, occasional sessions and the refresh token limits the risk.
### 2.5 Assumptions
- A-1: The system manages several buildings; each building has one currently assigned Building Manager.
- A-2: Accounts are created by an Admin (Manager accounts) or a Building Manager (Resident accounts). There is no public sign-up.
- A-3: A Flat ID is unique within a building, not across the whole system; a Resident is identified by building and account as well as Flat ID.
- A-4: The application has low traffic and is intended for course assessment; free-tier hosting may be slow after idle time.
- A-5: Only the fields listed in this SRS are required for the initial releases.
## 3. Functional requirements
 
### 3.1 Maintenance requests — MVP
 
| ID | Requirement | Release | Story | Status |
|---|---|---|---|---|
| FR-01 | The system shall create a maintenance request with a title, description, location and priority (Low, Medium or High). | MVP | US-01 | Done |
| FR-02 | The system shall list maintenance requests, newest first. | MVP | US-02 | Done |
| FR-03 | The system shall return one maintenance request by ID. | MVP | US-02 | Done |
| FR-04 | The system shall update the request's permitted fields and status. | MVP | US-03 | Done |
| FR-05 | The system shall delete a maintenance request in the controlled MVP demonstration. | MVP | US-03 | Done |
| FR-06 | A new request shall have status `Pending` and a creation timestamp. | MVP | US-01 | Done |
| FR-07 | The system shall validate required fields and reject invalid input with `422`. | MVP | US-01, US-05 | Done |
| FR-08 | The system shall return `404` when a requested maintenance ID does not exist. | MVP | US-02 | Done |
 
### 3.2 Building announcements — MVP
 
| ID | Requirement | Release | Story | Status |
|---|---|---|---|---|
| FR-09 | The system shall create an announcement with a title, description, category and optional expiry date. | MVP | US-04 | Done |
| FR-10 | The system shall list announcements newest first and return an announcement by ID. | MVP | US-04 | Done |
| FR-11 | The system shall update or delete an announcement in the controlled MVP demonstration. | MVP | US-04 | Done |
| FR-12 | The system shall reject an announcement with a missing title or description with `422`. | MVP | US-04, US-05 | Done |
 
### 3.3 Health, API documentation and frontend — MVP
 
| ID | Requirement | Release | Story | Status |
|---|---|---|---|---|
| FR-13 | The system shall expose `GET /api/health` returning `{"status":"ok"}` when the backend is running. | MVP | US-06 | Done |
| FR-14 | The system shall expose interactive API documentation at `/api/docs`. | MVP | US-06 | Done |
| FR-15 | The frontend shall call the backend REST API and show success, loading and error states for core workflows. | MVP | US-07 | Done |
 
### 3.4 Authentication and sessions — Beta
 
| ID | Requirement | Release | Story | Status |
|---|---|---|---|---|
| FR-16 | The system shall let a user log in by choosing a role and entering User ID, email and password. The backend shall verify the real role, ID, email and password in the database; the role selected in the login form grants nothing. | Beta | US-08 | Done |
| FR-17 | The system shall store every password only as an Argon2 hash and shall never log or return a password or hash. | Beta | US-08 | Done |
| FR-18 | The system shall issue a signed JWT access token that expires after 30 minutes. | Beta | US-08 | Done |
| FR-19 | The system shall verify signature, expiry, account existence and active status of the access token on every protected request and return `401` for an invalid or expired token. | Beta | US-08, US-18 | Done |
| FR-20 | Accounts shall be created only by an Admin (Manager accounts) or a Building Manager or Admin (Resident accounts); there shall be no public sign-up. | Beta | US-12, US-15 | Done |
| FR-21 | The system shall issue a refresh token at login and rotate it on every refresh; an already-used refresh token shall be rejected with `401`. | Beta | US-09 | Done |
| FR-22 | The system shall invalidate the session (revoke the refresh token) on logout. | Beta | US-09 | Done |
| FR-23 | The system shall let an Admin or Building Manager change their password only after supplying the current password. | Beta | US-08 | Done |
| FR-24 | The system shall return the authenticated user's ID, name, email, role and building without a password or hash. | Beta | US-08 | To confirm |
| FR-25 | The system shall let a user list and revoke their active sessions. | Beta | — | Not done |
| FR-26 | The system shall let a user update their own profile. | Beta | — | Not done |
| FR-27 | The system shall track failed logins and lock an account after repeated failures. | Beta | — | Not done |
 
### 3.5 Roles, permissions and data isolation — Beta
 
| ID | Requirement | Release | Story | Status |
|---|---|---|---|---|
| FR-28 | The system shall support the roles Admin, Building Manager and Resident (and Super Admin); every account shall have exactly one role. | Beta | US-18 | Done |
| FR-29 | The backend shall check the caller's role for every protected operation through a reusable authorization dependency. | Beta | US-18 | Done |
| FR-30 | A Building Manager shall read and change only data of the building assigned to them. | Beta | US-14 | Done |
| FR-31 | A Resident shall read only their own personal, apartment and maintenance records and shall not see another Resident's private data. | Beta | US-10 | Done |
| FR-32 | Only the Building Manager of the building shall change a maintenance request's status or assignment; a Resident shall receive `403`. | Beta | US-11, US-13 | Done |
| FR-33 | The system shall return `403` when an authenticated user lacks permission for an action. | Beta | US-18 | Done |
| FR-34 | An Admin shall not be able to change their own role. | Beta | US-16 | Done |
| FR-35 | An Admin shall not be able to ban (deactivate) another Admin. | Beta | US-17 | Done |
| FR-36 | The system shall reject a deactivated (banned) user on the very next request. | Beta | US-17 | Done |
| FR-37 | The system shall provide a Super Admin role with **[describe the extra rights of Super Admin]**. | Beta | US-16 | Done |
 
### 3.6 Admin dashboard — Beta
 
| ID | Requirement | Release | Story | Status |
|---|---|---|---|---|
| FR-38 | An Admin shall list, search and filter user accounts and see role, building, status and creation date. | Beta | US-16 | Done |
| FR-39 | An Admin shall change the role of a user. | Beta | US-16 | Done |
| FR-40 | An Admin shall view and manage Resident accounts building by building. | Beta | US-15 | Done |
| FR-41 | An Admin shall register, update, activate and deactivate buildings and assign or reassign a Building Manager. | Beta | US-15 | Done |
| FR-42 | An Admin shall create Manager accounts, activate or deactivate Manager and Resident accounts, and start a password reset (never view a password). | Beta | US-15, US-17 | Done |
| FR-43 | The system shall show a user detail view with the user's records and sessions. | Beta | — | Partial |
| FR-44 | The system shall show Admin overview statistics (buildings, Managers, Residents, active accounts). | Beta | — | Not done |
| FR-45 | The system shall support ban and unban with a reason, including bulk actions. | Beta | — | Not done |
| FR-46 | The system shall record an activity (audit) log with filters. | Beta | — | Not done |
| FR-47 | The system shall show a security view of failed logins by IP and by account. | Beta | — | Not done |
| FR-48 | The system shall export data as CSV respecting the active filters. | Beta | — | Not done |
| FR-49 | The system shall support content moderation. | Beta | — | Not done |
 
Ban is implemented as account deactivation (status Inactive). A reason field and bulk ban are not implemented.
 
### 3.7 Building Manager features — Beta
 
| ID | Requirement | Release | Story | Status |
|---|---|---|---|---|
| FR-50 | A Building Manager shall create, view, update and deactivate Resident accounts in the assigned building. | Beta | US-12 | Done |
| FR-51 | A Building Manager shall register and update flats, assign Residents to flats, set Owner or Tenant occupancy and keep occupancy history. | Beta | US-12 | Done |
| FR-52 | A Building Manager shall record the flat owner's name, address and phone for a Tenant. | Beta | US-12 | Done |
| FR-53 | The system shall build a Flat ID from the floor number and flat letter (for example 904 for the 9th floor, flat D), unique within a building. | Beta | US-12 | Done |
| FR-54 | A Building Manager shall view all maintenance requests of the building, filter by status and priority, assign work, update the status and mark requests completed. | Beta | US-13 | Done |
| FR-55 | A Building Manager shall create, edit, schedule, publish and delete announcements of the building. | Beta | US-04 | Done |
| FR-56 | A Building Manager shall view the assigned building's information (name, address, floors, flats) read-only. | Beta | US-14 | Done |
 
### 3.8 Resident features — Beta
 
| ID | Requirement | Release | Story | Status |
|---|---|---|---|---|
| FR-57 | A Resident shall view their own apartment (building, flat, floor, occupancy type, move-in date) and, as a Tenant, the owner's name, address and phone. | Beta | US-10 | Done |
| FR-58 | A Resident shall submit a maintenance request; the request shall be linked to the Resident and the building. | Beta | US-01, US-10 | Done |
| FR-59 | A Resident shall view only their own requests and track the status Pending, In Progress or Completed. | Beta | US-10, US-11 | Done |
| FR-60 | A Resident shall read announcements of their own building and shall not create, edit or delete them. | Beta | US-04 | Done |
 
### 3.9 Validation rules
 
| Field | Rule | Release |
|---|---|---|
| Maintenance title | Required; 1–150 characters after trimming | MVP |
| Maintenance description | Required; 1–2000 characters | MVP |
| Maintenance location | Required; e.g. flat number or common area, up to 100 characters | MVP |
| Maintenance priority | `Low`, `Medium`, `High` | MVP/Beta |
| Maintenance status | `Pending`, `In Progress`, `Completed` | MVP/Beta |
| Announcement title | Required; 1–150 characters | MVP |
| Announcement description | Required; 1–3000 characters | MVP |
| Announcement category | General, Maintenance, Water interruption, Electricity interruption, Emergency, Community | MVP/Beta |
| Announcement status | `Draft`, `Published`, `Expired`; expiry date optional | Beta |
| Login role | One of Admin, Building Manager, Resident | Beta |
| User ID | Admin: 2 digits; Resident: 3-digit Flat ID; Building Manager: 4 digits | Beta |
| Email | Valid email format and unique per account | Beta |
| Password | Minimum 8 characters; stored as an Argon2 hash | Beta |
| Occupancy type | `Owner` or `Tenant`; owner name, address and phone for a Tenant | Beta |
| Flat ID | Floor digit followed by two digits for the flat letter; unique within a building | Beta |
| Account status | `Active` or `Inactive` | Beta |
 
### 3.10 Maintenance request states
 
```mermaid
stateDiagram-v2
    [*] --> Pending: Resident submits request
    Pending --> InProgress: Manager starts or assigns work
    InProgress --> Completed: Manager marks completed
```
 
The MVP may update status through the controlled API. In the Beta, only the Building Manager of the building can change the status; Residents can only read it.
 
### 3.11 Permission matrix — Beta
 
Values: **Yes**, **No**, **Own** (only own records) or **Building** (only the assigned building).
 
| Action | Guest | Resident | Building Manager | Admin |
|---|---|---|---|---|
| Log in | Yes | Yes | Yes | Yes |
| Refresh session and log out | No | Yes | Yes | Yes |
| Change password | No | No | Yes | Yes |
| Register or update buildings | No | No | No | Yes |
| Create and assign Manager accounts | No | No | No | Yes |
| Manage users and roles (system level) | No | No | No | Yes |
| Activate or deactivate accounts | No | No | Building (residents) | Yes |
| Create and update Resident accounts | No | No | Building | Yes (view, update) |
| Manage flats and occupancy | No | No | Building | Yes (view) |
| View own apartment | No | Own | No | No |
| Create maintenance request | No | Own | No | No |
| View maintenance requests | No | Own | Building | No (not operational) |
| Update maintenance status or assignment | No | No | Building | No |
| Read announcements | No | Building | Building | No |
| Create, edit, delete announcements | No | No | Building | No |
| View building information | No | No | Building (read only) | Yes |
| Use a disallowed protected endpoint | No | No | No | No |
 
`Yes` applies only to authenticated users in the Beta. The implementation checks role and, where applicable, building and ownership. An Admin cannot change their own role or deactivate another Admin, and cannot read passwords.
 
### 3.12 Status codes
 
| Case | Code | Release |
|---|---|---|
| Resource created | `201 Created` | MVP |
| Read or update succeeded | `200 OK` | MVP |
| Deleted successfully | `204 No Content` | MVP |
| Invalid request data | `422 Unprocessable Entity` | MVP |
| Resource not found | `404 Not Found` | MVP |
| Missing, invalid or expired token; wrong credentials | `401 Unauthorized` | Beta |
| Authenticated but forbidden action; deactivated account | `403 Forbidden` | Beta |
| Duplicate email or Flat ID, or conflicting record | `409 Conflict` | Beta |
| Unexpected server error | `500 Internal Server Error` | MVP |
 
## 4. Non-functional requirements
 
| ID | Category | Requirement | Release | Status |
|---|---|---|---|---|
| NFR-01 | Performance | Typical core API requests should respond within 1 second in the local demo, excluding slow network or database startup. | MVP | Done |
| NFR-02 | Persistence | Maintenance and announcement data shall remain stored after the backend restarts. | MVP | Done |
| NFR-03 | Usability | Core pages shall provide clear labels and visible success and error feedback. | MVP | Done |
| NFR-04 | Compatibility | The frontend shall work in a current desktop browser. | MVP | Done |
| NFR-05 | Maintainability | Backend routes, schemas, models and business logic shall be separated into understandable modules. | MVP | Done |
| NFR-06 | API documentation | FastAPI shall expose request and response schemas through `/api/docs`. | MVP | Done |
| NFR-07 | Security | Database credentials and secret keys shall be stored in environment variables, not in Git. | MVP | Done (repository scan still to be verified) |
| NFR-08 | Security | API input shall be validated on the backend; frontend validation alone is insufficient. | MVP | Done |
| NFR-09 | Security | Error responses shall not expose database credentials, passwords or stack traces. | MVP | Done |
| NFR-10 | Security | Passwords shall be hashed with Argon2. | Beta | Done |
| NFR-11 | Authorization | Every protected operation shall enforce role, building and ownership rules on the server. | Beta | Done |
| NFR-12 | Privacy | Users shall receive only the records their role, building and ownership permit them to access. | Beta | Done |
| NFR-13 | Testability | Core API routes and role restrictions shall have automated tests. | Beta | Partial — 28 backend tests (resident lifecycle and access lists); authentication and RBAC rules are also tested manually |
| NFR-14 | Deployability | The Beta shall be deployed and have documented setup instructions. | Beta | Done — frontend on Vercel, API on Render, database on Supabase |
| NFR-15 | Security | CORS shall allow only the frontend origin. | Beta | Done |
| NFR-16 | Security | Repeated failed logins shall be detected and limited (brute-force protection). | Beta | Not done |
 
## 5. Acceptance criteria
 
### MVP
 
**AC-01 Create maintenance request (FR-01, FR-06)**
- Given a valid title, description, location and priority,
- When the client sends `POST /api/v1/maintenance-requests`,
- Then the response is `201`, the request has an ID, status `Pending` and a creation timestamp.
**AC-02 Validate maintenance request (FR-07)**
- Given a request body with a missing title,
- When the client submits the request,
- Then the API returns `422` and identifies the invalid field.
**AC-03 List and view maintenance requests (FR-02, FR-03, FR-08)**
- Given a maintenance request exists,
- When the client lists requests or requests its ID,
- Then the API returns `200` with the corresponding record; an unknown ID returns `404`.
**AC-04 Update and delete maintenance request (FR-04, FR-05)**
- Given a request exists,
- When the client updates a permitted field, the API returns `200` with the changed record.
- When the client deletes it, the API returns `204`; a later lookup returns `404`.
**AC-05 Announcements (FR-09–FR-12)**
- Given a valid title and description,
- When the client creates an announcement, the API returns `201`.
- Listing announcements returns the new one newest first.
- An announcement without a title or description returns `422`.
**AC-06 Health and API docs (FR-13, FR-14)**
- `GET /api/health` returns `200` and `{"status":"ok"}`.
- `/api/docs` displays the available API endpoints and schemas.
**AC-07 Frontend integration (FR-15)**
- A user can complete the main maintenance and announcement workflows through the React frontend.
- API failures are shown as readable feedback rather than silently ignored.
### Beta
 
**AC-08 Login and role check (FR-16, FR-17)**
- A valid user can log in and reach the dashboard of their role.
- A Resident who selects the Admin role in the login form is refused, because the backend checks the real role.
- API responses never include a password or password hash.
**AC-09 Token expiry and tampering (FR-18, FR-19)**
- An access token older than 30 minutes receives `401`.
- A token whose payload was edited fails signature verification and receives `401`.
**AC-10 Refresh and logout (FR-21, FR-22)**
- A refresh request returns a new token pair and revokes the old refresh token.
- Sending the old refresh token again returns `401`.
- After logout, the refresh token cannot be used to obtain a new access token.
**AC-11 Role enforcement (FR-29, FR-32, FR-33)**
- A Resident who tries to change a maintenance request status receives `403`.
- Permission checks occur in FastAPI even if a client manually sends the request.
**AC-12 Resident privacy (FR-31, FR-59)**
- Resident A can view their own maintenance request.
- Resident B cannot read or update Resident A's request by guessing its ID; the API returns `403` or `404`.
**AC-13 Building isolation (FR-30)**
- A Building Manager of building 1 who requests a record of building 2 is denied.
**AC-14 Account rules (FR-34, FR-35, FR-36)**
- An Admin cannot change their own role and cannot deactivate another Admin.
- A deactivated user's next request is rejected.
**AC-15 Residents, flats and occupancy (FR-50–FR-53)**
- A Building Manager can create a Resident account, assign a vacant flat and set Owner or Tenant occupancy, with owner details for a Tenant.
- The Resident can then log in and see the apartment.
**AC-16 Maintenance workflow (FR-54, FR-58, FR-59)**
- A Resident submits a request and sees it as Pending.
- The Building Manager filters by status and priority, moves it to In Progress and then Completed.
- The Resident sees each new status.
**AC-17 Announcements (FR-55, FR-60)**
- A Building Manager publishes an announcement; Residents of the same building can read it.
- A Resident who tries to create, edit or delete an announcement receives `403`.
**AC-18 Admin user management (FR-38, FR-39, FR-41, FR-42)**
- An Admin can search users, change a role, register a building, create a Manager account and deactivate an account.
**AC-19 Test coverage (NFR-13)**
- Automated tests cover the resident lifecycle and access lists (28 tests passing); manual tests cover authentication, token and RBAC rules.
## 6. Traceability
 
| Story | Requirements | Endpoint (see [TDD, section 6](03-tdd.md#6-rest-api-design)) | Release |
|---|---|---|---|
| US-01 | FR-01, FR-06, FR-07, FR-58 | `POST /api/v1/maintenance-requests` (MVP); `POST /api/v1/resident/maintenance` (Beta) | MVP/Beta |
| US-02 | FR-02, FR-03, FR-08 | `GET /api/v1/maintenance-requests`, `GET /api/v1/maintenance-requests/{id}` | MVP |
| US-03 | FR-04, FR-05 | `PATCH` / `DELETE /api/v1/maintenance-requests/{id}` | MVP |
| US-04 | FR-09–FR-12, FR-55, FR-60 | `/api/v1/announcements` (MVP); `/api/v1/manager/announcements`, `GET /api/v1/resident/announcements` (Beta) | MVP/Beta |
| US-05 | FR-07, FR-12 | All endpoints (validation and error format) | MVP |
| US-06 | FR-13, FR-14 | `GET /api/health`, `/api/docs` | MVP |
| US-07 | FR-15 | React frontend calling the core endpoints | MVP |
| US-08 | FR-16–FR-19, FR-23, FR-24 | `POST /api/v1/auth/login`, `POST /api/v1/auth/change-password` | Beta |
| US-09 | FR-21, FR-22 | `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout` | Beta |
| US-10 | FR-31, FR-57, FR-59 | `GET /api/v1/resident/apartment`, `GET /api/v1/resident/maintenance` | Beta |
| US-11 | FR-32, FR-59 | `GET /api/v1/resident/maintenance/{id}` | Beta |
| US-12 | FR-20, FR-50–FR-53 | `/api/v1/manager/residents`, `/api/v1/manager/flats`, `/api/v1/manager/occupancies` | Beta |
| US-13 | FR-32, FR-54 | `GET /api/v1/manager/maintenance`, `PATCH /api/v1/manager/maintenance/{id}` | Beta |
| US-14 | FR-30, FR-56 | `GET /api/v1/manager/building` | Beta |
| US-15 | FR-20, FR-40–FR-42 | `/api/v1/admin/buildings`, `/api/v1/admin/managers`, `GET /api/v1/admin/residents` | Beta |
| US-16 | FR-34, FR-37–FR-39 | `GET /api/v1/admin/users`, `PATCH /api/v1/admin/users/{id}/role` | Beta |
| US-17 | FR-35, FR-36, FR-42 | `PATCH /api/v1/admin/users/{id}/status` | Beta |
| US-18 | FR-19, FR-28, FR-29, FR-33 | All protected endpoints | Beta |
| US-19 | NFR-13, AC-19 | Automated and manual tests | Beta |
| US-20 | NFR-14 | Vercel frontend, Render API, Supabase database | Beta |
 