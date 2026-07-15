# Campus Placement Management System

Full stack web app for managing college placement activities — students apply
for jobs, companies post openings, admins run the whole process.

**Stack:** React + Spring Boot (Java) + MySQL, JWT auth.

## What's scaffolded (Phase 1–4 of the build order)

- ✅ All 5 entities (Student, Company, Job, JobApplication, Interview) with JPA
- ✅ Repositories with the query methods you'll actually need
- ✅ Plain CRUD REST APIs for every module
- ✅ JWT authentication (student/company login+register), role-based route protection
- ✅ Automatic CGPA eligibility check on job application
- ✅ Admin approval workflow for companies + job postings
- ✅ Dashboard analytics + company-wise selection report endpoints
- ✅ React frontend: login/register, 3 role-based dashboards, protected routes, axios+JWT wired up

## Not yet built (your next steps — Phase 5–6)

- Admin registration/login (currently only student/company login exists — you'll
  want to seed an admin user directly in the DB, or add an `/api/auth/admin/login`
  endpoint against a hardcoded or separate `admins` table)
- Resume upload/download (multipart file endpoint — `app.upload.dir` is already
  configured in `application.properties`)
- Email notifications (Spring Mail dependency is in `pom.xml`, SMTP config is
  stubbed — wire up a `NotificationService` that fires on status change)
- Search & filter jobs UI (backend eligible-jobs endpoint exists at
  `/api/jobs/public/eligible?cgpa=X`, add a skills filter next to it)
- Interview scheduling UI on the company/admin side (API exists, no frontend yet)
- Exportable PDF/Excel placement reports

## Project structure

```
campus-placement/
├── backend/          Spring Boot app (Maven)
│   └── src/main/java/com/placement/
│       ├── entity/       JPA entities
│       ├── repository/   Spring Data repositories
│       ├── controller/   REST controllers
│       ├── dto/          Request/response objects
│       └── security/     JWT filter, config, util
├── frontend/         React app (CRA)
│   └── src/
│       ├── pages/        Login, Register, 3 dashboards
│       ├── components/   Navbar, ProtectedRoute
│       ├── context/       AuthContext (JWT session)
│       └── api/          axios instance
└── database/
    └── schema.sql    Reference SQL (Hibernate auto-generates this too)
```

## Running it

### Backend
```bash
cd backend
# Edit src/main/resources/application.properties:
#   - set your MySQL password
#   - set app.jwt.secret to a real random string
mvn spring-boot:run
```
Runs on `http://localhost:8080`. On first run, Hibernate creates all tables
automatically (`ddl-auto=update`) — you don't need to run `schema.sql` manually
unless you want to.

### Frontend
```bash
cd frontend
npm install
npm start
```
Runs on `http://localhost:3000`.

### Quick smoke test
1. Register a student at `/register`
2. Register a company at `/register`
3. Company won't be able to post *approved* jobs until an admin approves it —
   for now, manually flip `approved = true` on the company row in MySQL
   (or build the admin login endpoint first)
4. Company posts a job → still needs admin approval (same manual flip for now)
5. Student logs in, sees the approved job, applies — eligibility check runs
   automatically against CGPA

## API reference (quick)

| Method | Endpoint | Who |
|---|---|---|
| POST | `/api/auth/student/register` | public |
| POST | `/api/auth/student/login` | public |
| POST | `/api/auth/company/register` | public |
| POST | `/api/auth/company/login` | public |
| GET | `/api/jobs/public` | any logged-in user |
| GET | `/api/jobs/public/eligible?cgpa=8.5` | any logged-in user |
| POST | `/api/applications?studentId=&jobId=` | student |
| GET | `/api/applications/student/{id}` | student |
| POST | `/api/companies/{id}/jobs` | company |
| GET | `/api/companies/{id}/jobs` | company |
| PUT | `/api/applications/{id}/status?status=SHORTLISTED` | company |
| POST | `/api/interviews` | company/admin |
| GET | `/api/admin/dashboard` | admin |
| PUT | `/api/admin/companies/{id}/approve` | admin |
| PUT | `/api/admin/jobs/{id}/approve` | admin |
| GET | `/api/admin/reports/company-wise` | admin |

## For your interview / viva

Points worth mentioning if asked about design decisions:
- **`applications` has a UNIQUE(student_id, job_id) constraint** — prevents
  duplicate applications at the DB level, not just app logic.
- **CGPA eligibility check happens server-side** in `ApplicationController.apply()`
  before the row is even created — can't be bypassed from the frontend.
- **`interviews` has a `job_id` FK** in addition to `student_id`/`company_id` —
  needed because a company can run interviews for multiple open roles at once.
- **Companies and job posts both require admin approval** before going live —
  models a real placement cell's moderation workflow.
- **Passwords are BCrypt-hashed**, JWT is stateless (no server-side session),
  role-based endpoint authorization via Spring Security.
