# Module Inventory

Source inspected: `SchulNetz-main.zip` (snapshot of <https://github.com/hemantmaurya/SchulNetz>, 99 files, **no `.git` history**).
Paths below are relative to the original repository root. Every path listed was located in the archive.

**Authorship:** presence in the shared repository does not prove who wrote a file. Until the original GitHub history is checked (see `GitHub_Verification_and_Security_Report.md`), every "Include = Yes" below means *included for staging because it matches my stated scope*, **not** *verified as written by me*.

## A. Files included in this package

| File/path | Purpose | Module | Dependency | Include? | Reason |
|---|---|---|---|---|---|
| `frontend/src/pages/Login.jsx` | Email/password sign-in form; posts to `/api/auth/login`, stores token/user, redirects by role | Login | `lib/api.js`, react-router, lucide-react | Yes (authorship unverified) | Core of login scope |
| `frontend/src/lib/api.js` | Axios instance using `VITE_API_URL` | API integration | axios, `.env` | Yes (authorship unverified) | Integration scope |
| `frontend/src/components/ProtectedRoute.jsx` | Route guard checking `localStorage` token/role | Login / access | react-router | Yes (authorship unverified) | Auth scope. Imported by `App.jsx` but **not applied** in the router |
| `frontend/src/components/layout/Layout.jsx` | Dashboard shell (sidebar, topbar, content, footer) | Dashboard | Sidebar, Topbar | Yes (authorship unverified) | Dashboard scope |
| `frontend/src/components/layout/Sidebar.jsx` | Collapsible navigation sidebar | Dashboard | `config/menu.js`, lucide-react | Yes (authorship unverified) | Dashboard scope. Requests avatar from ui-avatars.com |
| `frontend/src/components/layout/Topbar.jsx` | Top bar with avatar and logout | Dashboard | – | Yes (authorship unverified) | Dashboard scope. Requests avatar from ui-avatars.com |
| `frontend/src/config/menu.js` | Sidebar menu definition | Dashboard | lucide-react | Yes (authorship unverified) | Needed by Sidebar. Contains links to other teams' modules (Students, Teachers, Courses, Departments); these are menu labels only |
| `frontend/src/pages/GeneralDashboard.jsx` | Placeholder page (heading only, 8 lines) | Dashboard | – | Yes, as placeholder | Shows what exists; no populated dashboard in this archive |
| `frontend/src/pages/AdminDashboard.jsx` | Placeholder page (heading only, 12 lines) | Dashboard | Layout | Yes, as placeholder | Same as above |
| `backend/src/routes/auth.routes.js` | `POST /login`, `POST /register` | Login | controller, validate | Yes (authorship unverified) | Core of login scope |
| `backend/src/controllers/auth.controller.js` | Login/register logic, bcrypt check, JWT issue | Login | `db.js`, `utils/auth.js` | Yes (authorship unverified) | Core of login scope |
| `backend/src/utils/auth.js` | bcrypt hash/verify, JWT creation | Login | bcryptjs, jsonwebtoken, `JWT_SECRET` | Yes (authorship unverified) | Core of login scope |
| `backend/src/middlewares/validate.js` | Joi validation for login/register | Login | joi | Yes (authorship unverified) | Core of login scope |
| `backend/src/config/db.js` | PostgreSQL connection pool from `DATABASE_URL` | Integration | pg, dotenv | Yes (authorship unverified) | Required by the auth controller |
| `backend/src/database/migrations/001_create_users_table.sql` | `users` table matching the auth code | Login | PostgreSQL | Yes (authorship unverified) | Auth code reads `users.password_hash`, `role`, `is_active` |
| `backend/src/database/migrations/20260425202151_create_attendance_table.sql` | `attendance` table definition | Attendance | needs `students` table; uses `DATETIME` | Yes, data model only | Only attendance artefact in the archive. Not valid PostgreSQL as written; never executed |

## B. Located but deliberately excluded

| File/path | Purpose | Module | Dependency | Include? | Reason |
|---|---|---|---|---|---|
| `backend/src/index.js` | Express entry point, mounts routes, runs DB init | Shared core | all routes | No | Also mounts courses/testing routes; belongs to whole team |
| `frontend/src/routes/AppRouter.jsx`, `App.jsx`, `main.jsx` | Router/bootstrap | Shared core | imports Testing and Courses pages | No | Would pull in excluded modules |
| `frontend/src/pages/Testing.jsx`, `features/testing/*`, `backend/src/controllers/testing.controller.js`, `routes/testing.routes.js` | Generic add/edit/delete demo module | Testing | – | No | Not named in my thesis scope; authorship unknown. Add only if confirmed as mine |
| `frontend/src/pages/CoursesPage.jsx`, `features/courses/*`, `backend/src/controllers/CoursesController.js`, `routes/courses.routes.js` | Courses | Master data | – | No | Excluded module |
| `backend/src/controllers/UsersController.js` | User management | Users | – | No | Not wired to a route in this archive; outside scope |
| `backend/src/routes/subject.routes.js` | Empty file | Subjects | – | No | Empty; excluded module |
| `backend/src/database/migrations/20260425202355_create_faculty_attendance_table.sql` | Faculty attendance table | Attendance (faculty) | `faculty` table | No | My thesis scope is student attendance marking |
| `backend/src/database/migrations/20260424184426_create_users_table.sql` | Second, conflicting `users` definition (invalid types) | Users | – | No | Conflicts with `001_…`; not what the auth code uses |
| All other migrations (students, roles, courses, classes, departments, sections, subjects, books, vehicles, drivers, testing, permissions, documents, faculty) and `002_add_deleted_at_to_users.sql` | Other schema | Master data | – | No | Outside scope |
| `backend/src/database/seeders/*`, `seed.js`, `migrate.js`, `config/initDb.js` | Seed data and migration runner | Shared core | – | No | Seeders contain real names/e-mails of another contributor |
| `frontend/src/components/DashboardCards.jsx`, `components/ui/{Input,Button,Alert}.jsx` | – | – | – | No | Empty (0 bytes) |
| `frontend/.env`, `backend/.env` | Environment files | Config | – | **No – never copy** | Contain credentials and a JWT secret; committed in the shared repo |
| `docker-compose.yml` | Container setup | Shared core | – | No | Contains hard-coded development credentials |
| `backend/users.sql`, `scripts/*`, `README.md`, `package*.json`, `Dockerfile`s, Vite/Tailwind/ESLint config | Tooling and docs | Shared core | – | No | Belong to the shared project; dependency versions are quoted in the README instead |

## C. Not found anywhere in the archive

| Expected item (from my thesis) | Status |
|---|---|
| Attendance marking page / components | **Not found** |
| Attendance API routes / controllers (`/api/attendance-master`, `/api/attendance-details`) | **Not found** |
| Sign-up / registration page | **Not found** (only the `POST /api/auth/register` endpoint exists) |
| Role-selection portal | **Not found** |
| Student dashboard; populated teacher dashboard (summary cards, quick actions, schedule) | **Not found** (placeholders only) |
| Students route group (`/api/students`) | **Not found** |

These items are described in the thesis but are not in the archive I received. If they exist on another branch, in an older version, or in a different repository, send me those files and I will add and inventory them. Nothing has been recreated or invented to fill the gap.
