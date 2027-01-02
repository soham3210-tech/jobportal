# JobWave — Accessible Job Portal

**JobWave** is a full-stack job portal that connects candidates with inclusive employers. It supports candidate and employer accounts, accessible job search, application tracking, ATS resume analysis, and email notifications.

[🚀 Live Demo](https://jobportal-1-4oqq.onrender.com/)

## Features

- Candidate and employer registration with JWT authentication
- Job search with location, type, remote work, skills, and accessibility filters
- Job applications and employer-managed application statuses
- Candidate and employer dashboards
- ATS resume scoring for PDF, DOC, and DOCX files
- High-contrast, font-size, and screen-reader-friendly accessibility settings
- Email notifications for registration, applications, and status updates

## Tech Stack

**Frontend:** React, Vite, Tailwind CSS, React Router, TanStack Query, Axios, Chart.js

**Backend:** Node.js, Express.js, MongoDB, Mongoose, JWT

**Tools:** Nodemailer, Multer, PDF parsing, Mammoth

## Run Locally

### 1. Clone the project

```bash
git clone https://github.com/soham3210-tech/jobportal.git
cd jobportal
```

### 2. Start the backend

```bash
cd server
npm install
cp .env.example .env
npm run dev
```

Configure `server/.env`:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
FRONTEND_URL=http://localhost:5173

# Optional email configuration
EMAIL_USER=your_email
EMAIL_PASS=your_app_password
```

### 3. Start the frontend

```bash
cd ../client
npm install
```

Create `client/.env`:

```env
VITE_API_URL=http://localhost:5000
```

```bash
npm run dev
```

Open `http://localhost:5173`.

## API Overview

| Area | Endpoint |
|---|---|
| Candidates | `POST /api/users/register`, `POST /api/users/login`, `GET/PUT /api/users/profile` |
| Employers | `POST /api/employers/register`, `POST /api/employers/login`, `GET/PUT /api/employers/profile` |
| Jobs | `GET/POST /api/jobs`, `GET/PUT/DELETE /api/jobs/:id` |
| Applications | `POST /api/jobs/:id/apply`, `GET /api/jobs/applications/mine` |
| Resume | `POST /api/analyze-resume` |

## Project Structure

```text
client/   React frontend
server/   Express API and MongoDB models
  routes/
  models/
  middleware/
  utils/
```

## Author

Built by [Soham](https://github.com/soham3210-tech).
