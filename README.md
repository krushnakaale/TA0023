<div align="center">

# 🏥 TA0023 — Hospital Bed & OPD Availability System

**Find hospitals. Check bed and OPD status. Request doctor appointments.**

A full-stack academic healthcare project built with **React, Express, and MongoDB**, focused on making hospital availability information easier to access.

[![React](https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react&logoColor=white)](frontend/)
[![Express](https://img.shields.io/badge/Express-5-222222?style=for-the-badge&logo=express&logoColor=white)](backend/src/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](backend/src/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white)](frontend/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[Overview](#overview) · [Features](#features) · [Tech Stack](#tech-stack) · [Setup](#getting-started) · [API](#api-reference) · [Developer](#about-the-developer)

</div>

---

## Overview

Patients may need to contact multiple hospitals to discover whether beds or outpatient departments (OPDs) are available. **TA0023** presents hospital records, general and ICU bed information, OPD status, doctor listings, and appointment requests in one interface.

> **Project scope:** This is an academic/demo application. Availability reflects stored records and their updates; it is **not** a verified live hospital network or emergency-response system.

## Features

| Area | Capabilities |
| --- | --- |
| 🏥 Hospital discovery | View hospitals, filter by city, inspect hospital details and OPD status |
| 🛏️ Bed tracking | Show recorded general and ICU bed information |
| 🩺 Doctor discovery | Retrieve doctors associated with a hospital |
| 📅 Appointments | Submit a booking request and view/respond to doctor appointments |
| 🛠️ Hospital management | Add, update and delete hospital records through available API/UI workflows |
| 📊 Dashboard | Doctor-related appointment views and status summaries |
| 🔐 Authentication interface | Login, registration and password-recovery forms (UI present; login functionality is not yet implemented) |

**Development note:** Some functionality is incomplete. In particular, the current login form shows a “not implemented yet” message; do not treat the app as a production-ready authenticated service.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, React Router 7, Vite 7 |
| UI | Tailwind CSS 3, Lucide React |
| HTTP client | Axios |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose 9 |
| Supporting packages | CORS, dotenv, Nodemailer |

## Application pages

The current React router defines these paths:

| Path | Page |
| --- | --- |
| `/` | Hospital discovery / home |
| `/dashboard` | Dashboard |
| `/about` | Project information |
| `/auth` | Authentication forms |

## Project Structure

```text
TA0023/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── auth/
│   │   │   ├── Navbar.jsx
│   │   │   └── Footer.jsx
│   │   ├── pages/
│   │   │   ├── Home/
│   │   │   ├── Dashboard/
│   │   │   ├── About/
│   │   │   └── AuthPage.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── backend/
│   └── src/
│       ├── controllers/
│       ├── models/
│       │   ├── Hospital.js
│       │   ├── Doctor.js
│       │   └── Appointment.js
│       ├── routes/
│       │   ├── hospitalRoutes.js
│       │   ├── doctorRoutes.js
│       │   └── appointmentRoutes.js
│       ├── server.js
│       └── package.json
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm compatible with the project's Vite and Express dependencies
- A running local MongoDB instance or a MongoDB Atlas connection string

### 1. Clone

```bash
git clone https://github.com/krushnakaale/TA0023.git
cd TA0023
```

### 2. Backend

The backend's **actual package.json and server.js are located in `backend/src`**.

```bash
cd backend/src
npm install
```

Create `backend/.env` (one directory above `backend/src`):

```dotenv
PORT=8080
MONGO_URI=your_mongodb_connection_string
```

The current server loads this environment file from `../.env` when started from `backend/src`.

Start the API:

```bash
npm start
```

### 3. Frontend

Open a **second terminal** at the repository root:

```bash
cd frontend
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`). The backend normally listens on `http://localhost:8080`.

> Check the frontend's Axios API addresses if you change the backend hostname or port. No working backend test suite or production deployment is claimed here.

### Useful scripts

| Folder | Command | Purpose |
| --- | --- | --- |
| `frontend` | `npm run dev` | Start frontend development server |
| `frontend` | `npm run build` | Create production frontend build |
| `frontend` | `npm run lint` | Run ESLint |
| `backend/src` | `npm start` | Start Express API |

## API Reference

Routes verified against the current files under `backend/src/routes`.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/hospitals` | List hospital records |
| GET | `/api/hospitals/status/open` | List hospitals with OPD marked open |
| GET | `/api/hospitals/city/:city` | Filter hospitals by city |
| GET | `/api/hospitals/:id` | Fetch hospital details |
| POST | `/api/hospitals` | Create hospital |
| PUT | `/api/hospitals/:id` | Update hospital |
| DELETE | `/api/hospitals/:id` | Delete hospital |
| GET | `/api/doctors/hospital/:hospitalId` | Doctors for a hospital |
| POST | `/api/appointments` | Submit appointment |
| GET | `/api/appointments/doctor/:doctorId` | Retrieve doctor appointments |
| GET | `/api/appointments/pending/all` | Retrieve pending appointments |
| PUT | `/api/appointments/:id/respond` | Respond to appointment |

**Security note:** The current server enables CORS and mounts these API routes without authentication middleware. Restrict writes and validate permissions before public deployment. Avoid logging database connection strings or using real patient data in demo environments.

## Typical User Flow

```text
Browse hospitals
    ↓
Filter city / view OPD and bed status
    ↓
Choose a hospital
    ↓
View associated doctors
    ↓
Submit an appointment request
    ↓
Doctor reviews the request
    ↓
Appointment status is updated
```

## Screenshots

Screenshots are not currently committed to the repository. When available, add sanitized desktop/mobile captures to `docs/screenshots/` and link them here. Do not upload patient names, contact details or other private medical information.

## Contributing

Contributions that improve accessibility, validation, security, tests and documentation are welcome. Fork the repository, create a feature branch and open a pull request describing the changes.

## About the Developer

<div align="center">

### Krushna Kale

**Computer Science & Engineering · Full-Stack Development · Python · Automation**

I'm a Computer Science and Engineering student interested in creating practical web applications, exploring backend APIs, database workflows and user-focused interfaces. TA0023 is part of that hands-on learning.

[![GitHub](https://img.shields.io/badge/GitHub-krushnakaale-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/krushnakaale)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-krushnakaale-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/krushnakaale/)
[![Instagram](https://img.shields.io/badge/Instagram-krushnakaale-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/krushnakaale/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://krushnakaale.vercel.app/)

</div>

## License

This project is licensed under the [MIT License](LICENSE).

<div align="center">

**Built as an academic project to explore more accessible hospital information.**

</div>
