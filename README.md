<div align="center">

# PropAssist AI

**AI-assisted real estate sales platform: multilingual enquiry handling, lead management, site visits, bookings and verified payments in one system.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-propassist--frontend.onrender.com-C8814F?style=for-the-badge)](https://propassist-frontend.onrender.com)
[![GitHub](https://img.shields.io/badge/GitHub-sakibgitacc%2FPropAssist--AI-181717?style=for-the-badge&logo=github)](https://github.com/sakibgitacc/PropAssist-AI)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D-000000?logo=threedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express_4-339933?logo=nodedotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?logo=postgresql&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socketdotio&logoColor=white)
![Groq](https://img.shields.io/badge/AI-Groq_LLM-F55036)
![Razorpay](https://img.shields.io/badge/Payments-Razorpay-0C2451)
![Jitsi](https://img.shields.io/badge/Video-Jitsi_Meet-97979A)
![Swagger](https://img.shields.io/badge/API_Docs-Swagger_UI-85EA2D?logo=swagger&logoColor=black)

</div>

PropAssist AI is a full-stack platform for residential property developers. A buyer can ask a multilingual AI assistant about projects, enquire, book a site visit, chat with a sales executive, pay a booking amount through Razorpay and receive a receipt and allotment letter. Sales teams manage the same pipeline from role-specific dashboards.

> **Live application:** [https://propassist-frontend.onrender.com](https://propassist-frontend.onrender.com)

---

## Table of Contents

1. [Introduction](#introduction)
2. [Live Demo](#live-demo)
3. [Application Screenshots](#application-screenshots)
4. [Key Features](#key-features)
5. [Technology Stack](#technology-stack)
6. [Application Architecture](#application-architecture)
7. [Role-Based Workflow](#role-based-workflow)
8. [Project Structure](#project-structure)
9. [Installation and Local Setup](#installation-and-local-setup)
10. [Environment Variables](#environment-variables)
11. [API Documentation](#api-documentation)
12. [Testing and Quality Assurance](#testing-and-quality-assurance)
13. [Deployment](#deployment)
14. [AI-Assisted Development Experience (Code0)](#ai-assisted-development-experience-code0)
15. [Challenges and Solutions](#challenges-and-solutions)
16. [Known Limitations](#known-limitations)
17. [Future Enhancements](#future-enhancements)
18. [Author and Contact](#author-and-contact)

---

## Introduction

Property developers typically handle buyer interest across disconnected tools: enquiry forms, phone calls, spreadsheets, messaging apps and separate payment records. That causes predictable problems:

| Problem | How PropAssist AI addresses it |
| :--- | :--- |
| Manual enquiry handling | An AI assistant answers project questions and captures leads automatically. |
| Slow responses to buyers | The assistant replies immediately in English, Hindi or Gujarati and can hand over to a human. |
| Untracked or duplicated leads | Leads are de-duplicated by phone and email, with assignment history and internal notes. |
| Complicated booking | Buyers pick a unit and pay through Razorpay; the server verifies the payment signature before recording it. |
| Site visit scheduling conflicts | Slot booking runs inside a database transaction that enforces slot capacity. |
| Payment and document tracking | Verified payments generate PDF receipts; fully paid bookings produce allotment letters. |
| Buyer and sales team communication gaps | In-app chat (Socket.IO), WhatsApp click-to-chat, Jitsi video consultations and WebRTC audio calls. |

---

## Live Demo

| Resource | Link |
| :--- | :--- |
| Deployed frontend | [https://propassist-frontend.onrender.com](https://propassist-frontend.onrender.com) |
| Source code | [https://github.com/sakibgitacc/PropAssist-AI](https://github.com/sakibgitacc/PropAssist-AI) |

Notes:

- The frontend is hosted on Render. On Render's free tier, services can take a short while to wake up after inactivity, so the first request may be slow.
- Buyers can self-register at `/login`. Staff accounts are provisioned by an administrator.
<!-- EDIT: add the verified backend URL and demo-account instructions here if you want them public. See the review notes delivered with this README. -->

---

## Application Screenshots

Screenshots are from the deployed application. Click any image to open it full size.

### Authentication and Buyer Portal

<table>
  <tr>
    <td align="center" width="50%"><a href="docs/screenshots/01-login-persona.jpg"><img src="docs/screenshots/01-login-persona.jpg" alt="Login and registration"></a><br><sub><b>Login and registration</b></sub></td>
    <td align="center" width="50%"><a href="docs/screenshots/02-buyer-dashboard.jpg"><img src="docs/screenshots/02-buyer-dashboard.jpg" alt="Buyer dashboard"></a><br><sub><b>Buyer dashboard</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><a href="docs/screenshots/03-buyer-enquiries.jpg"><img src="docs/screenshots/03-buyer-enquiries.jpg" alt="My enquiries"></a><br><sub><b>My enquiries</b></sub></td>
    <td align="center" width="50%"><a href="docs/screenshots/04-ai-advisor-multilingual.png"><img src="docs/screenshots/04-ai-advisor-multilingual.png" alt="AI property advisor in Gujarati"></a><br><sub><b>Multilingual AI property advisor (Gujarati)</b></sub></td>
  </tr>
</table>

### Communication and Video Consultations

<table>
  <tr>
    <td align="center" width="50%"><a href="docs/screenshots/08-in-app-chat.png"><img src="docs/screenshots/08-in-app-chat.png" alt="In-app chat"></a><br><sub><b>In-app chat with a Sales Executive</b></sub></td>
    <td align="center" width="50%"><a href="docs/screenshots/05-video-consultation-request.jpg"><img src="docs/screenshots/05-video-consultation-request.jpg" alt="Video consultation request"></a><br><sub><b>Video consultation request</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><a href="docs/screenshots/06-video-consultation-room.png"><img src="docs/screenshots/06-video-consultation-room.png" alt="Consultation room ready"></a><br><sub><b>Consultation room ready</b></sub></td>
    <td align="center" width="50%"><a href="docs/screenshots/07-jitsi-video-call.png"><img src="docs/screenshots/07-jitsi-video-call.png" alt="Live Jitsi video meeting"></a><br><sub><b>Live Jitsi video meeting</b></sub></td>
  </tr>
</table>

### Payments

<table>
  <tr>
    <td align="center" width="50%"><a href="docs/screenshots/09-buyer-payments-ledger.jpg"><img src="docs/screenshots/09-buyer-payments-ledger.jpg" alt="Buyer payment ledger"></a><br><sub><b>Payment ledger (Razorpay)</b></sub></td>
    <td></td>
  </tr>
</table>

### Admin and Sales Team Dashboards

<table>
  <tr>
    <td align="center" width="50%"><a href="docs/screenshots/10-super-admin-dashboard.jpg"><img src="docs/screenshots/10-super-admin-dashboard.jpg" alt="Super Admin dashboard"></a><br><sub><b>Super Admin dashboard</b></sub></td>
    <td align="center" width="50%"><a href="docs/screenshots/11-sales-head-dashboard.jpg"><img src="docs/screenshots/11-sales-head-dashboard.jpg" alt="Sales Head dashboard"></a><br><sub><b>Sales Head dashboard</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><a href="docs/screenshots/12-sales-executive-dashboard.jpg"><img src="docs/screenshots/12-sales-executive-dashboard.jpg" alt="Sales Executive dashboard"></a><br><sub><b>Sales Executive dashboard</b></sub></td>
    <td></td>
  </tr>
</table>
| 11 | Booking and payment | Property booking | `property-booking.png` | Buyer dashboard |
| 12 | Real-time communication | In-app chat | `real-time-chat.png` | Dashboard chat modal |
| 13 | Real-time communication | Video consultation | `video-consultation.png` | `/call/:token` |

<!--
Uncomment each block once the image exists in docs/screenshots/.

### Authentication and User Experience
![Landing page](docs/screenshots/landing-page.png)
*Cinematic landing page.*
![Login and registration](docs/screenshots/login-register.png)
*Login and buyer registration.*

### Buyer Portal
![Project listing](docs/screenshots/property-listing.png)
![Buyer dashboard](docs/screenshots/buyer-dashboard.png)

### Admin and Sales Dashboards
![Super Admin dashboard](docs/screenshots/admin-dashboard.png)
![Sales Executive dashboard](docs/screenshots/sales-executive-dashboard.png)

### AI Property Assistant
![AI property assistant](docs/screenshots/ai-property-assistant.png)

### Lead and Site Visit Management
![Lead management](docs/screenshots/lead-management.png)
![Site visit management](docs/screenshots/site-visit-management.png)

### Booking and Payment Management
![Property booking](docs/screenshots/property-booking.png)
![Payment management](docs/screenshots/payment-management.png)

### Real-Time Communication
![Real-time chat](docs/screenshots/real-time-chat.png)
![Video consultation](docs/screenshots/video-consultation.png)
-->

---

## Key Features

Legend: **Core** means the feature works with no third-party credentials. **Optional** means it needs external credentials, or falls back to a simulator or local engine when they are absent.

### Authentication and Security

| Feature | Details | Status |
| :--- | :--- | :--- |
| JWT authentication | Bearer tokens signed with `JWT_SECRET`; each request re-loads the user from the database. | Core |
| Password hashing | `bcryptjs` (10 rounds). | Core |
| Role-based access control | `requireRole` middleware on the backend; `ProtectedRoute` on the frontend. | Core |
| Public registration is buyer-only | Any `role` sent to `/api/auth/register` is ignored; staff are created via `/api/auth/create-staff`. | Core |
| First Super Admin lock | `/api/auth/first-super-admin` is locked once an admin exists (covered by tests). | Core |
| Request validation | Zod schemas via the `validateBody` middleware. | Core |
| Audit log | `AuditLog` model with an admin-only read endpoint. | Core |
| Supabase Auth sync, Row Level Security | Optional Supabase sign-in/registration; RLS policies are provided in `database/rls_policies.sql`. | Optional |

### Property Management

- Project listing and detail endpoints (public) with images and a fact sheet per project.
- Unit inventory (`Unit` model: tower, floor, configuration, areas, base price) with statuses `Available`, `Blocked`, `Booked`, `Allotted`.
- Fact sheet editor for Admin and Sales Head (`PUT /api/projects/:id/factsheet`).

### AI Property Assistant

- Groq chat completions; model comes from `GROQ_MODEL` (default `llama-3.3-70b-versatile`).
- English, Hindi and Gujarati responses.
- Answers are grounded in each project's fact sheet; the system prompt forbids inventing prices, RERA numbers or discounts.
- Conversations and messages are stored; a human-handoff endpoint (`POST /api/ai/handoff`) exists.
- **Offline fallback:** without a valid `GROQ_API_KEY`, a built-in rule-based engine replies in the three languages. *(Optional integration, fallback is Core.)*

### Lead Management

- Lead capture (`POST /api/leads`) with duplicate detection by normalised phone and email; duplicates return HTTP 409 for unauthenticated flows or update the existing record for authenticated buyers.
- Manual lead assignment (`POST /api/leads/:id/assign`) restricted to Admin and Sales Head. Each assignment is recorded in `LeadAssignment`, in one transaction with the lead update.
- Internal notes, status pipeline (`New`, `Contacted`, `Qualified`, `Visit Scheduled`, `Visited`, `Negotiation`, `Converted`, `Lost`), follow-up scheduler (`FollowUp`) and in-app notifications.
- Executives see only leads assigned to them; reassignment removes the previous executive's access (covered by tests).

### Site Visit Management

- Admin and Sales Head create slots with a capacity; buyers book, cancel and reschedule.
- Booking and rescheduling run in Prisma interactive transactions that re-check `bookedCount < capacity`, so concurrent requests cannot overbook a slot.
- Reminder records are created for bookings. `POST /api/reminders/process` marks due reminders as **Simulated**; it does not send real messages.

### Booking and Payment

- Razorpay order creation, then server-side HMAC-SHA256 signature verification (`crypto.timingSafeEqual`) before a payment is marked verified.
- Webhook endpoint with signature verification; payments carry a unique `idempotencyKey` and `receiptNumber`.
- Unverified payments do not produce receipts (covered by tests).
- PDF receipts and allotment letters generated with PDFKit.
- Property booking links a buyer to a unit; paid percentage drives status (`Confirmed (Token Paid)`, `Confirmed (10% Advance Paid)`, `Fully Paid & Allotted`). Admin and Sales Head can update booking status.
- Without Razorpay keys, a **test-mode simulator** is used. *(Optional integration.)*

### Communication

| Capability | Implementation | Credentials needed |
| :--- | :--- | :--- |
| In-app real-time chat | Socket.IO rooms per conversation, typing indicators, read receipts, unread notifications | None |
| WhatsApp click-to-chat | Server generates `wa.me` links with English/Hindi/Gujarati templates and logs `WHATSAPP_LINK_OPENED`. This opens WhatsApp; it does not send messages through an API. | None |
| Video consultations | Jitsi Meet (`meet.jit.si` by default) via secure call tokens (`/call/:token`) | None |
| WebRTC audio calls | Peer-to-peer audio, signalling through Socket.IO, Google public STUN server | None |
| SMS | `sms.service.js` (SMS gateway integration for staff) | `SMS_API_KEY` and related (Optional) |

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, JavaScript (JSX), Vite 5, Tailwind CSS 3, React Router 6, Axios, Recharts, Socket.IO client, Three.js with React Three Fiber and Drei, GSAP, Leaflet, Lucide icons |
| **Backend** | Node.js, Express 4, REST APIs, Socket.IO 4, Zod, JSON Web Tokens, bcryptjs, PDFKit, Swagger UI |
| **Database** | Prisma ORM 5, PostgreSQL (Supabase in production), Supabase JS client, SQL scripts for RLS |
| **AI** | Groq API, default model `llama-3.3-70b-versatile` (configurable) |
| **Integrations** | Razorpay, Jitsi Meet, WebRTC, WhatsApp click-to-chat (`wa.me`) |
| **Tooling** | Git, GitHub, Postman (collection in `docs/`), Node's built-in test runner |

The application does **not** use MongoDB and is not a MERN application. The data layer is PostgreSQL through Prisma.

---

## Application Architecture

```mermaid
flowchart TD
    subgraph Client["React Frontend (Vite)"]
        UI["Pages and role dashboards"]
        Guard["ProtectedRoute and AuthContext"]
        API["Axios client with JWT interceptor"]
        WS["Socket.IO client"]
    end

    subgraph Server["Express.js Backend"]
        MW["Middleware: CORS, JSON parsing, authenticateToken, requireRole, Zod validation"]
        subgraph Services["REST route modules and services"]
            AUTH["Auth and Users"]
            PROJ["Projects and Fact Sheets"]
            LEAD["Lead Management"]
            SLOT["Site Visit Slots and Bookings"]
            BOOK["Property Booking"]
            PAY["Payments and Receipts"]
            AI["AI Assistant"]
            CHAT["Chat, Calls, Communication"]
            ANALYTICS["Analytics, Audit, Integrations"]
        end
        SOCK["Socket.IO service"]
        PDF["PDF service"]
    end

    DB[("PostgreSQL via Prisma ORM")]

    subgraph External["External services"]
        GROQ["Groq LLM API"]
        RZP["Razorpay"]
        JITSI["Jitsi Meet"]
        SUPA["Supabase Auth and Storage"]
        WA["WhatsApp wa.me links"]
        STUN["Google STUN (WebRTC)"]
    end

    UI --> Guard --> API
    API -->|"HTTPS and Bearer JWT"| MW
    WS <-->|"WebSocket"| SOCK
    MW --> AUTH & PROJ & LEAD & SLOT & BOOK & PAY & AI & CHAT & ANALYTICS
    PAY --> PDF
    BOOK --> PDF
    AUTH & PROJ & LEAD & SLOT & BOOK & PAY & AI & CHAT & ANALYTICS & SOCK --> DB
    AI --> GROQ
    PAY --> RZP
    AUTH --> SUPA
    CHAT --> WA
    CHAT --> JITSI
    SOCK -.->|"signalling"| STUN
```

### Request-response lifecycle

1. A React page calls the Axios client in `frontend/src/api/client.js`. The base URL is `VITE_API_URL` (with `/api` appended if missing), or `/api` in development, which Vite proxies to `http://localhost:5000`.
2. An interceptor attaches `Authorization: Bearer <token>` from `localStorage` (`propassist_token`).
3. Express parses the body, then `authenticateToken` verifies the JWT and loads the user from the database. `requireRole` checks permissions where the route needs it, and `validateBody` validates input with Zod.
4. The route handler queries PostgreSQL through Prisma. Multi-step writes (slot booking, lead assignment) use transactions.
5. The handler returns JSON of the form `{ success, ... }`. Errors use `{ success: false, error }`, with a `details` array for validation errors. Unknown routes return a 404 JSON body and unhandled errors return a generic 500.
6. On a 401 the frontend client clears the stored token and user (except on `/login`, `/chat` and `/call` pages; see `client.js`). Real-time events (chat, typing, call signalling) travel over Socket.IO rather than REST.

---

## Role-Based Workflow

`ADMIN` and `SUPER_ADMIN` are treated as equivalent by the authorization middleware and the frontend router, so "Super Admin" below covers both.

| Capability | Super Admin | Sales Head | Sales Executive | Buyer |
| :--- | :-: | :-: | :-: | :-: |
| Home dashboard route | `/admin/dashboard` | `/sales-head/dashboard` | `/executive/dashboard` | `/buyer/dashboard` |
| Browse projects, use AI assistant | Yes | Yes | Yes | Yes |
| Book site visits | Yes | Yes | Yes | Yes |
| View leads | All | All | Assigned only | Own enquiries only |
| Assign / reassign leads | Yes | Yes | No | No |
| Delete leads | Yes | Yes | No | No |
| Lead detail and notes | Yes | Yes | Assigned leads | No |
| Manage visit slots (`/slots`) | Yes | Yes | No | No |
| Edit project fact sheets (`/factsheets`) | Yes | Yes | No | No |
| Analytics (`/analytics`) | Yes | Yes | Own scope | No |
| Create staff accounts | Any role | Sales Executives only | No | No |
| Manage organizations | Yes | No | No | No |
| Read audit logs | Yes | No | No | No |
| Update property booking status / allotment | Yes | Yes | No | No |
| Create payment, view own receipts, download allotment letter | n/a | n/a | n/a | Yes (own records only) |
| Start calls with leads | Yes | Yes | Assigned leads | Request a consultation |
| Send SMS | Yes | Yes | Yes | No |

Typical flow: a buyer enquires (via the AI assistant or a form) and a lead is created; a Sales Head or Admin assigns it to an executive; the executive follows up by chat, WhatsApp or video and schedules a site visit; the buyer books a unit and pays through Razorpay; the payment is verified, a receipt is issued and, once fully paid, the allotment letter is available.

---

## Project Structure

```text
PropAssist-AI/
├── backend/
│   ├── prisma/schema.prisma        # Prisma schema (PostgreSQL)
│   ├── scripts/verify-supabase.js
│   ├── src/
│   │   ├── server.js               # Express app, route mounting, health check, Swagger
│   │   ├── worker.js               # Background reminder worker (see Known Limitations)
│   │   ├── routes/                 # One module per API area (auth, leads, slots, payments, ...)
│   │   ├── services/               # Groq, AI, Razorpay, Socket.IO, PDF, WhatsApp, SMS, Supabase
│   │   ├── middleware/             # auth.js (JWT, roles), validate.js (Zod)
│   │   ├── db/                     # Prisma client, seed.js, check.js
│   │   ├── docs/swagger.js         # OpenAPI document
│   │   └── scripts/                # Seed and admin setup scripts
│   ├── tests/                      # node:test suites (API, security/roles, integrations, collaboration)
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── pages/                  # Landing, Login, role dashboards, leads, slots, chat, ...
│   │   ├── components/             # layout/, common/ (chat, call, WhatsApp modals), 3D/scroll sections
│   │   ├── context/AuthContext.jsx
│   │   ├── api/client.js           # Axios instance with JWT interceptor
│   │   └── utils/roleRoutes.js     # Role to dashboard mapping
│   ├── public/assets/              # Project imagery and hero video
│   └── vite.config.js              # Dev server on 5173 with /api proxy to :5000
├── database/                       # schema.postgresql.prisma, supabase_schema.sql, RLS SQL, migrations/
├── docs/                           # ARCHITECTURE.md, Postman collection and environment
├── scripts/                        # setup.js, setup-super-admin.js
├── deployment.md                   # Render deployment runbook
└── package.json                    # Root convenience scripts
```

---

## Installation and Local Setup

### Prerequisites

- Node.js 18 or newer (the setup script enforces this)
- npm
- Git
- A **PostgreSQL** database. A free [Supabase](https://supabase.com) project works, or a local PostgreSQL server. `backend/prisma/schema.prisma` declares `provider = "postgresql"`.

### 1. Clone and install

```bash
git clone https://github.com/sakibgitacc/PropAssist-AI.git
cd PropAssist-AI

cd backend
npm install

cd ../frontend
npm install
```

### 2. Configure the backend

```bash
cd ../backend
cp .env.example .env
```

Edit `backend/.env`:

- Set `DATABASE_URL` and `DIRECT_URL` to your PostgreSQL connection strings.
- Set `JWT_SECRET` to a long random value. Generate one with `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`.
- Add `GROQ_API_KEY`, `RAZORPAY_*` and Supabase values only if you want those integrations; the app runs without them.

> The `DATABASE_URL="file:./dev.db"` SQLite default in `.env.example` does not match the current Prisma schema (PostgreSQL). Use a PostgreSQL URL.

### 3. Create tables and seed demo data

```bash
npm run db:generate     # prisma generate
npm run db:migrate      # prisma db push
npm run db:seed         # idempotent demo users, projects, units
npm run db:check        # optional connectivity check
```

The repository also provides a one-command alternative from the root: `npm run setup`.

### 4. Run the application

```bash
# Terminal 1: API on http://localhost:5000
cd backend
npm run dev

# Terminal 2: frontend on http://localhost:5173
cd frontend
npm run dev
```

The Vite dev server proxies `/api` to `http://localhost:5000`, so no frontend `.env` is needed locally.

Other scripts (all verified in the `package.json` files):

| Command | Purpose |
| :--- | :--- |
| `npm run dev:watch` (backend) | Start the API with Node's `--watch` |
| `npm run worker` (backend) | Start the background worker (see [Known Limitations](#known-limitations)) |
| `npm run setup:admin` (backend) | Create the first Super Admin |
| `npm run seed:all` (backend) | Run the extended seed script |
| `npm run build` (frontend) | Production build into `frontend/dist` |

Local URLs: API health check at `http://localhost:5000/api/health`, Swagger UI at `http://localhost:5000/api/docs`.

---

## Environment Variables

Backend variables read by the source code (`backend/.env`):

| Variable | Required | Description |
| :--- | :--- | :--- |
| `DATABASE_URL` | Yes | PostgreSQL connection string. For Supabase use the pooled connection (port 6543, `pgbouncer=true`). |
| `DIRECT_URL` | Yes for Prisma CLI | Direct PostgreSQL connection (port 5432) used for schema push. |
| `JWT_SECRET` | Yes in production | Signs access tokens. The code falls back to a built-in default if unset, so always set your own. |
| `JWT_EXPIRES_IN` | No | Token lifetime, default `7d`. |
| `PORT` | No | API port, default `5000`. |
| `NODE_ENV` | No | `development`, `production` or `test`. |
| `FRONTEND_URL` | No | Frontend origin. |
| `GROQ_API_KEY` | No | Enables the Groq LLM. Without it the local fallback engine answers. |
| `GROQ_MODEL` | No | Default `llama-3.3-70b-versatile`. |
| `RAZORPAY_KEY_ID` | No | Razorpay key ID. Without keys, a test simulator is used. |
| `RAZORPAY_KEY_SECRET` | With Razorpay | Used for payment signature verification. |
| `RAZORPAY_WEBHOOK_SECRET` | With webhooks | Used to verify webhook signatures. |
| `SUPABASE_URL` | No | Enables Supabase Auth and Storage integration. |
| `SUPABASE_ANON_KEY` | With Supabase | Public client key. |
| `SUPABASE_SERVICE_ROLE_KEY` | With Supabase | Server-only secret. Never expose it to the browser. |
| `JITSI_DOMAIN` | No | Default `meet.jit.si`. |
| `SMS_API_KEY`, `SMS_SENDER_ID`, `SMS_DLT_TE_ID` | No | SMS gateway settings. |
| `INITIAL_SETUP_SECRET`, `INITIAL_ADMIN_EMAIL`, `INITIAL_ADMIN_PASSWORD`, `INITIAL_ADMIN_NAME`, `INITIAL_ADMIN_PHONE` | No | Used by the first Super Admin setup flow. |

Frontend (set in the hosting dashboard for production builds):

| Variable | Required | Description |
| :--- | :--- | :--- |
| `VITE_API_URL` | Production only | Backend base URL. `/api` is appended automatically if missing. |

`.env.example` also lists `BACKEND_URL`, `JWT_REFRESH_SECRET` and `JWT_ACCESS_EXPIRES_IN`; the current source does not read these.

Never commit `.env` files. They are listed in `.gitignore`.

---

## API Documentation

Interactive documentation is served by the backend at **`/api/docs`** (Swagger UI), and a Postman collection with a local environment is in [`docs/`](docs/). Health check: `GET /api/health`.

**Authentication:** send `Authorization: Bearer <jwt>` on protected routes. Obtain a token from `POST /api/auth/login` or `/api/auth/register`.

**Responses:** JSON with `success` (boolean). Failures return `{ "success": false, "error": "..." }`; validation failures add `details: [{ field, message }]`. Status codes used include 400, 401 (no token), 403 (invalid token or insufficient role/ownership), 404, 409 (conflicts such as duplicate leads or full slots) and 500.

Paths below are relative to `/api`. "Auth" means a valid JWT is required; roles are listed where restricted.

### Authentication

| Method | Path | Access |
| :--- | :--- | :--- |
| POST | `/auth/login` | Public |
| POST | `/auth/register` | Public (buyer only) |
| POST | `/auth/forgot-password` | Public |
| POST | `/auth/first-super-admin` | Public until an admin exists |
| POST | `/auth/create-staff` | Admin, Sales Head |
| GET | `/auth/me` | Auth |
| GET | `/auth/executives` | Auth |
| GET | `/auth/users` | Admin, Sales Head |
| GET, PUT | `/users/profile` | Auth |
| GET | `/users/buyers` | Staff |
| GET, POST | `/users` | Admin, Sales Head |

### Properties

| Method | Path | Access |
| :--- | :--- | :--- |
| GET | `/projects`, `/projects/:id` | Public |
| PUT | `/projects/:id/factsheet` | Admin, Sales Head |

### Leads and follow-ups

| Method | Path | Access |
| :--- | :--- | :--- |
| GET | `/leads`, `/leads/:id` | Auth (scoped by role) |
| POST | `/leads` | Public (enquiry) |
| PATCH, PUT | `/leads/:id` | Auth (executives: own leads) |
| POST | `/leads/:id/assign` | Admin, Sales Head |
| POST | `/leads/:id/notes` | Auth |
| DELETE | `/leads/:id` | Admin, Sales Head |
| GET, POST | `/follow-ups` | Auth |
| GET | `/follow-ups/stats` | Auth |
| PATCH, DELETE | `/follow-ups/:id` | Auth |

### Site visits

| Method | Path | Access |
| :--- | :--- | :--- |
| GET | `/slots` | Public |
| POST | `/slots` | Admin, Sales Head |
| PATCH | `/slots/:id/toggle` | Admin, Sales Head |
| POST | `/slots/book` (alias `/slots/bookings`, `/bookings`) | Public |
| GET | `/slots/bookings`, `/slots/bookings/:id` (alias `GET /bookings`) | Auth |
| PATCH | `/slots/bookings/:id/cancel`, `/slots/bookings/:id/reschedule` | Auth |
| GET | `/reminders` | Auth |
| POST | `/reminders/process` | Auth (simulated dispatch) |

### Booking

| Method | Path | Access |
| :--- | :--- | :--- |
| POST, GET | `/property-bookings` | Auth |
| PATCH | `/property-bookings/:id/status` | Admin, Sales Head |
| GET | `/property-bookings/:id/allotment-letter` | Auth (buyers: own records only) |

### Payments

| Method | Path | Access |
| :--- | :--- | :--- |
| POST | `/payments/order` | Auth |
| POST | `/payments/verify` | Auth |
| GET | `/payments` | Auth |
| GET | `/payments/:id/receipt` | Auth (buyers: own records only) |
| POST | `/payments/webhook` | Razorpay (signature verified) |

### AI assistant

| Method | Path | Access |
| :--- | :--- | :--- |
| POST | `/ai/chat` | Optional auth |
| GET | `/ai/active` | Optional auth |
| GET | `/ai/conversations`, `/ai/conversations/:id` | Auth |
| POST | `/ai/handoff` | Public |

### Chat

| Method | Path | Access |
| :--- | :--- | :--- |
| GET | `/chat/conversations` | Auth |
| POST | `/chat/conversations/initiate` | Auth |
| GET, POST | `/chat/conversations/:id/messages` | Auth (participants only) |
| POST | `/chat/conversations/:id/read` | Auth |

Real-time events (Socket.IO): `join_conversation`, `leave_conversation`, `send_message`, `typing`, `mark_read`, and `webrtc_call_user` / `webrtc_answer_call` / `webrtc_ice_candidate` / `webrtc_end_call` for audio-call signalling.

### Communication and calls

| Method | Path | Access |
| :--- | :--- | :--- |
| GET | `/whatsapp/templates` | Public |
| POST | `/whatsapp/link` | Auth |
| POST | `/sms/send` | Staff |
| GET | `/communications` | Auth |
| POST | `/calls/create` (alias `/calls/start`) | Staff |
| POST | `/calls/request` | Auth |
| POST | `/calls/:id/accept` | Staff |
| POST | `/calls/:id/cancel` | Auth |
| POST | `/calls/:id/status` | Currently unauthenticated |
| GET | `/calls/session/:token`, `/calls/history` | Auth / optional auth |

### Admin, analytics and integrations

| Method | Path | Access |
| :--- | :--- | :--- |
| GET, POST | `/organizations` | Admin |
| PUT | `/organizations/:id` | Admin |
| PATCH | `/organizations/:id/status` | Admin |
| GET | `/audit-logs` | Admin |
| GET | `/analytics/dashboard`, `/analytics/charts` | Auth (no role restriction in the API; executives are scoped to their own data) |
| GET | `/integrations/status` | Currently unauthenticated; returns masked keys only |
| POST | `/integrations/test/:id` | Currently unauthenticated |

---

## Testing and Quality Assurance

The backend uses Node's built-in test runner (`node:test`) with four suites in `backend/tests/`:

| Suite | Focus |
| :--- | :--- |
| `api.test.js` | Health, sessions, projects, lead creation and duplicate detection, assignment, AI chat and handoff, slot booking and overbooking, call tokens, analytics |
| `security-roles.test.js` | Role isolation between buyers and between executives, forged query parameters, receipt and allotment-letter access, lead reassignment revoking access, invalid payment signatures, unverified payments, concurrent unit booking, SMS authorization, first-admin lock, buyer-only registration |
| `integrations-and-supabase.test.js` | Integration status endpoint, secret masking, handshake tests for Supabase, WhatsApp, Jitsi, WebRTC, Socket.IO, Groq and Razorpay |
| `whatsapp-and-collaboration.test.js` | WhatsApp formatting and multilingual templates, consultation request and accept flow, call-session authorization, in-app chat (initiate, send, unread counts, mark read, access control) |

**Running the tests**

The tests are integration tests that use the real Prisma client and the database from `backend/.env`. Use a disposable database, never production.

```bash
cd backend
npm run db:migrate && npm run db:seed   # prepare the schema and seed users
npm test                                # all suites, run serially
npm run test:integration                # api.test.js only
npm run test:roles                      # security-roles.test.js only
```

**Test results:** *[EDIT: paste your own verified pass/fail counts and date after running `npm test`.]*

Manual API testing can use the Postman collection in `docs/PropAssist_AI_Backend.postman_collection.json` with `docs/PropAssist_AI_Local.postman_environment.json`. The frontend has no automated test suite.

---

## Deployment

Documented in [`deployment.md`](deployment.md). The architecture is two Render services plus a managed database.

| Component | Hosting | Configuration |
| :--- | :--- | :--- |
| Frontend | Render Static Site, live at [propassist-frontend.onrender.com](https://propassist-frontend.onrender.com) | Root `frontend`, build `npm install && npm run build`, publish `dist`, SPA rewrite `/*` to `/index.html`, env `VITE_API_URL` |
| Backend | Render Web Service | Root `backend`, build `npm install && npx prisma generate`, start `npm start` |
| Database | Supabase PostgreSQL | Pooled `DATABASE_URL` (port 6543) for runtime, `DIRECT_URL` (port 5432) for schema pushes |
| Background worker | Not deployed | See [Known Limitations](#known-limitations) |

**Production checklist**

- Set `NODE_ENV=production`, a strong unique `JWT_SECRET`, and all provider secrets in the Render dashboard, not in the repository.
- Set `VITE_API_URL` on the frontend to the backend URL.
- The backend currently allows all origins (`cors({ origin: '*' })`). Restrict this to the frontend origin for production hardening.
- Apply `database/rls_policies.sql` in Supabase if you rely on Row Level Security.

<!-- EDIT: add the backend URL here once you have confirmed it is live, e.g. API docs at <backend-url>/api/docs. -->

---

## AI-Assisted Development Experience (Code0)

Code0 was used as a development assistant for drafting, debugging and reviewing code. Every suggestion was read, tested and adjusted by me before it was committed. Architecture decisions, security rules and final code review were my own.

| Development Activity | How Code0 Assisted | Independent Verification | Final Outcome |
| :--- | :--- | :--- | :--- |
| REST API: site visit booking (`POST /api/slots/book`) | Helped design the booking flow so the capacity check and `bookedCount` update happen inside one Prisma transaction. | Sent concurrent requests from Postman; ran the overbooking test in `backend/tests/api.test.js`. | A slot cannot be booked beyond its capacity. |
| Payment security: Razorpay signature verification (`/api/payments/verify`) | Explained the HMAC-SHA256 signature check and a timing-safe comparison. | Submitted a tampered signature and confirmed HTTP 400; compared the logic with the Razorpay documentation. | Only verified payments are recorded and produce receipts. |
| AI assistant: multilingual replies and offline fallback | Helped structure the fact-sheet-grounded prompt and the English, Hindi and Gujarati fallback replies. | Chatted in all three languages with and without `GROQ_API_KEY`. | The assistant answers in three languages and works without an API key. |
| Real-time features: Socket.IO chat and WebRTC call signalling | Helped with room join, message and typing events and the call signalling flow. | Tested with two browser sessions; ran the chat tests in `whatsapp-and-collaboration.test.js`. | Buyers and executives chat in real time; non-participants are rejected. |
| Testing: role-based access and data isolation | Suggested test cases for buyer-versus-buyer and executive-versus-executive access. | Reviewed each assertion and ran `npm test` against a test database. | Cross-role access returns HTTP 403. |

---

## Challenges and Solutions

| Challenge | Solution implemented in the code |
| :--- | :--- |
| Keeping buyer and executive data isolated | Every lead, chat, call, receipt and allotment route scopes queries by the authenticated user's role and ownership. Reassigning a lead immediately removes the previous executive's access. Automated tests cover cross-buyer, cross-executive and query-parameter forgery cases. |
| Privilege escalation through registration | Public registration ignores any submitted role and always creates a buyer; Sales Heads can only provision Sales Executives; first-admin setup locks once an admin exists. |
| Concurrent site visit bookings | Booking and rescheduling use Prisma interactive transactions that re-read the slot and enforce capacity before incrementing `bookedCount`. |
| Double-booking a unit | `PropertyBooking.unitId` is unique and unit status moves `Available` to `Booked` to `Allotted`; a test covers simultaneous attempts. |
| Trusting payment results from the browser | The server recomputes the Razorpay HMAC-SHA256 signature with a timing-safe comparison, rejects mismatches with HTTP 400, uses a unique idempotency key per payment, and only issues receipts for verified payments. Webhooks are signature-checked. |
| Database connection exhaustion | Runtime queries use Supabase's PgBouncer pooled URL with `connection_limit=10` appended; migrations use the direct URL. |
| Reliable AI answers | The assistant is grounded in stored fact sheets with a guardrail prompt, and a local rule-based fallback keeps it working without an API key. |
| Real-time chat authorization | Socket.IO `join_conversation` and `send_message` re-check that the connected user belongs to the conversation before joining or posting. |
| Consistent API errors | Zod validation returns structured `details`; a 404 handler and a central error handler return uniform JSON. |

---

## Known Limitations

Stated plainly so the README matches the code:

- **Background worker:** `backend/src/worker.js` queries `prisma.siteVisitBooking`, which is not a model in the current schema (the model is `Booking`). The worker needs to be updated before it can run. Reminder dispatch through `POST /api/reminders/process` is simulated.
- **Lead allocation is manual.** Sales Heads and Admins assign leads. New enquiries without an explicit executive are routed to a default executive found by name. There is no automatic round-robin allocator.
- **SQLite local mode** mentioned in `.env.example` is not supported by the current PostgreSQL Prisma schema.
- **CORS** allows all origins.
- **Unauthenticated or loosely restricted endpoints:** `/api/integrations/status`, `/api/integrations/test/:id` and `/api/calls/:id/status` have no authentication, and `/api/analytics/*` accepts any authenticated role (the frontend only exposes analytics to staff).
- **Built-in demo accounts:** `backend/src/routes/auth.routes.js` contains a `BUILTIN_ACCOUNTS` map that auto-provisions demo users with fixed passwords on login. Remove or gate this before real production use.
- **Frontend tests:** none.

---

## Future Enhancements

These are not implemented today.

- Automatic lead allocation (round-robin or workload-based) with configurable rules.
- Repair and deploy the reminder worker, and send reminders through a real WhatsApp Business or SMS provider.
- Restrict CORS to known origins, authenticate the integration and call-status endpoints, add role checks to analytics, and remove default secret and demo-account fallbacks.
- Rate limiting and refresh-token rotation.
- Frontend component and end-to-end tests; CI pipeline running the backend suites.
- Document uploads (KYC) using Supabase Storage.
- Payment milestone schedules, refunds and e-invoicing.
- More languages for the assistant.

---

## Author and Contact

**Sakib Faiyaj Attar**

- GitHub: [github.com/sakibgitacc](https://github.com/sakibgitacc)
- Portfolio: [sakib-portfolio-rho.vercel.app](https://sakib-portfolio-rho.vercel.app)
- LinkedIn: [linkedin.com/in/sakibattar](https://www.linkedin.com/in/sakibattar)
