# School ERP – Attendance, Login & Dashboard (selected components)

> **Status: private staging copy – work in progress.**
> This repository contains **selected components and documentation** from a collaborative academic ERP project (SchulNetz / "Department ERP System"). It is **not** the complete ERP system and it is **not** presented as a runnable application on its own.

## 1. Overview

SchulNetz is a school/college management application built by a student team: a React frontend, a Node.js/Express REST API and a PostgreSQL database, run through Docker Compose in the shared project. This repository documents the parts of that project that relate to **login, attendance, dashboards, data-entry screens and frontend–backend integration**, together with the interface figures from my bachelor's project thesis.

## 2. Collaborative project context

- Shared project repository (owned by another team member): <https://github.com/hemantmaurya/SchulNetz>
- Modules such as courses, departments, students, teachers, subjects and other master data belong to the wider team project and are **deliberately excluded** here.
- Thesis: *Department ERP System – Design and Implementation of a Web-Based Academic Management Platform*, B.Voc. Software Development, University of Lucknow, 2025–2026 (supervisor: Dr. Amitabha Yadav).

## 3. My contribution and its evidence limits

**Contribution statement (from my thesis):**
My contribution to the collaborative Department ERP System focused on attendance management, login functionality, dashboard and data-entry interfaces, and frontend–backend integration. This repository presents selected components and documentation relevant to that work; it does not contain the complete ERP system.

**Evidence limits – please read:**
- This statement is my own account. The source archive I worked from has **no commit history**, so per-file authorship has **not been independently verified yet** (see `MODULE_INVENTORY.md`).
- The code present in this extract covers **login/authentication, an API client, a route guard component and a dashboard layout shell**. It does **not** contain an attendance page, an attendance API, a sign-up page, a role-selection portal or populated dashboards. Those appear only in the thesis figures below.

## 4. Scope of the selected files

| Area | What is in this repository |
|---|---|
| Login | `Login.jsx`, authentication routes/controller/utilities, request validation |
| Frontend–backend integration | Axios client (`lib/api.js`), login request flow, `ProtectedRoute.jsx` |
| Dashboards | Layout shell (`Layout`, `Sidebar`, `Topbar`, `menu.js`) and two placeholder dashboard pages |
| Attendance | One database migration for an `attendance` table (data model only) |
| Data entry | The login form. No other data-entry forms are included. |

## 5. Technologies (verified from the shared project's `package.json` files)

- **Frontend:** React 19, react-router-dom 7, Axios, Tailwind CSS 4, lucide-react, Vite
- **Backend:** Node.js, Express 4, `pg`, bcryptjs, jsonwebtoken, Joi, cors, dotenv
- **Database:** PostgreSQL (the shared project runs `postgres:16-alpine` in Docker Compose)
- **Tooling in the shared project:** Docker, Docker Compose, pgAdmin, nodemon

## 6. Architecture and request flow (login)

```
Login.jsx ──Axios POST /api/auth/login──▶ auth.routes.js ──▶ validateLogin (Joi)
                                                         └▶ auth.controller.login
                                                              ├ SELECT user from `users` (PostgreSQL via pg Pool)
                                                              ├ bcrypt.compare(password, password_hash)
                                                              └ jwt.sign({id, username, role}, JWT_SECRET, 24h)
Login.jsx ◀── { success, token, user } ── stores token + user in localStorage
         └─ navigates to /admin (role "admin") or /dashboard (any other role)
```

## 7. Interface figures from my thesis

These images were extracted unmodified from my thesis (Figures 5.3–5.8). They show the user interface as documented in the thesis, using dummy data. **They are not generated from the code in this repository**, and some elements shown (for example full name/semester login fields, a sign-up form, an attendance screen) differ from or are absent in the extracted code.

| Thesis figure | Image |
|---|---|
| Fig. 5.3 – Role selection portal | ![Role selection portal](screenshots/role-selection.png) |
| Fig. 5.4 – Login screen | ![Login screen](screenshots/login-screen.png) |
| Fig. 5.5 – Account creation screen | ![Account creation screen](screenshots/account-creation.png) |
| Fig. 5.6 – Attendance marking screen | ![Attendance marking interface](screenshots/attendance-marking.png) |
| Fig. 5.7 – Main dashboard | ![Main dashboard](screenshots/main-dashboard.png) |
| Fig. 5.8 – Student dashboard | ![Student dashboard](screenshots/student-dashboard.png) |

**Wider project documentation** (prepared for the whole team project; not evidence that I authored every component shown):

![Context-level data flow diagram](screenshots/diagrams/system-context-dfd.png)
![Entity-relationship diagram](screenshots/diagrams/entity-relationship-diagram.png)

## 8. File structure of this repository

```text
.
├── README.md
├── MODULE_INVENTORY.md
├── .gitignore
├── screenshots/            (thesis figures; diagrams/ holds the two project diagrams)
├── backend/
│   ├── .env.example
│   └── src/
│       ├── config/db.js
│       ├── controllers/auth.controller.js
│       ├── middlewares/validate.js
│       ├── routes/auth.routes.js
│       ├── utils/auth.js
│       └── database/migrations/
│           ├── 001_create_users_table.sql
│           └── 20260425202151_create_attendance_table.sql
└── frontend/
    ├── .env.example
    └── src/
        ├── pages/{Login,GeneralDashboard,AdminDashboard}.jsx
        ├── components/{ProtectedRoute.jsx, layout/{Layout,Sidebar,Topbar}.jsx}
        ├── config/menu.js
        └── lib/api.js
```

## 9. Verified API endpoints

| Method | Path | Request body | Behaviour (from the code) |
|---|---|---|---|
| POST | `/api/auth/login` | `email`, `password` | Validates with Joi; returns `token` and `user` on success, HTTP 401 on bad credentials |
| POST | `/api/auth/register` | `username`, `email`, `password`, `full_name`, `role` | Creates a user with a bcrypt-hashed password and returns a token; HTTP 409 on duplicate username/email |

The `/api/auth` router is mounted in the shared project's `backend/src/index.js`, which is **not** included here. There is **no attendance endpoint** in the code I extracted.

## 10. Prerequisites and configuration

- Node.js and npm, a PostgreSQL database, and the rest of the shared SchulNetz application (see section 12).
- Environment variable **names** used by the code (values are not included; see the `.env.example` files):
  - Backend: `DATABASE_URL`, `JWT_SECRET`, `PORT`
  - Frontend: `VITE_API_URL`
- Never commit real `.env` files.

## 11. Testing and observed results

| Check | Result |
|---|---|
| `node --check` syntax validation of the 5 backend `.js` files | Passed |
| Running the API against PostgreSQL / Docker | **Not tested** |
| Building or running the frontend | **Not tested** |
| Attendance workflow, Excel export, role-based access | **Not tested – not present in this extract** |

## 12. Dependencies on the original shared application

These files are not standalone. They need the shared project's `backend/src/index.js` (mounts the routes, runs migrations), `package.json` files, Docker Compose setup and the frontend router. I have **not** claimed or tested that this extract runs independently.

## 13. Current limitations

- No attendance API or attendance screen in the extracted code; only an `attendance` table definition.
- The attendance migration uses a `DATETIME` column type, which is not a PostgreSQL type, so it is expected to fail when run on PostgreSQL as written (not executed here).
- The shared project contains two different `users` table migrations (`001_…` and `20260424184426_…`); the auth code matches `001_create_users_table.sql`.
- Dashboard pages are placeholders (a heading only).
- Login redirects by role on the client only.

## 14. Privacy and security notes

- Passwords are hashed with bcrypt (cost 12) and compared server-side; tokens are JWTs signed with `JWT_SECRET` (24 h expiry).
- **Not implemented in this extract:** server-side verification of the JWT on protected API routes; `ProtectedRoute` exists but is not applied in the shared router; `/api/auth/register` accepts a client-supplied `role`; CORS is open; the token is stored in `localStorage`. **This is not production-grade authentication or role-based access control.**
- `Sidebar.jsx` and `Topbar.jsx` request avatars from `ui-avatars.com` using the user's email, which sends the email to a third party.
- Thesis figures use dummy data. No credentials, `.env` files or real records are included.

## 15. Attribution

Built within a team project. The shared repository <https://github.com/hemantmaurya/SchulNetz> belongs to its owner, and other team members developed other modules (including student management, courses, departments and subjects). I make no claim to them. Files here are included only to illustrate my area of work, pending the authorship and permission checks listed in `MODULE_INVENTORY.md`.

## 16. Future improvements

- Implement and test the attendance API and screen with a PostgreSQL-valid schema.
- Add JWT verification middleware and server-side role checks; restrict `register`.
- Apply `ProtectedRoute` in the router; store tokens more safely.
- Add automated tests for the authentication endpoints.
- Add a licence once publication permission is agreed with all contributors.
