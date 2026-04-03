# Purpose & Scope

This document is the authoritative reference for all teams building the Hardware-as-a-Service (HaaS) proof-of-concept application. It defines the MongoDB data schemas, the full REST API contract, frontend state expectations, QA strategy, and sprint responsibilities so that every developer shares a single source of truth.

***

# Database Schema  (MongoDB)
The backend team will stand up a mock MongoDB instance for Sprint 1. All three collections below must be defined before any API endpoints are implemented. Schemas should be treated as contracts — any structural change requires notification to the Integration Lead and Frontend team.

## Collection: users
Stores authentication credentials. Passwords must never be stored in plaintext.

|Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| `_id` | ObjectId | Auto-generated | MongoDB primary key — do not expose in API responses |
| `userid` | String | Required, Unique, Indexed | Case-insensitive userid; used as the login identifier |
| `username` | String | Required | Case-insensitive username |
| `emailid` | String | Required | Case-insensitive emailid|
| `passwordhash` | String | Required | bcrypt hash (salt rounds ≥ 10); raw password must never be stored |
| `createdat` | Date | Required, Default: now() | ISO 8601 timestamp set on document creation |
| `projects` | Array\[String\] | Default: `[]` | List of `projectid` strings this user has joined or created |

Security note: Use bcrypt with a minimum cost factor of 10. The backend team is responsible for implementing salting and hashing.

## Collection: projects
Each project is owned by at least one user and tracks per-project hardware usage.


| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| `_id` | ObjectId | Auto-generated | Internal MongoDB key |
| `projectid` | String | Required, Unique, Indexed | Human-readable unique code provided at project creation |
| `name` | String | Required | Display name shown in the UI |
| `description` | String | Optional, Default: `""` | Free-text description entered during project creation |
| `owneruserid` | String | Required | `userid` of the user who created the project |
| `members` | Array\[String\] | Default: `[]` | Array of `userid`s that have access to this project |
| `checkedout` | Object | Default: `{ hwset1: 0, hwset2: 0 }` | Tracks units currently borrowed per hardware set for this project |
| `createdat` | Date | Required, Default: now() | ISO 8601 creation timestamp |
| `updatedat` | Date | Optional, Default: now() | ISO 8601 creation timestamp |

## Collection: hardwareSets
Hardware capacity is a global quantity shared across all user projects. Only two sets are required for the MVP (HWSet1, HWSet2) but the schema supports additional sets.

| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| `_id` | ObjectId | Auto-generated | Internal MongoDB key |
| `setname` | String | Required, Unique, Indexed | e.g. `"hwset1"`, `"hwset2"` — used as reference key across collections |
| `capacity` | Integer | Required, ≥ 0 | Total units that exist in the system (global, not per-project) |
| `availability` | Integer | Required, ≥ 0 | Units currently available for checkout; must satisfy: `availability ≤ capacity` |
| `checkedoutby` | Object | Default: `{}` | Map of `{ projectid: qty }` for audit/reporting; sum must equal `capacity − availability` |

Invariant: For every HardwareSet document, availability + SUM(checkedOutBy.values) == capacity must always hold. The backend is responsible for enforcing this atomically.
 
# Backend API Specification
All endpoints are prefixed with /api. Requests and responses use JSON. The Authorization header carries the session token (Bearer <token>) for protected routes. The backend team must implement these endpoints; the QA team validates them against this contract.

## Auth Endpoints
| Method | Endpoint | Purpose | Request Body | Response |
|--------|----------|---------|--------------|----------|
| `POST` | `/api/users/register` | Create new user account | ` account{ "userid", "username", "email", "password" }` | `{ "message"}` |
| `POST` | `/api/users/login` | Authenticate user, return token | `{ "userid", "password" }` | `{ "token", "userid", "username" }` |
| `POST` | `/api/users/logout` | Invalidate session token | Bearer token (header) | `{ "message" }` |
| `POST` | `/api/users/forgot-password` | userid and username | `{ "userid", "username" }` | `{ "message" }` |
| `POST` | `/api/users/reset-password` | Reset password | `{ "oldpassword", "newpassword" }` | `{ "message" }` |

## Field mapping from frontend state:
| Frontend State | Field | Sent To |
|----------------|-------|---------|
| signupProps.userName | `username` | POST /register |
| signupProps.email | `email` | POST /register, POST /forgot-id, POST /forgot-password | 
| signupProps.password | `password` | POST /register | 
| signupProps.confirmPassword | — | Client-side validation only, never sent |
| loginProps.userId | `userid` | POST /login | 
| loginProps.password | `password` | POST /login |
| email (forgot password state) | `email` | POST /forgot-password|


- `confirmPassword` must equal `password` on the client before the register request is fired; backend does not receive or validate it.
- Register hashes the password with bcrypt before storing — the raw password is discarded immediately.
- Login returns a JWT or session token; the frontend stores this and passes it in all subsequent protected requests.
- Return HTTP `409` if `userid` already exists on register; HTTP `401` for invalid credentials on login.
- Forgot-password always returns `200 OK` regardless of whether the email exists (prevents user enumeration).

## Project Endpoints
| Method | Endpoint | Purpose | Request Body | Response |
|--------|----------|---------|--------------|----------|
| `POST` | `/api/projects/create` | Create a new project | `{ "projectid", "name", "description" }` | `{ "message", "projectid", "name" }` |
| `GET` | `/api/projects/:projectid` | Get project details + HW usage | `{ "projectid" in URL path }` | `{ "message", "project": {projectid, name, description, owneruserid, checkedout, members, createdat, updatedat}} ` |
| `POST` | `/api/projects/add_user_to_project` | Add the user to a project (only owneruserid can add other users) | `{ "projectid", "userid" }` | `{ "message" }` |
| `GET` | `/api/projects/` | List all projects for auth user | Bearer token (header) | `{"message":, "projectslist" [{ projectid:, name:, description:, owneruserid, checkedout, members, createdat, updatedat}, ]` |
| `POST` | `/api/projects/checkout` | Check out units for a project | `{ "projectid", "setname", "qty" }` | `{"message", "availability", "checkedout", "error" }` |
| `POST` | `/api/projects/checkin` | Return units from a project | `{ "projectid", "setname", "qty" }` | `{ "message", "availability", "checkedin", "error" }` |

| `POST` | `/api/projects/close_project` | Project Owner to close a project and return all the checked-out hardware | `{ "projectid" }` | `{ "message" }` |
| `POST` | `/api/projects/leave_project` | A project member can leave a project  | `{ "projectid" }` | `{ "message" }` |

## Hardware Resource Endpoints

| Method | Endpoint | Purpose | Request Body | Response |
|--------|----------|---------|--------------|----------|
| `GET` | `/api/hardware/` | Get capacity & availability of all HW sets | None | `[{ setname1, capacity, availability, checkedoutby }, { setname2, capacity, availability, checkedoutby }]` |
| `GET` | `/api/hardware/:setname` | Get one HW set's status | `setname` in URL path | `{ setname, capacity, availability, checkedoutby }` |
| `POST` | `/api/hardware/create` | Create new hardware set with initializing capacity | `{ "setname", "capacity"}` | `{ "message" }` |
| `POST` | `/api/hardware/add_capacity` | Add more units to the hardware set | `{ "setname", "capacity"}` | `{ "message" }` |

- **Checkout:** if `qty > availability`, check out only the available amount and include `error: -1` in the response body (HTTP `206 Partial Content`).
- **Check-in:** if `qty > project's checkedOut` for that set, reject entirely and return `error: -1` (HTTP `400 Bad Request`). No partial check-ins.
- All hardware state changes must be **atomic** — use MongoDB transactions or equivalent to prevent race conditions between concurrent requests.

## Standard Response Envelopes

| HTTP Code | Scenario | Example Response Body |
|-----------|----------|-----------------------|
| `200 OK` | Successful operation | `{ "message": "Success", "data": { ... } }` |
| `206 Partial` | Partial checkout (qty capped) | `{ "checkedout": 5, "requested": 10, "error": -1 }` |
| `400 Bad Request` | Validation error or over-checkin | `{ "error": "Cannot check in more than checked out" }` |
| `401 Unauthorized` | Missing or invalid token | `{ "error": "Authentication required" }` |
| `404 Not Found` | Resource does not exist | `{ "error": "Project not found" }` |
| `409 Conflict` | Duplicate `userid`, `email` or `projectid` | `{ "error": "username already exists" }` |
| `500 Server Error` | Unexpected failure | `{ "error": "Internal server error" }` |

---

# Page Structure

| Page / Component | Purpose | Sprint 1 Target |
|-----------------|---------|-----------------|
| **Login / Register** | Sign-in form; New User pop-up modal for account creation | Functional by Sprint 1 |
| **Project Dashboard** | Create New Project form (name, description, projectid); Use Existing Project entry | Mockup rendered in React |
| **Resource Management** | Table showing hwset1 & hwset2 capacity, availability, request qty; Checkin / Checkout buttons | Static layout only |
| **Navigation / Header** | Top-level navigation linking between pages | Basic nav bar |

# Data Consumed from API

- `GET /api/hardware/` — populate the capacity and availability columns in the Resource Management table.
- `POST /api/users/login` — receive and store auth token in React state; redirect to Project Dashboard.
- `GET /api/projects/` — populate the Existing Projects list after login.
- `POST /api/hardware/checkout` & `checkin` — triggered by Checkout / Checkin buttons; refresh availability display on response.

---

# Testing Checklist

| Test Case | Expected Behavior | Pass | Notes |
|-----------|------------------|------|-------|
| Register new user | Account created; password stored as hash; `200 OK` returned | ☐ | |
| Register duplicate `userid` | `409 Conflict` returned; no duplicate document created | ☐ | |
| Login with valid credentials | JWT/token returned; user redirected to dashboard | ☐ | |
| Login with invalid password | `401 Unauthorized` returned; no token issued | ☐ | |
| Checkout qty ≤ availability | Units deducted from availability; `checkedOut` updated; `200 OK` | ☐ | |
| Checkout qty > availability | All available units checked out; `error: -1` in response; `206 Partial` | ☐ | |
| Checkout 0 units | No state change; `400 Bad Request` | ☐ | |
| Check-in valid qty | Units restored to availability; `checkedOut` decremented; `200 OK` | ☐ | |
| Check-in qty > checkedOut | No state change; `error: -1`; `400 Bad Request` | ☐ | |
| HW availability invariant | `availability + SUM(checkedOutBy) == capacity` at all times | ☐ | |
| Create project with duplicate ID | `409 Conflict` returned | ☐ | |
| Access project without auth token | `401 Unauthorized` returned | ☐ | |

## Edge Cases & Assumptions

- Concurrent checkout requests must not result in availability going below zero — backend must handle atomically.
- A user may belong to multiple projects; hardware quotas are per-project, not per-user.
- Hardware capacity is a global resource — one project checking out units reduces availability for all other projects.
- Check-in of more than what a project has checked out is rejected regardless of global availability.
- Authentication tokens expire after a session; behavior on expiry should return `401` and prompt re-login.

---
# System Requirements Traceability

| SR | Requirement | SNs Met | Owner |
|----|-------------|---------|-------|
| SR1 | PoC delivered on schedule with periodic stakeholder updates | SN6 | PM + All |
| SR2 | Front-end web app allows users to enter inputs and view outputs | All | Frontend |
| SR3 | Mechanism for encrypting (hashing) user-id and password | SN1 | Backend |
| SR4 | Mechanism for creating new projects or accessing existing projects | SN1 | Backend + Frontend |
| SR5 | Database for user credentials, project codes, project details, resource details | SN2, SN3, SN4, SN5 | Backend + DevOps |
| SR6 | API for app to access information stored in the database | SN2, SN3, SN4, SN5 | Backend |
| SR7 | Hardware capacity is global and shared across all projects | SN2, SN3, SN4, SN5 | Backend |
| SR8 | Partial checkout allowed when qty > availability; full reject on over-checkin | SN3, SN4, SN5 | Backend + QA |
| SR9 | App hosted on cloud and accessible via public URL | SN6 | DevOps |
| SR10 | All displayed data sourced from API — no hard-coded values | SN2 | Frontend + QA |

---

> **Document Control:** Any change to the API contract, database schema, or sprint deliverables must be communicated to the Integration Lead and updated in this document. All teams must acknowledge the updated version before implementation continue
