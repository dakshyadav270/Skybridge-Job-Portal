# Skybridge: Job Placement Platform (MERN)

Skybridge is a job placement website built with **React, Node.js, Express and MongoDB**.

- **Job seekers** browse jobs, search by title, apply, and track the status of every application, including the interview appointment.
- **Recruiters** post, edit and delete their own jobs, review applications, and accept candidates with an interview date and time (or reject them).

## Folder structure
```
skybridge/
├── backend/
│   ├── server.js            connects to MongoDB and starts the server
│   ├── app.js               Express app: security headers, CORS, routes, error handling
│   ├── seed.js              adds demo users, jobs and applications
│   ├── config/index.js      reads .env and stops early if a setting is missing
│   ├── models/              User.js, Job.js, Application.js (Mongoose schemas)
│   ├── routes/              auth.js, jobs.js, applications.js (REST API)
│   ├── middleware/          auth.js (login + role checks), errorHandler.js
│   ├── utils/               validate.js, errors.js, asyncHandler.js
│   └── test/api.test.js     automated API tests
├── frontend/
│   ├── index.html, vite.config.js
│   └── src/
│       ├── main.jsx, App.jsx        entry point and routes
│       ├── api.js, utils.js         backend calls and small helpers
│       ├── context/AuthContext.jsx  logged-in user, login(), logout()
│       ├── hooks/useDebounce.js     waits until typing stops (search)
│       ├── components/              Navbar, Logo, ProtectedRoute, Notice, Monogram, StatusBadge
│       └── pages/                   Home, Auth, JobDetails, JobForm, MyApplications, Applications
└── screenshots/
```

## Requirements
- Node.js 18 or newer
- MongoDB running locally, or a MongoDB Atlas connection string

## Setup and run

**1. Backend**
```
cd backend
npm install
```
A ready-made `backend/.env` is included. If it is missing, copy `.env.example` to `.env`. Check that `MONGO_URI` points to your MongoDB, then:
```
npm run seed      # adds the demo data (run again any time to reset)
npm start         # http://localhost:5000
```

**2. Frontend** (second terminal)
```
cd frontend
npm install
npm run dev       # http://localhost:5173
```
The frontend calls `http://localhost:5000/api` by default. To use another address, copy `frontend/.env.example` to `frontend/.env` and change `VITE_API_URL`.

**3. Run the tests (optional)**
```
cd backend
npm test
```
The tests use a separate database (`skybridge_test`), so your data is not touched.

## Demo accounts (created by `npm run seed`)
| Role | Email | Password |
|---|---|---|
| Recruiter | recruiter@demo.com | recruiter123 |
| Job Seeker | seeker@demo.com | seeker123 |
| Job Seeker (second) | aarav@demo.com | seeker123 |

The seed adds 6 jobs and 4 applications (pending, accepted with an interview, and rejected).

## Roles
On the register page you choose **Job Seeker** or **Recruiter**. Recruiter accounts need an **access code**, which is set in `backend/.env` as `RECRUITER_CODE` (default: `SKYBRIDGE-HIRE-2026`), so not everyone can post jobs. In the database the roles are stored as `user` and `admin`.

## Database (MongoDB collections)
| Collection | Fields |
|---|---|
| users | name, email (unique), passwordHash, role |
| jobs | title, company, location, salary, description, postedBy (recruiter) |
| applications | jobId, userId, applicantName, email, phone, appliedAt, status, interviewAt, interviewNote |

## API routes
| Method | Route | Who | Purpose |
|---|---|---|---|
| POST | /api/auth/register | public | create account (password hashed with bcrypt) |
| POST | /api/auth/login | public | log in, returns a JWT token |
| GET | /api/jobs?search= | public | list jobs / search by title |
| GET | /api/jobs/:id | public | job details |
| POST | /api/jobs | recruiter | add a job |
| PUT | /api/jobs/:id | recruiter (owner) | edit a job |
| DELETE | /api/jobs/:id | recruiter (owner) | delete a job and its applications |
| POST | /api/applications | job seeker | apply for a job |
| GET | /api/applications/mine | job seeker | my applications with status and interview |
| GET | /api/applications | recruiter | applications for my jobs |
| PUT | /api/applications/:id | recruiter (owner) | accept with interview date/time, or reject (a rejected application is final) |

## Code quality and security
- Clear separation: models, routes, middleware, utils (backend) and pages, components, context, hooks (frontend).
- Input validation on the backend (required fields, email format, 10-digit phone, text length limits, future interview date) and on the frontend for quick feedback.
- Passwords hashed with bcrypt; login uses JWT; login/register are rate limited; `helmet` adds secure headers; CORS allows only the frontend address.
- Recruiters can change only their own jobs and see only applications for their own jobs.
- A person can apply to a job only once (checked in code and by a unique database index).
- One central error handler returns clean JSON errors; async routes never crash the server.
- Frontend: `ProtectedRoute` for role-based pages, loading and empty states, debounced search, expired logins redirect to the login page.
- 11 automated API tests cover registration, roles, ownership, validation, applying and interview scheduling.

## Features completed
- Job listing with title, company, location and salary, and search by job title
- Register, login and logout with hashed passwords and JWT
- Recruiter: add, edit, delete and view jobs
- Recruiter: Applications page to review candidates, accept with an interview date/time and note, reject, reschedule, and filter by status
- Job seeker: view job details, apply with name, email and phone
- Job seeker: My Applications shows status (pending / accepted / rejected) and the interview appointment
- Responsive blue-themed UI with the Skybridge logo, validation messages and success/error notices

## Screenshots
Screenshots are in the `screenshots/` folder.

