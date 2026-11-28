# Technical Design Document (TDD) — ApartmentCare
 
| Field | Value |
|---|---|
| Product | Apartment Building Management System (ApartmentCare) |
| Version | MVP + Beta |
| Releases | MVP — Mid-term, Beta — Final |
| Status | Updated to match the final project report |
| Related docs | [Product Requirements Document (PRD)](01-prd.md), [Software Requirements Specification (SRS)](02-srs.md) |
 
Sections and tables are marked **MVP** or **Beta**. The MVP parts were built for the mid-term; the Beta extends the same application for the final.
 
**Documents in this set**
 
| Short form | Full form | Purpose | File |
|---|---|---|---|
| PRD | Product Requirements Document | What we build and why | [01-prd.md](01-prd.md) |
| SRS | Software Requirements Specification | Exact requirements, permissions and acceptance criteria | [02-srs.md](02-srs.md) |
| TDD | Technical Design Document | How we build it: architecture, data model and API (this document) | [03-tdd.md](03-tdd.md) |
 
## 1. Overview
 
- **MVP:** a React + TypeScript frontend calls a FastAPI REST API. PostgreSQL stores maintenance requests and announcements. The application runs locally for the mid-term demonstration.
- **Beta:** the same app gains login with JWT access and refresh tokens, the roles Admin, Building Manager and Resident (plus Super Admin), server-side role, building and ownership checks, buildings, flats and occupancies, a maintenance workflow, and an Admin dashboard. It is deployed: frontend on Vercel, API on Render, database on Supabase.
- **Design principle:** keep the architecture simple enough for a course project. No microservices, AI features, or complex infrastructure are used.
## 2. Tech stack
 
| Layer | Choice | Why | Release |
|---|---|---|---|
| Frontend | React + TypeScript | Required course stack; typed components and API models | MVP |
| Frontend build tool | Vite (recommended) | Simple local development server and build workflow | MVP |
| Backend API | FastAPI | Python REST API, request validation, dependency injection for RBAC and OpenAPI docs | MVP |
| Validation / schemas | Pydantic | Validate JSON request and response data | MVP |
| ORM | SQLAlchemy 2.x | Maps Python models to PostgreSQL tables; parameterised queries | MVP |
| Database | PostgreSQL hosted on Supabase | Persistent relational storage and foreign-key constraints | MVP |
| API client | Browser `fetch` or a small shared API service | Avoid duplicated HTTP logic; one place to handle `401` and refresh | MVP |
| Authentication | JWT access token (30 minutes) plus rotating refresh token | Short-lived, revocable sessions | Beta |
| Password hashing | Argon2 (for example through `pwdlib`) | Never store plaintext passwords | Beta |
| Authorization | FastAPI dependencies for roles, building scope and ownership | Enforce permission checks on the backend | Beta |
| Testing | `pytest` and FastAPI `TestClient`; manual security tests | Verify API behavior and access control | Beta |
| Configuration | Environment variables and `.env` locally | Keep secrets out of source control | MVP |
| Deployment | Vercel (frontend), Render (API), Supabase (database) | Free tiers, Git-based deploys | Beta |
 
## 3. Architecture
 
```mermaid
flowchart LR
    U[Browser / User] --> FE[React + TypeScript on Vercel]
    FE -->|REST + JSON, Bearer token| API[FastAPI on Render]
    API --> S[Service / Business Rules]
    S --> ORM[SQLAlchemy]
    ORM --> DB[(Supabase PostgreSQL)]
    API -. Beta: auth and permission dependencies .-> AUTH[Authentication / RBAC]
    AUTH -. checks each protected request .-> API
```
 
The frontend never connects directly to PostgreSQL. All data access goes through FastAPI. The backend validates input, applies business rules, checks Beta permissions, and persists data using the ORM.
 
### 3.1 Request flow — MVP
 
```mermaid
sequenceDiagram
    participant C as React Client
    participant R as FastAPI Router
    participant S as Pydantic Schema
    participant V as Service
    participant D as PostgreSQL
    C->>R: POST /api/v1/maintenance-requests
    R->>S: Validate request body
    S-->>R: Valid data or 422
    R->>V: Create request
    V->>D: INSERT maintenance_request
    D-->>V: New record and ID
    V-->>R: Created record
    R-->>C: 201 JSON response
```
 
### 3.2 Authentication and permission flow — Beta
 
```mermaid
sequenceDiagram
    participant C as React Client
    participant A as Auth / Protected API
    participant P as Permission Dependency
    participant D as PostgreSQL
    C->>A: Login (role, user ID, email, password)
    A->>D: Find account, check real role, verify Argon2 hash
    A-->>C: Access token (30 min) and refresh token
    C->>A: Protected request + Bearer access token
    A->>P: Verify token, load user, check active, check role
    P->>D: Apply building / ownership filter in the query
    P-->>A: Allow (403 or 401 if rejected)
    A->>D: Perform permitted operation
    A-->>C: JSON response
    C->>A: Refresh (when access token expired)
    A->>D: Revoke old refresh token, store new one
    A-->>C: New token pair
```
 
## 4. Project structure
 
The following is the recommended structure. Keep the repository's actual folder names where they differ.
 
```text
repository/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── dependencies/
│   │   │   ├── auth.py            # token check, current user, active check
│   │   │   └── permissions.py     # role, building and ownership checks
│   │   ├── maintenance/
│   │   │   ├── router.py
│   │   │   ├── schemas.py
│   │   │   ├── models.py
│   │   │   └── service.py
│   │   ├── announcements/
│   │   │   ├── router.py
│   │   │   ├── schemas.py
│   │   │   ├── models.py
│   │   │   └── service.py
│   │   ├── auth/                  # Beta: login, refresh, logout, change password
│   │   ├── users/                 # Beta: accounts, roles, status
│   │   ├── buildings/             # Beta
│   │   ├── flats/                 # Beta: flats
│   │   └── occupancies/           # Beta: resident-to-flat links
│   ├── tests/
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/                 # admin, manager and resident pages
│   │   ├── layouts/
│   │   ├── services/
│   │   │   └── api.ts             # API client with one refresh retry on 401
│   │   ├── types/
│   │   └── App.tsx
│   └── package.json
└── docs/
    ├── 01-prd.md
    ├── 02-srs.md
    └── 03-tdd.md
```
 
### 4.1 Backend responsibilities
 
- `main.py`: create the FastAPI app, register routers, configure CORS, API docs and health check.
- `database.py`: create the SQLAlchemy engine and provide a database session per request.
- `models.py`: define database tables and relationships.
- `schemas.py`: define Pydantic request/response schemas.
- `router.py`: define HTTP paths, status codes and dependencies.
- `service.py`: implement business rules and database operations.
- `dependencies/auth.py`: verify the access token, load the user, reject inactive accounts.
- `dependencies/permissions.py`: reusable role, building and ownership checks.
- `tests/`: API tests, validation tests and permission tests.
The router should not contain large blocks of business logic. It should validate the request, call a service function, and return a response.
 
### 4.2 Frontend responsibilities
 
- `pages/`: one set of pages per role (Admin, Building Manager, Resident) matching the sidebars in the SRS.
- `services/api.ts`: attaches the access token, retries once after a refresh on `401`, and clears the session when refresh fails.
- Route guards hide pages by role for usability only; the backend is the authority.
## 5. Data model
 
### 5.1 `maintenance_request` table — MVP
 
| Column | Type | Rules |
|---|---|---|
| `id` | integer | Primary key, auto-increment |
| `title` | varchar(150) | Not null |
| `description` | varchar(2000) | Not null |
| `location` | varchar(100) | Not null |
| `priority` | varchar(10) | `Low`, `Medium` or `High`; not null |
| `status` | varchar(20) | Not null, default `Pending` |
| `created_at` | timestamp with time zone | Not null |
| `updated_at` | timestamp with time zone | Not null |
 
### 5.2 `announcement` table — MVP
 
| Column | Type | Rules |
|---|---|---|
| `id` | integer | Primary key, auto-increment |
| `title` | varchar(150) | Not null |
| `description` | varchar(3000) | Not null |
| `category` | varchar(30) | General, Maintenance, Water, Electricity, Emergency or Community |
| `published_at` | timestamp with time zone | Not null |
| `expiry_date` | timestamp with time zone | Nullable |
| `created_at` | timestamp with time zone | Not null |
| `updated_at` | timestamp with time zone | Not null |
 
### 5.3 Beta tables
 
**`app_user`**
 
| Column | Type | Rules |
|---|---|---|
| `id` | integer | Primary key (internal id; separate from the login ID, so several residents can share a flat) |
| `login_id` | varchar(10) | 2-digit Admin ID, 3-digit Flat ID or 4-digit Manager ID; unique per building for residents |
| `full_name` | varchar(100) | Not null |
| `email` | varchar(254) | Unique; normalized to lowercase |
| `phone` | varchar(30) | Nullable |
| `password_hash` | varchar | Argon2 hash; never returned by API |
| `role` | varchar(30) | `admin`, `super_admin`, `building_manager` or `resident` |
| `building_id` | integer | Nullable FK to `building.id` (null for Admin) |
| `is_active` | boolean | Default `true`; `false` means banned or deactivated |
| `created_at` | timestamp with time zone | Not null |
 
**`building`**
 
| Column | Type | Rules |
|---|---|---|
| `id` | integer | Primary key |
| `name` | varchar(100) | Not null |
| `address` | varchar(300) | Not null |
| `total_floors` | integer | Greater than 0 |
| `total_flats` | integer | Greater than 0 |
| `manager_id` | integer | Nullable FK to `app_user.id` (current Manager) |
| `registered_at` | date | Not null |
| `is_active` | boolean | Default `true` |
 
**`flat`**
 
| Column | Type | Rules |
|---|---|---|
| `id` | integer | Primary key |
| `building_id` | integer | FK to `building.id` |
| `floor` | integer | Not null |
| `flat_code` | varchar(5) | Flat ID such as `904`; unique together with `building_id` |
 
**`occupancy`**
 
| Column | Type | Rules |
|---|---|---|
| `id` | integer | Primary key |
| `flat_id` | integer | FK to `flat.id` |
| `resident_id` | integer | FK to `app_user.id` |
| `occupancy_type` | varchar(10) | `Owner` or `Tenant` |
| `move_in_date` | date | Not null |
| `move_out_date` | date | Null while current; keeps history |
| `owner_name`, `owner_address`, `owner_phone` | varchar | Filled for tenants |
 
**`refresh_token`**
 
| Column | Type | Rules |
|---|---|---|
| `id` | integer | Primary key |
| `user_id` | integer | FK to `app_user.id` |
| `token_hash` | varchar | Hash of the token, never the token itself |
| `issued_at`, `expires_at` | timestamp with time zone | Not null |
| `revoked` | boolean | `true` after logout or rotation |
| `replaced_by` | integer | Nullable; next token in the rotation chain |
 
**Additional columns on `maintenance_request` in Beta**
 
| Column | Type | Rules |
|---|---|---|
| `building_id` | integer | FK to `building.id`; set from the caller, not from the request body |
| `resident_id` | integer | Nullable during MVP; FK to `app_user.id` in Beta |
| `assigned_to` | varchar(100) | Nullable; work assignment recorded by the Manager |
| `manager_note` | text | Nullable |
| `completed_at` | timestamp with time zone | Nullable |
 
**Additional columns on `announcement` in Beta**
 
| Column | Type | Rules |
|---|---|---|
| `building_id` | integer | FK to `building.id` |
| `created_by` | integer | FK to `app_user.id` (Manager) |
| `status` | varchar(15) | `Draft`, `Published` or `Expired` |
 
```mermaid
erDiagram
    BUILDING ||--o{ FLAT : contains
    BUILDING ||--o{ APP_USER : has
    BUILDING ||--o{ MAINTENANCE_REQUEST : receives
    BUILDING ||--o{ ANNOUNCEMENT : publishes
    FLAT ||--o{ OCCUPANCY : has
    APP_USER ||--o{ OCCUPANCY : lives_in
    APP_USER ||--o{ MAINTENANCE_REQUEST : submits
    APP_USER ||--o{ ANNOUNCEMENT : creates
    APP_USER ||--o{ REFRESH_TOKEN : owns
    APP_USER {
        int id PK
        string login_id
        string email
        string role
        int building_id FK
        boolean is_active
    }
    BUILDING {
        int id PK
        string name
        int manager_id FK
        boolean is_active
    }
    FLAT {
        int id PK
        int building_id FK
        string flat_code
    }
    OCCUPANCY {
        int id PK
        int flat_id FK
        int resident_id FK
        string occupancy_type
    }
    MAINTENANCE_REQUEST {
        int id PK
        string title
        string priority
        string status
        int building_id FK
        int resident_id FK
    }
    ANNOUNCEMENT {
        int id PK
        string title
        string status
        int building_id FK
        int created_by FK
    }
    REFRESH_TOKEN {
        int id PK
        int user_id FK
        boolean revoked
    }
```
 
**How key ideas are stored.** *Roles:* one `role` value per user. *Bans:* `is_active = false`, checked on every request. *Sessions:* one `refresh_token` row per issued token; rotation marks the old row revoked and links it to the new one. *Building membership:* `app_user.building_id` and the `occupancy` table, which also keeps history. *Activity log:* not stored, because the audit log is not implemented.
 
Indexes should be added to frequently filtered columns such as maintenance status, priority, creation time, `building_id`, `resident_id`, and `email` where needed.
 
### 5.4 Request and response schemas
 
| Schema | Used for | Main fields | Release |
|---|---|---|---|
| `MaintenanceCreate` | Create request | `title`, `description`, `location`, `priority` | MVP |
| `MaintenanceUpdate` | Update request | Optional editable fields and `status` | MVP |
| `MaintenanceRead` | Maintenance response | All public maintenance fields and timestamps | MVP |
| `AnnouncementCreate` | Create announcement | `title`, `description`, `category`, `expiry_date?` | MVP |
| `AnnouncementUpdate` | Update announcement | Optional `title`, `description`, `category`, `expiry_date` | MVP |
| `AnnouncementRead` | Announcement response | Announcement fields and timestamps | MVP |
| `LoginRequest` | Log in | `role`, `login_id`, `email`, `password` | Beta |
| `TokenPair` | Login and refresh response | `access_token`, `refresh_token`, `token_type` | Beta |
| `RefreshRequest` | Refresh | `refresh_token` | Beta |
| `ChangePassword` | Change password | `current_password`, `new_password` | Beta |
| `UserRead` | User response | `id`, `login_id`, `full_name`, `email`, `role`, `building_id`, `is_active` | Beta |
| `UserRoleUpdate` | Admin role change | `role` | Beta |
| `UserStatusUpdate` | Activate or deactivate | `is_active` | Beta |
| `BuildingCreate` / `BuildingRead` | Register and show buildings | `name`, `address`, `total_floors`, `total_flats`, `manager_id?` | Beta |
| `ResidentCreate` | Manager creates a resident | `full_name`, `email`, `phone`, `flat_id`, `occupancy_type`, owner details for tenants | Beta |
| `OccupancyUpdate` | Change occupancy | `flat_id`, `occupancy_type`, `move_in_date`, `move_out_date?` | Beta |
| `MaintenanceStatusUpdate` | Manager updates work | `status`, `assigned_to?`, `manager_note?` | Beta |
 
Fields such as `building_id`, `resident_id`, `role` and `created_by` are set by the server from the authenticated user, never taken from a normal client request.
 
## 6. REST API design
 
Base path: `/api/v1`. Request and response bodies use JSON. Exact schema names are reflected in FastAPI's OpenAPI documentation at `/api/docs`.
 
### 6.1 Endpoints — MVP
 
| Method | Path | Purpose | Success | Errors |
|---|---|---|---|---|
| `GET` | `/api/health` | Backend health check | `200` | `500` |
| `POST` | `/api/v1/maintenance-requests` | Create maintenance request | `201` | `422` |
| `GET` | `/api/v1/maintenance-requests` | List maintenance requests | `200` | `422` |
| `GET` | `/api/v1/maintenance-requests/{id}` | View one request | `200` | `404` |
| `PATCH` | `/api/v1/maintenance-requests/{id}` | Update request | `200` | `404`, `422` |
| `DELETE` | `/api/v1/maintenance-requests/{id}` | Delete request in MVP demo | `204` | `404` |
| `POST` | `/api/v1/announcements` | Create announcement | `201` | `422` |
| `GET` | `/api/v1/announcements` | List announcements | `200` | `422` |
| `GET` | `/api/v1/announcements/{id}` | View one announcement | `200` | `404` |
| `PATCH` | `/api/v1/announcements/{id}` | Update announcement | `200` | `404`, `422` |
| `DELETE` | `/api/v1/announcements/{id}` | Delete announcement in MVP demo | `204` | `404` |
 
### 6.2 Endpoints — Beta
 
All endpoints below require authentication unless stated otherwise. Role-based path groups (`/admin`, `/manager`, `/resident`) keep each role's endpoints separate; every group is protected by its own authorization dependency.
 
**Authentication and profile**
 
| Method | Path | Who | Purpose | Success | Errors |
|---|---|---|---|---|---|
| `POST` | `/api/v1/auth/login` | Guest | Log in | `200` | `401`, `403`, `422` |
| `POST` | `/api/v1/auth/refresh` | Holder of a refresh token | Rotate tokens | `200` | `401` |
| `POST` | `/api/v1/auth/logout` | Authenticated user | Revoke the session | `204` | `401` |
| `POST` | `/api/v1/auth/change-password` | Admin, Manager | Change password with current password | `204` | `400`, `401`, `422` |
| `GET` | `/api/v1/users/me` | Authenticated user | View own profile | `200` | `401` |
 
**Admin**
 
| Method | Path | Purpose | Success | Errors |
|---|---|---|---|---|
| `GET` | `/api/v1/admin/users` | List and search users (query: `search`, `role`, `building`) | `200` | `401`, `403` |
| `PATCH` | `/api/v1/admin/users/{id}/role` | Change a user's role | `200` | `400` (own role), `403`, `404` |
| `PATCH` | `/api/v1/admin/users/{id}/status` | Activate or deactivate (ban) | `200` | `403` (another Admin), `404` |
| `POST` | `/api/v1/admin/users/{id}/reset-password` | Start a password reset | `202` | `403`, `404` |
| `POST` | `/api/v1/admin/managers` | Create a Manager account | `201` | `409`, `422` |
| `GET`, `POST`, `PATCH` | `/api/v1/admin/buildings` | List, register and update buildings | `200`, `201` | `403`, `404`, `422` |
| `PATCH` | `/api/v1/admin/buildings/{id}/manager` | Assign or reassign Manager | `200` | `403`, `404` |
| `GET` | `/api/v1/admin/residents` | View residents by building | `200` | `403` |
 
**Building Manager** (all limited to the assigned building)
 
| Method | Path | Purpose | Success | Errors |
|---|---|---|---|---|
| `GET`, `POST`, `PATCH` | `/api/v1/manager/residents` | List, create and update residents; deactivate | `200`, `201` | `403`, `404`, `409`, `422` |
| `GET`, `POST`, `PATCH` | `/api/v1/manager/flats` | View and register flats | `200`, `201` | `403`, `404`, `422` |
| `POST`, `PATCH` | `/api/v1/manager/occupancies` | Assign residents to flats; Owner or Tenant | `201`, `200` | `403`, `404`, `422` |
| `GET` | `/api/v1/manager/maintenance` | List requests (query: `status`, `priority`) | `200` | `403` |
| `PATCH` | `/api/v1/manager/maintenance/{id}` | Update status, assignment, note | `200` | `403`, `404`, `422` |
| `GET`, `POST`, `PATCH`, `DELETE` | `/api/v1/manager/announcements` | Manage announcements | `200`, `201`, `204` | `403`, `404`, `422` |
| `GET` | `/api/v1/manager/building` | View building information | `200` | `403` |
 
**Resident** (all limited to own records)
 
| Method | Path | Purpose | Success | Errors |
|---|---|---|---|---|
| `GET` | `/api/v1/resident/apartment` | View own apartment and, for tenants, owner details | `200` | `403` |
| `GET`, `POST` | `/api/v1/resident/maintenance` | List own requests; submit a request | `200`, `201` | `403`, `422` |
| `GET` | `/api/v1/resident/maintenance/{id}` | View one own request | `200` | `403`, `404` |
| `GET` | `/api/v1/resident/announcements` | Read announcements of own building | `200` | `403` |
 
### 6.3 Example request and response
 
Resident submits a maintenance request (Beta):
 
```http
POST /api/v1/resident/maintenance
Authorization: Bearer <access token>
Content-Type: application/json
```
 
```json
{
  "title": "Water leakage in bathroom",
  "description": "Water is leaking near the sink.",
  "location": "Bathroom, flat 904",
  "priority": "High"
}
```
 
Example success response (`building_id` and `resident_id` come from the token, not the request):
 
```json
{
  "id": 1,
  "title": "Water leakage in bathroom",
  "description": "Water is leaking near the sink.",
  "location": "Bathroom, flat 904",
  "priority": "High",
  "status": "Pending",
  "building_id": 3,
  "resident_id": 12,
  "created_at": "2026-11-20T10:00:00Z",
  "updated_at": "2026-11-20T10:00:00Z"
}
```
 
### 6.4 Error format
 
Use FastAPI's standard validation format for invalid input and a consistent JSON detail for application errors. For example:
 
```json
{ "detail": "Maintenance request not found" }
```
 
| Code | Meaning in ApartmentCare |
|---|---|
| `401` | Missing, invalid or expired token; wrong credentials; invalid or reused refresh token |
| `403` | Wrong role, other building, not the owner, or deactivated account |
| `409` | Duplicate email or Flat ID |
 
Do not return stack traces, SQL statements, credentials or internal configuration in API responses. Login errors do not reveal which field was wrong.
 
### 6.5 API design rules
 
- Use plural resource names and keep business routes under `/api/v1`.
- Use `GET` to read, `POST` to create, `PATCH` to partially update, and `DELETE` to remove resources.
- Validate input on the backend with Pydantic.
- Return `404` for a resource that does not exist; use `403` when an authenticated caller lacks permission for a known operation.
- Use pagination for list endpoints if the record count grows.
- Do not trust a `building_id`, `resident_id`, `role` or `created_by` supplied by a normal client; take it from the authenticated user and validate it against the database.
## 7. Database access
 
- `database.py` creates the SQLAlchemy engine using a `DATABASE_URL` environment variable that points to the Supabase PostgreSQL database.
- A FastAPI dependency yields one database session per request and closes it afterward.
- Table definitions and relationships live in backend models; request/response schemas are separate from ORM models.
- Use ORM parameters rather than building SQL strings from user input.
- Ownership and building rules are part of the query (`WHERE resident_id = :me`, `WHERE building_id = :my_building`), so another user's rows are never loaded.
- Add database constraints for required fields, unique email, unique `(building_id, flat_code)` and positive floor and flat counts.
- The frontend must never connect directly to PostgreSQL or contain database credentials.
## 8. Configuration
 
| Variable | Purpose | Release |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string (Supabase) | MVP |
| `FRONTEND_ORIGIN` | Allowed frontend origin for CORS | MVP |
| `ENVIRONMENT` | Distinguish local development from production | MVP |
| `JWT_SECRET` | Signing key for access tokens | Beta |
| `JWT_ALGORITHM` | Signing algorithm | Beta |
| `ACCESS_TOKEN_MINUTES` | Access-token lifetime: `30` | Beta |
| `REFRESH_TOKEN_DAYS` | Refresh-token lifetime | Beta |
| `VITE_API_URL` (frontend) | API base URL used by the React app | Beta |
 
- Keep local secrets in `.env`, and ensure `.env` is in `.gitignore`.
- Commit `.env.example` with placeholder values only.
- Never commit real passwords, tokens or production connection strings. A repository scan for secrets is still to be verified before submission.
- Configure CORS to allow only the known frontend origin.
## 9. Deployment
 
```mermaid
flowchart LR
    Dev[Developer pushes code] --> GH[GitHub repository]
    GH --> FE[Vercel: React frontend]
    GH --> API[Render: FastAPI]
    API --> DB[(Supabase PostgreSQL)]
    FE -->|HTTPS API requests| API
```
 
- The MVP runs locally for the mid-term demonstration.
- The Beta is deployed: frontend on Vercel, FastAPI on Render, PostgreSQL on Supabase. Pushing to the main branch rebuilds Vercel and Render; changed environment variables need a manual redeploy.
- **Deviation:** the course assignment asks for the backend on Vercel; the API runs on Render and works with the Vercel frontend. This is listed as a limitation in the final report.
- Free-tier Render services may take several seconds to wake up after idle time.
- Environment variables and setup instructions are documented in the repository README, together with instructor demo accounts.
## 10. Authentication and RBAC design — Beta
 
### 10.1 Authentication
 
- Users authenticate through the FastAPI backend with **role, user ID, email and password**. The backend looks up the account and checks the real role; the role chosen in the login form grants nothing.
- Passwords are stored only as Argon2 hashes. The API never returns a password or hash.
- The access token is a signed JWT valid for **30 minutes** (the assignment suggests 15; 30 was chosen deliberately for short, occasional resident and manager sessions). Claims: `sub` (user id), `role`, `iat`, `exp`.
- A **refresh token** is issued at login, stored only as a hash in `refresh_token`, and **rotated** on every refresh: the old token is revoked and linked to the new one. Presenting an old token returns `401`.
- **Logout** revokes the refresh token, so the session cannot be renewed.
- The secret and algorithm come from environment variables.
- Every protected request checks signature, expiry, that the user exists, and that the account is active, so a banned user is rejected at once.
- Browser storage of the tokens: **[state your choice: memory, localStorage or httpOnly cookie]**. localStorage is exposed to XSS; cookies need CSRF protection.
- The frontend refreshes once on `401`; if that fails, it clears the session and shows the login page.
### 10.2 Roles and permissions
 
Use a central permission dependency or helper rather than repeating role logic in every route. Conceptual permissions:
 
| Permission | Allowed roles |
|---|---|
| `building:manage` | Admin |
| `manager:manage` | Admin |
| `user:manage` | Admin |
| `resident:manage_building` | Building Manager |
| `flat:manage` | Building Manager |
| `maintenance:create_own` | Resident |
| `maintenance:read_own` | Resident |
| `maintenance:manage_building` | Building Manager |
| `announcement:read_building` | Resident, Building Manager |
| `announcement:manage_building` | Building Manager |
| `building:read_own` | Building Manager |
| `apartment:read_own` | Resident |
 
These permission names are an implementation guide. A matching role alone does not grant access to every record: the backend also applies the building or ownership filter. Super Admin rules: **[describe]**. Admin rules: an Admin cannot change their own role, cannot deactivate another Admin, and cannot read passwords. Shared groups with member permissions do not exist; the building and role decide access.
 
### 10.3 Authorization dependencies
 
Conceptual FastAPI pattern:
 
```python
def require_roles(*roles: str):
    # Return a dependency that:
    # 1. verifies the access token and loads the user,
    # 2. rejects an inactive (banned) user,
    # 3. checks the user's role is one of `roles`,
    # 4. raises HTTP 403 if access is denied,
    # 5. returns the user if allowed.
    ...
```
 
The pseudocode is illustrative, not a complete implementation. Do not implement authorization only by hiding frontend buttons. Services receive the current user and add the building or ownership condition to every query.
 
### 10.4 Not implemented (design notes)
 
| Item | How it would be built |
|---|---|
| Session list and revoke | List a user's unrevoked `refresh_token` rows; revoke one by id |
| Failed-login tracking and lockout | A `login_attempt` table or counter on `app_user`, lock after a limit, reset on success |
| Audit log and security view | An `audit_log` table written by services on important actions; filtered views for Admin |
| Admin overview statistics | Count queries for buildings, Managers, Residents and active accounts |
| Ban with reason and bulk ban | `ban_reason` column and a bulk endpoint with per-user results |
| CSV export | Streaming endpoint that applies the same filters as the list |
 
## 11. Testing strategy
 
| Test level | What to test | Release | Status |
|---|---|---|---|
| Schema/unit tests | Required fields, lengths, valid status and priority values | MVP/Beta | Partial |
| API tests | CRUD operations, response codes, missing IDs and validation errors | MVP | Done |
| Resident lifecycle and access-list tests | Resident creation, flat assignment and building-scoped lists (28 automated tests) | Beta | Passed |
| Authentication tests | Valid login, wrong role, invalid credentials, expired or tampered token, refresh rotation, logout | Beta | Manual |
| Authorization tests | Each role can perform permitted actions and receives `403` for forbidden actions | Beta | Manual |
| Ownership and building tests | A resident cannot read another resident's request; a manager cannot reach another building | Beta | Manual |
| Account rule tests | Deactivated user rejected; Admin cannot change own role or deactivate another Admin | Beta | Manual |
| Frontend integration tests | Core forms and lists handle successful and failed API responses | MVP/Beta | Manual |
| Regression tests | Existing MVP flows continue to work after Beta features are added | Beta | Manual |
 
The 28 automated tests do not prove that every authentication and security requirement passes. Lockout is untested because it is not implemented. Use clearly fictional test data and keep real resident information out of the repository.
 
## 12. Implementation milestones
 
### MVP — Mid-term
1. Create backend settings and PostgreSQL session handling.
2. Define models and schemas for maintenance requests and announcements.
3. Implement the CRUD endpoints.
4. Verify validation and error handling in `/api/docs`.
5. Connect React pages to the API and demonstrate the main workflows.
6. Document local setup and confirm data persists after restart.
### Beta — Final
1. Add user accounts, Argon2 hashing, login, refresh rotation and logout. *(Done)*
2. Add roles, permission dependencies, building and ownership checks. *(Done)*
3. Add buildings, flats and occupancies; Resident and Manager workflows for maintenance and announcements. *(Done)*
4. Build the Admin dashboard: user and role management, buildings, Managers, account activation. *(Partial)*
5. Add automated tests for resident lifecycle and access lists and run manual security tests. *(Partial)*
6. Configure deployment (Vercel, Render, Supabase) and update documentation with the live URL. *(Done)*
## 13. Key design decisions and open questions
 
| ID | Decision / question | Decision |
|---|---|---|
| D-1 | How many buildings? | Several; each building has one currently assigned Manager |
| D-2 | How are accounts created? | Admin creates Manager accounts; Manager (or Admin) creates Resident accounts; no public sign-up |
| D-3 | How are sessions handled? | JWT access token (30 minutes) plus rotating refresh token |
| D-4 | Visitor records and security guards? | Removed from scope |
| D-5 | Expense records and committee members? | Removed from scope |
| D-6 | Where is the app hosted? | Vercel (frontend), Render (API), Supabase (database); the API on Render deviates from the assignment |
| D-7 | Can residents delete maintenance requests? | MVP demo permits deletion; in the Beta, residents have no delete endpoint |
| D-8 | What does ban mean? | Account deactivation (`is_active = false`); no reason field or bulk action |
| D-9 | Group permissions? | Not applicable; the building and role decide access |
| D-10 | Where are tokens kept in the browser? | **[state your choice]** |
 