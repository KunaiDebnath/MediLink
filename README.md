<div align="center">

<!-- Header Banner / Logo -->
<img src="https://img.shields.io/badge/MediLink-Healthcare_Platform-0ea5e9?style=for-the-badge&logo=heart-pulse&logoColor=white" alt="MediLink Banner" height="42" />

# 🩺 MediLink

**A modern, full-stack healthcare appointment & clinic management platform connecting patients with doctors seamlessly.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-medilink--roan.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://medilink-roan.vercel.app)
[![GitHub Repo](https://img.shields.io/badge/GitHub-KunaiDebnath%2FMediLink-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/KunaiDebnath/MediLink)

<p>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-8.0-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4.0-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Node.js-Express_5-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Express 5" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/JWT-Auth-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
</p>

[✨ Features](#-key-features) •
[🛠️ Tech Stack](#️-tech-stack) •
[📁 Project Structure](#-project-structure) •
[🚀 Getting Started](#-getting-started) •
[📡 API Reference](#-api-reference)

</div>

---

## 🌟 Overview

**MediLink** streamlines the healthcare scheduling experience with dedicated, role-based portals for both **Patients** and **Doctors**. Patients can discover specialists, inspect real-time availability slots, and book or manage appointments, while doctors can configure their schedules, review incoming requests, and track consultations.

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧑‍🤝‍🧑 Patient Portal</h3>
      <ul>
        <li>🔍 <b>Find Doctors</b> — Browse & filter doctors by specialization and profile details</li>
        <li>🗓️ <b>Real-Time Slot Booking</b> — View available time slots and book appointments</li>
        <li>📋 <b>Appointment Tracking</b> — Monitor upcoming, confirmed, completed, or cancelled visits</li>
        <li>❌ <b>Self-Service Cancellation</b> — Cancel scheduled appointments directly from the dashboard</li>
        <li>👤 <b>Profile Management</b> — Maintain personal patient details</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>👨‍⚕️ Doctor Portal</h3>
      <ul>
        <li>📊 <b>Doctor Dashboard</b> — Overview of scheduled consultations and pending requests</li>
        <li>⏰ <b>Availability Management</b> — Configure working days and available time slots</li>
        <li>✅ <b>Appointment Actions</b> — Confirm, reject, or mark appointments as completed</li>
        <li>🩺 <b>Doctor Profile</b> — Manage specialization, credentials, and consultation details</li>
      </ul>
    </td>
  </tr>
</table>

### 🔐 Security & Architecture
- **Role-Based Access Control (RBAC):** Separate `patient` and `doctor` registration flows and protected routes via `authMiddleware` & `roleMiddleware`.
- **JWT Authentication:** Stateless Bearer token authentication with `bcryptjs` password hashing.
- **Rate Limiting:** Auth endpoints (`/api/auth`) protected with `express-rate-limit` (10 requests per 15-minute window).
- **CORS & Error Handling:** Centralized Express error middleware and configured origin policies.

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | ![React](https://img.shields.io/badge/-React_19-20232A?style=flat-square&logo=react) ![TypeScript](https://img.shields.io/badge/-TypeScript-20232A?style=flat-square&logo=typescript) ![Vite](https://img.shields.io/badge/-Vite-20232A?style=flat-square&logo=vite) ![TailwindCSS](https://img.shields.io/badge/-Tailwind_v4-20232A?style=flat-square&logo=tailwindcss) |
| **Backend** | ![Node.js](https://img.shields.io/badge/-Node.js-20232A?style=flat-square&logo=nodedotjs) ![Express](https://img.shields.io/badge/-Express_5-20232A?style=flat-square&logo=express) |
| **Database** | ![MongoDB](https://img.shields.io/badge/-MongoDB-20232A?style=flat-square&logo=mongodb) ![Mongoose](https://img.shields.io/badge/-Mongoose_9-20232A?style=flat-square&logo=mongodb) |
| **Security** | ![JWT](https://img.shields.io/badge/-JSON_Web_Tokens-20232A?style=flat-square&logo=jsonwebtokens) ![Bcrypt](https://img.shields.io/badge/-bcryptjs-20232A?style=flat-square&logo=letsencrypt) |

</div>

---

## 📁 Project Structure

```text
MediLink/
├── Client/                         # React + TypeScript + Vite Frontend
│   ├── src/
│   │   ├── components/             # Reusable UI components (Navbar, Layout, Cards, Icons)
│   │   ├── pages/
│   │   │   ├── doctor/             # Doctor Dashboard, Appointments, Availability, Profile
│   │   │   ├── patient/            # Patient Dashboard, FindDoctors, BookAppointment, etc.
│   │   │   ├── Landing.tsx         # Public landing page
│   │   │   ├── Login.tsx           # Shared login page
│   │   │   ├── PatientRegister.tsx # Patient sign-up
│   │   │   └── DoctorRegister.tsx  # Doctor sign-up
│   │   ├── api.ts                  # Fetch wrapper & API client helpers
│   │   ├── App.tsx                 # Main app router & auth state
│   │   └── types.ts                # Shared TypeScript interfaces
│   ├── package.json
│   └── vite.config.ts
│
└── server/                         # Node.js + Express + MongoDB Backend
    ├── config/
    │   └── db.js                   # MongoDB connection setup
    ├── controllers/                # Route business logic (auth, patient, doctor, appointment)
    ├── middleware/                 # JWT auth, role checks, & global error handler
    ├── models/                     # Mongoose schemas (User, Patient, Doctor, Appointment)
    ├── routes/                     # Express API route definitions
    ├── package.json
    └── server.js                   # Express app entry point
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v18+ recommended)
- **npm** or **pnpm**
- **MongoDB** (local instance or MongoDB Atlas URI)

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/KunaiDebnath/MediLink.git
cd MediLink
```

### 2️⃣ Backend Setup (`server/`)
```bash
cd server
npm install
```

Create a `.env` file inside `server/`:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key
```

Start the backend server:
```bash
# Development mode (with nodemon)
npm run dev

# Production mode
npm start
```
> The server runs on `http://localhost:5000` by default.

### 3️⃣ Frontend Setup (`Client/`)
Open a new terminal in the project root:
```bash
cd Client
npm install
```

*(Optional)* Create a `.env` file inside `Client/` if pointing to a custom backend URL (Vite proxies `/api` to `http://localhost:5000` in development by default):
```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend dev server:
```bash
npm run dev
```

---

## 📡 API Reference

<details>
<summary><b>🔐 Authentication Routes</b> (<code>/api/auth</code>)</summary>

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register/patient` | Public | Register a new patient account |
| `POST` | `/api/auth/register/doctor` | Public | Register a new doctor account |
| `POST` | `/api/auth/login` | Public | Authenticate user & return JWT |
| `GET` | `/api/auth/me` | Protected | Fetch currently authenticated user |

</details>

<details>
<summary><b>👤 Patient Routes</b> (<code>/api/patients</code>)</summary>

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/patients/profile` | Patient | Get logged-in patient profile |
| `PUT` | `/api/patients/profile` | Patient | Update logged-in patient profile |

</details>

<details>
<summary><b>🩺 Doctor Routes</b> (<code>/api/doctors</code>)</summary>

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/doctors` | Public | List all registered doctors |
| `GET` | `/api/doctors/:id/slots` | Public | Get available booking slots for a doctor |
| `GET` | `/api/doctors/profile` | Doctor | Get logged-in doctor profile |
| `PUT` | `/api/doctors/profile` | Doctor | Update logged-in doctor profile |
| `PUT` | `/api/doctors/availability` | Doctor | Update doctor availability schedule |

</details>

<details>
<summary><b>📅 Appointment Routes</b> (<code>/api/appointments</code>)</summary>

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/appointments` | Protected | Book a new appointment |
| `GET` | `/api/appointments/my` | Patient | Get patient's appointments |
| `PUT` | `/api/appointments/:id/cancel` | Patient | Cancel an appointment |
| `GET` | `/api/appointments/doctor` | Doctor | Get doctor's appointments |
| `PUT` | `/api/appointments/:id/confirm` | Doctor | Confirm an appointment |
| `PUT` | `/api/appointments/:id/reject` | Doctor | Reject an appointment |
| `PUT` | `/api/appointments/:id/complete` | Doctor | Mark an appointment as completed |

</details>

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

<div align="center">

Made with ❤️ for better healthcare access • **MediLink**

</div>

