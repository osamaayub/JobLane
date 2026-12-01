<p align="center">
  <img src="frontend/public/JoblaneLOGO.png" alt="JobLane" height="64" />
</p>

<h1 align="center">JobLane</h1>

<p align="center">
  A full-stack MERN job portal. Applicants find and apply for jobs. Admins post jobs and manage users and applications.
</p>

<p align="center">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-Mongoose_7-47A248?logo=mongodb&logoColor=white" />
  <img alt="Express" src="https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white" />
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-18+-339933?logo=nodedotjs&logoColor=white" />
</p>

> **Note:** This is the original monorepo with the frontend and backend together. Active work has moved to two separate repositories:
> [job-lane-backend](https://github.com/osamaayub/job-lane-backend) (API, deployed on Vercel) and [Job-lane-frontend](https://github.com/osamaayub/Job-lane-frontend) (React app).
> This repo is kept as the full reference version, and it is the only one that includes the contact form email endpoint.

---

## Features

**Applicants**
- Browse, search and filter jobs by category and employment type
- Apply with the resume stored on their profile, and track each application's status
- Save jobs, edit their profile and avatar, change password, delete account
- Send a message through the contact form, which emails the site owner

**Admins**
- Dashboard with counts and a chart of users, jobs and applications
- Create jobs with a company logo uploaded to Cloudinary
- Read, update and delete any job, user or application
- Accept or reject applications and change user roles

## Architecture

```mermaid
flowchart LR
    A[React SPA<br/>Vite + Redux Toolkit] -- "JWT in Authorization header" --> B[Express API<br/>/api/v1]
    B --> C[(MongoDB<br/>Mongoose)]
    B --> D[Cloudinary<br/>avatars, resumes, logos]
    B --> E[SMTP<br/>Nodemailer]
```

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 18, Vite 4, Redux Toolkit, React Router 6, React Hook Form, Yup, Tailwind CSS, Mantine, Chart.js |
| Backend | Node.js, Express 4, Mongoose 7, JSON Web Tokens, bcrypt, Multer, Cloudinary, Nodemailer |
| Database | MongoDB (Atlas or local) |

## Repository layout

```
JobLane/
├── backend/
│   ├── server.js          # App setup, CORS, routes, error handler
│   ├── config/            # Database connection (config.env lives here, not committed)
│   ├── controllers/       # User, Job, Application, Admin, sendEmail
│   ├── middlewares/       # JWT auth, role check, error handler
│   ├── models/            # User, Job, Application
│   ├── routes/            # One router per area, all mounted at /api/v1
│   └── utils/             # Multer config, password hashing
└── frontend/
    └── src/               # actions, slices, pages, components, routes
```

## API

All routes are mounted under `/api/v1`. "Auth" means a valid `Authorization: Bearer <token>` header.

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| POST | `/register` | Public | Create an account (multipart: `avatar`, `resume`) |
| POST | `/login` | Public | Get a JWT (valid 5 days) |
| GET | `/isLogin`, `/me` | Auth | Check session, get current user |
| PUT | `/changePassword`, `/updateProfile` | Auth | Update account |
| DELETE | `/deleteAccount` | Auth | Delete own account |
| GET | `/jobs`, `/job/:id` | Public | List jobs, get one job |
| POST | `/create/job` | Admin | Create a job (multipart: `companyLogo`) |
| GET | `/saveJob/:id`, `/getSavedJobs` | Auth | Toggle and list saved jobs |
| POST | `/createApplication/:id` | Auth | Apply to a job |
| GET | `/singleApplication/:id`, `/getAllApplication` | Auth | Read own applications |
| DELETE | `/deleteApplication/:id` | Auth | Withdraw an application |
| POST | `/contact` | Auth | Email the contact form message |
| GET, PUT, DELETE | `/admin/...` | Admin | Manage all jobs, users and applications |

Uploads go through Multer with a 10 MB limit and only JPEG, PNG and PDF files are accepted.

## Getting started

**Requirements:** Node.js 18 or newer, a MongoDB database, a Cloudinary account, and SMTP credentials if you want the contact form.

```bash
git clone https://github.com/osamaayub/JobLane.git
cd JobLane
```

### Backend

```bash
cd backend
npm install
```

Create `backend/config/config.env`:

```env
PORT=5000
MONGO_URI=mongodb+srv://<user>:<password>@<cluster>/<db>
JWT_SECRET=<long random string>
FRONTEND_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Contact form (Nodemailer)
SMTP_SERVICE=gmail
SMTP_USER_EMAIL=
SMTP_PASSWORD=
SMTP_EMAIL=
```

```bash
npm run dev    # nodemon
npm start      # plain node
```

### Frontend

```bash
cd frontend
npm install
```

`frontend/.npmrc` sets `legacy-peer-deps=true` so the Mantine peer dependency mismatch does not block the install.

Create `frontend/.env`:

```env
VITE_REACT_APP_BACKEND_BASE_URL=http://localhost:5000/api/v1
```

```bash
npm run dev
```

Open http://localhost:5173.

## Known issues

- The frontend sends `PUT /deleteAccount` but the API expects `DELETE`, so deleting an account from the UI fails.
- `ProtectedRoute` renders a lowercase `<navigate>` element, so blocked pages show blank instead of redirecting. The API still enforces access.
- The contact form recipient address is hardcoded in `sendEmailController.js`. It should come from an environment variable.
- `backend/server.js` calls `app.listen` and does not export the app, so it will not run as a Vercel serverless function as it is. The split [job-lane-backend](https://github.com/osamaayub/job-lane-backend) repo has this fixed.
- `backend/uploads/` contains two sample PDFs from testing and can be removed.

## Author

**Osama Ayub**, Full-Stack Developer. [Portfolio](https://osamaayubdev.vercel.app) · [GitHub](https://github.com/osamaayub)
