# ResumeStudio — Truth-Preserving AI Resume Tailoring & ATS Studio

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Render-0F4C3A?style=for-the-badge&logo=render&logoColor=white)](https://resumestudio-1zhh.onrender.com)
[![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19%20%2B%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

**ResumeStudio** is a full-stack web application that analyzes, scores, and tailors resumes to target Job Descriptions **without hallucinating fake skills, metrics, or work history**. Instead of fabricating claims that fail technical interviews, ResumeStudio parses your authentic resume structure, identifies ATS requirement gaps, elicits real hands-on evidence from you, and exports clean, ATS-safe **PDF** and **DOCX** resumes you can defend with confidence.

🔗 **Live Application:** https://resumestudio-1zhh.onrender.com

---

## Table of Contents

- [Core Highlights](#core-highlights)
- [Architecture & Workflow](#architecture--workflow)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [API Endpoints](#api-endpoints)
- [Getting Started Locally](#getting-started-locally)
- [Environment Variables](#environment-variables)
- [Production Deployment (Render)](#production-deployment-render)
- [Development Progress & Milestones](#development-progress--milestones)

---

## Core Highlights

### 1. Universal Zero-Drop Resume Parsing Engine
Designed to handle real-world resumes across single-column, 2-column Canva templates, LaTeX, Word tables, and plain-text formats:
- **PDF & DOCX Extraction:** Powered by `pdf-parse` and `mammoth`, normalizing multi-column layouts and encoding artifacts into structured sections.
- **50+ Section Synonyms:** Automatically recognizes 11 standard section categories (`Summary`, `Impact`, `Expertise`, `Technical Toolkit`, `Experience`, `Projects`, `Education`, `Certifications`, `Recognition`, `Publications`, `Languages`) while **preserving your exact original section titles and order**.
- **Zero-Drop Custom Section Fallback:** Non-standard sections (e.g., *Patents*, *Volunteer Work*, *Positions of Responsibility*) are preserved verbatim as custom sections — zero candidate text is discarded.
- **17+ Bullet Styles & Universal Date Parsing:** Handles Unicode/numbered bullets (`•`, `-`, `*`, `▪`, `◦`, `►`, `1.`, etc.) and date ranges including 4-digit years (`2021 – 2024`) and 2-digit apostrophe formats (`Jun '21 – Present`).
- **Anti-Breakage Wrapping Protection:** Re-attaches wrapped continuation lines and sub-labels (e.g., `Responsibilities:`, `Domain:`) to their parent entries instead of creating phantom jobs or projects.

### 2. Config-Driven ATS Scoring Engine (`v2.1.0`)
- Deterministic rule-based scoring (`ScoringEngine`, `RuleFactory`, `scoringRules.json`) evaluating experience duration, production engineering impact, AI/ML frameworks, MLOps, distributed systems, DevOps/CI-CD, backend/frontend stacks, cloud, and databases.
- Applies a **3.0× mandatory requirement multiplier** and partial credit scoring to reflect real ATS screening behavior.
- Tracks **Initial Score vs. Tailored Score** across every job application with interactive progress visualizations (`ScoreRing` & `ScoreGraph`).

### 3. Truth-Preserving Evidence Elicitation (Anti-Hallucination)
- Extracts missing mandatory and preferred requirements from the target Job Description.
- Guides the candidate through an interactive **Evidence Q&A** (`yes`, `limited`, `no`, `skip`) to capture genuine hands-on proof before rewriting.
- **Strict Grounding:** Never injects unverified tech stacks, fabricated companies, or synthetic sections that do not exist in the candidate's uploaded resume or verified evidence.

### 4. Interactive Tailor Studio & Responsive Diff View
- **Desktop Side-by-Side Comparison** showing Original vs. Tailored resumes with toggleable green keyword/change highlights.
- **Mobile-First View:** Cleanly defaults to the Tailored resume on mobile devices with one-tap switching to the Original resume.
- **AI Summary Variant Generator:** Optional Gemini-powered summary tailoring backed by deterministic fallbacks.
- **Version Snapshots & Approval:** Save, review, and approve tailored versions per application.

### 5. ATS-Safe Vector PDF & DOCX Export
- **PDF Export (`PDFKit`):** Generates crisp, selectable, machine-readable vector PDFs preserving authentic candidate section order and hyperlinks.
- **DOCX Export (`JSZip`):** Builds standards-compliant Word `.docx` documents ready for recruiter edits or ATS portals.

### 6. Security, Auth & Scalability
- JWT Access + Refresh token rotation stored in `HttpOnly` secure cookies (`app.set("trust proxy", 1)` for Render).
- Instant onboarding with atomic MySQL transactions, password reset OTP verification (Resend / Nodemailer SMTP), Cloudinary profile avatar hosting, and strict per-user account data isolation.
- Configurable MySQL connection pooling (`DB_CONNECTION_LIMIT`, default `25`) and lightweight `/api/health` endpoint for zero-downtime monitoring.
- Persistent **Light & Dark Mode** UI built with React 19, Redux Toolkit, and Tailwind CSS v4.

---

## Architecture & Workflow

```mermaid
flowchart LR
    A["Upload Resume (PDF / DOCX) + Job Description"] --> B["Universal Document Parser (Zero-Drop)"]
    B --> C["Deterministic ATS Scoring Engine v2.1"]
    C --> D["Gap Analysis & Evidence Q&A Modal"]
    D --> E["Truth-Preserving Tailoring Service"]
    E --> F["Interactive Tailor Studio (Diff & Approval)"]
    F --> G["Vector PDF (PDFKit) & DOCX (JSZip) Export"]
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, Redux Toolkit, React Router v7, Tailwind CSS v4, Axios, Lucide React |
| **Backend** | Node.js (ESM), Express 5, MySQL (`mysql2/promise`), Multer, JWT, Bcrypt, Cookie Parser |
| **Parsing & Export** | `pdf-parse`, `mammoth`, `pdfkit`, `jszip` |
| **AI & Media / Email** | Google Gemini API (optional summary tailoring), Cloudinary, Resend / Nodemailer |
| **Deployment** | Unified Single-Service Deployment on Render (Express serves compiled Vite SPA + REST API) |

---

## Project Structure

```text
resumeStudio/
├── package.json                       # Unified root build & start scripts for Render
├── README.md
├── backendNodeJs/
│   ├── package.json
│   └── src/
│       ├── index.js                   # Server bootstrap & DB connection check
│       ├── app.js                     # Express app, CORS, health check, SPA static serving
│       ├── config/
│       │   └── scoringRules.json      # ATS rule weights, terms & thresholds (v2.1.0)
│       ├── controller/
│       │   ├── user.controller.js     # Auth, profile, OTP password reset, account lifecycle
│       │   └── resume.controller.js   # Upload, scoring, evidence Q&A, tailoring, export
│       ├── db/
│       │   ├── index.js               # MySQL connection pool (configurable limit & SSL)
│       │   ├── schema.sql             # Full relational schema
│       │   └── migrate.js             # Schema migration runner
│       ├── middleware/
│       │   ├── auth.middleware.js     # JWT verification & refresh token rotation
│       │   ├── multer.middleware.js   # PDF/DOCX & avatar upload handling
│       │   └── handleMulterError.middleware.js
│       ├── model/
│       │   ├── user.model.js          # User CRUD & atomic registration transactions
│       │   └── resume.model.js        # Resumes, applications, evidence & versions
│       ├── routes/
│       │   ├── auth.route.js          # /api/v1/auth
│       │   ├── user.route.js          # /api/v1/users
│       │   └── resume.route.js        # /api/v1/resumes
│       ├── services/
│       │   ├── scoring/               # ScoringEngine, Rule, RuleFactory
│       │   ├── tailoring.service.js   # Universal parser & truth-preserving tailoring engine
│       │   ├── export.service.js      # Vector PDF (PDFKit) & DOCX (JSZip) exporters
│       │   └── user.service.js
│       └── utils/
│           ├── documentParser.js      # PDF & DOCX text extraction
│           ├── cloudinary.js          # Profile image uploads
│           ├── sendOtp.js             # Email delivery (Resend / SMTP)
│           └── apiError.js / apiResponse.js / asyncHandler.js
└── frontendReactJs/
    ├── package.json
    └── src/
        ├── api/client.js              # Axios instance with cookie auth & token refresh
        ├── components/                # Navbar, Footer, ResumePreview, EvidenceModal, ScoreRing, ScoreGraph, Toast, Protected
        ├── pages/                     # Landing, Login, Register, ForgotPassword, Dashboard, TailorStudio, ResumeViewer, Profile, Pricing
        └── store/                     # Redux slices (authSlice, resumeSlice, themeSlice)
```

---

## Database Schema

Defined in [`backendNodeJs/src/db/schema.sql`](backendNodeJs/src/db/schema.sql):

- `users` — Accounts, hashed passwords, credits, subscription status, and profile images
- `subscriptions` — Plan types (`single_update`, `five_pack`, `six_month`), status, and validity
- `resumes` — Uploaded original resumes and structured `parsed_content` JSON
- `job_applications` — Target role/company, JD text, extracted requirements, initial & updated scores, and tailored preview JSON
- `evidence_items` — Candidate-verified Q&A responses mapped to specific JD requirements
- `resume_versions` — Approved version snapshots, score snapshots, and export download counts
- `credit_transactions` — Credit balance ledger
- `password_reset_otps` — Hashed OTP records with expiry and attempt tracking

---

## API Endpoints

### Health & Auth
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health check (`200 OK`) |
| `POST` | `/api/v1/auth/refresh-token` | Rotate access & refresh tokens |

### Users (`/api/v1/users`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/register` | Register a new account |
| `POST` | `/login` | Sign in with email & password |
| `POST` | `/logout` | Clear auth cookies (authenticated) |
| `GET` | `/me` | Fetch current authenticated user profile |
| `PATCH` | `/update-details` | Update profile details & avatar image |
| `PATCH` | `/update-password` | Change password |
| `POST` | `/forgot-password` / `/verify-otp` / `/reset-password` | OTP-based password recovery |
| `DELETE` | `/delete-account` | Permanently delete account & cascade user data |

### Resumes & Tailoring (`/api/v1/resumes`) *(All Authenticated)*
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/upload` | Upload PDF/DOCX resume + Job Description and run initial ATS analysis |
| `GET` | `/my-resumes` | List user's uploaded resumes and job applications |
| `DELETE` | `/:resumeId` | Delete a resume and associated applications |
| `GET` | `/dashboard/score-history` | Fetch overall ATS score history for dashboard charts |
| `GET` | `/applications/:applicationId/history` | Fetch version score timeline for an application |
| `GET` / `POST` | `/applications/:applicationId/evidence` | Get or submit candidate Evidence Q&A responses |
| `POST` | `/applications/:applicationId/tailor` | Generate truth-preserving tailored resume & updated ATS score |
| `POST` | `/applications/:applicationId/generate-summary` | Generate tailored summary variants |
| `POST` | `/applications/:applicationId/versions/:versionId/approve` | Approve a tailored resume version |
| `GET` | `/applications/:applicationId/versions/:versionId/export?format=pdf\|docx` | Download ATS-safe PDF or DOCX |

---

## Getting Started Locally

### Prerequisites
- **Node.js** `v18+` (recommended `v20+`)
- **MySQL** `8.x` (local or cloud MySQL like Aiven / PlanetScale / Railway)

### 1. Clone the Repository
```bash
git clone https://github.com/hosurVijay/resumeStudios.git
cd resumeStudios
```

### 2. Configure Environment Variables
Create `backendNodeJs/.env` (see [Environment Variables](#environment-variables) below).

### 3. Install Dependencies & Run Database Migrations
```bash
# Install backend & frontend dependencies
npm --prefix backendNodeJs install
npm --prefix frontendReactJs install

# Create MySQL tables
npm --prefix backendNodeJs run migrate
```

### 4. Start Development Servers
Run in two terminals:

```bash
# Terminal 1 — Backend API (default port 8000)
npm --prefix backendNodeJs run dev
```

```bash
# Terminal 2 — Frontend Vite Dev Server (default port 5173)
npm --prefix frontendReactJs run dev
```

---

## Environment Variables

### Backend (`backendNodeJs/.env`)
```env
PORT=8000
NODE_ENV=development
CORS_ORIGIN=http://localhost:5173

# MySQL Database
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_db_password
DB_DATABASE=resumestudio
DB_SSL=false
DB_CONNECTION_LIMIT=25

# JWT & Cookies
ACCESS_TOKEN_SECRET=your_access_secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=your_refresh_secret
REFRESH_TOKEN_EXPIRY=10d
RESET_TOKEN_SECRET=your_reset_secret
RESET_TOKEN_EXPIRY=15m
COOKIE_SECURE=false
COOKIE_SAMESITE=lax

# Optional: Gemini AI Summary Tailoring
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.5-flash

# Optional: Cloudinary (Profile Avatars)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Optional: Email Delivery (Resend or SMTP)
RESEND_API_KEY=your_resend_key
RESEND_FROM=noreply@yourdomain.com
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your_email
SMTP_PASS=your_app_password
```

### Frontend (`frontendReactJs/.env`) *(Only needed if hosting frontend separately)*
```env
VITE_API_URL=http://localhost:8000
```
*(In unified single-service deployment on Render, the frontend automatically uses same-origin `/api/...` routes.)*

---

## Production Deployment (Render)

ResumeStudio is configured for **Unified Single-Service Deployment** via the root [`package.json`](package.json):

- **Build Command:** `npm run build`
  *(Installs backend dependencies, installs frontend dependencies, and builds `frontendReactJs/dist`)*
- **Start Command:** `npm start`
  *(Runs `node backendNodeJs/src/index.js`, serving both `/api/*` and the compiled React SPA)*
- **Health Check / Keep-Alive Endpoint:** `GET /api/health`

---

## Development Progress & Milestones

- **Backend Foundation & Auth:** Built Express 5 REST API, MySQL relational schema & migrations, JWT HTTP-only cookie authentication, Multer upload middleware, Cloudinary integration, and PDF/DOCX text extraction.
- **ATS Scoring Engine (`v2.1.0`):** Implemented config-driven multi-domain rule evaluation with mandatory multipliers, gap analysis, and score history tracking.
- **React 19 Frontend & Tailor Studio:** Built Landing page, Dashboard with score charts, Evidence Q&A modal, Tailor Studio with desktop side-by-side diff & mobile-friendly toggle, Profile management, and Light/Dark theme persistence.
- **Unified Render Launch:** Consolidated frontend + backend into a single Render web service, resolved SMTP registration blocking with instant onboarding & atomic transactions, and enforced strict per-user data isolation.
- **Universal Resume Hardening (1000+ User Readiness):** Added 17+ Unicode bullet normalization, 2-digit & 4-digit universal date range parsing, 50+ section synonyms with zero-drop custom section fallbacks, anti-breakage wrapped-bullet attachment, and increased MySQL connection pooling.

---

## Author

Built by **Vijayendra Sudhir Hosur** — [GitHub](https://github.com/hosurVijay)
