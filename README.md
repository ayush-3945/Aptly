# Aptly.AI

Skill-based ATS, job description scorer, Kanban hiring pipeline, and recruitment analytics built with React 19, Express 5, MongoDB, and Google Gemini 2.5 Flash.

[![CI Full-Stack Verification](https://github.com/ayush-3945/Aptly/actions/workflows/ci.yml/badge.svg)](https://github.com/ayush-3945/Aptly/actions/workflows/ci.yml)
[![Live Demo](https://img.shields.io/badge/Vercel-Live%20Demo-000000?style=flat-square&logo=vercel)](https://aptly-zeta.vercel.app)
[![Node.js 20+](https://img.shields.io/badge/Node.js-20+-339933?style=flat-square&logo=nodedotjs)](https://nodejs.org)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Gemini 2.5 Flash](https://img.shields.io/badge/Google%20Gemini-2.5%20Flash-4285F4?style=flat-square&logo=google)](https://ai.google.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

Live App: **[aptly-zeta.vercel.app](https://aptly-zeta.vercel.app)**

> **Note on Cold Starts:** The live backend is hosted on Render's free tier. After periods of inactivity, the first request may take **30–50 seconds** to wake the server (the UI displays a wake-up notice during loading).

---

## Quick Demo Accounts

Use the 1-click demo buttons on the homepage/login page, or sign in with:

| Role | Email | Password | What You Can Test |
| :--- | :--- | :--- | :--- |
| **Recruiter** | `recruiter@aptly.ai` | `password123` | Post jobs with live JD scoring, 6-stage Kanban pipeline, match score filtering, AI interview kit, pipeline analytics |
| **Candidate** | `candidate@aptly.ai` | `password123` | Browse jobs, view profile skill overlap, upload/parse PDF resume, preview fit score, apply and track stages |

---

## Why Aptly vs. Keyword-Only ATS Filters

| Dimension | Aptly.AI | Keyword-Only ATS Filters |
| :--- | :--- | :--- |
| **Evaluation Method** | LLM-based semantic matching (Gemini 2.5 Flash) across skills, experience, domain, and education (`40 / 30 / 20 / 10` weighting), with a labeled keyword fallback | Exact-string keyword counting |
| **Candidate Feedback** | Pre-apply preview score, matched/missing skills, and actionable tips for each missing skill | Silent screening or generic rejection |
| **Job Descriptions** | Live JD quality scorer with bias term scanner and AI-estimated pool size | Plain text form with no quality checks |
| **Pipeline Management** | 6-stage drag-and-drop Kanban board with match-tier filters and interview kits | Static applicant lists |

**Match Score Tiers:** `Strong Match` (`>= 75%`), `Moderate Match` (`>= 40%`, i.e., `40–74%`), `Low Match` (`< 40%`).

---

## Core Features

### Candidate Workflow
* **AI Resume Parsing:** Extracts text from uploaded PDFs via `pdf-parse` and structures contact details, skills, experience, and education.
* **Skill Overlap & Pre-Apply Score:** Job cards show plain profile skill overlap (`X of Y skills match your profile`), while pre-apply checks evaluate compatibility before submission.
* **Application Tracker:** Tracks submitted applications across all 6 pipeline stages.

### Recruiter Workflow
* **6-Stage Kanban Pipeline:** Drag-and-drop applicants across `Applied`, `Shortlisted`, `Interview`, `Offer`, `Hired`, and `Rejected` (`@dnd-kit`) with optimistic UI updates, score-threshold filters, and search.
* **JD Quality Scorer:** Real-time 1.5s debounced analysis on **Post a Job** covering clarity, specificity, inclusivity, competitiveness, structure, bias-language flags (e.g., *ninja*, *rockstar*, *guru*), and AI-estimated applicant pool size (omitted in fallback mode).
* **AI Interview Kit & Scheduler:** Generates 12 role- and skill-gap-targeted interview questions with printable export, plus interview date/time scheduling.
* **Pipeline Analytics:** Aggregates real database counts (or labeled baseline data if empty/offline) for conversion rate, average AI match score, AI vs. fallback evaluation mix, hiring funnel drop-off, top required skills, and rule-based/AI pipeline insights across Strong (`>= 75%`), Moderate (`>= 40%`), and Low (`< 40%`) tiers.

---

## Architecture & Resilience

```
Frontend (React 19 + Vite, Vercel)
   │  HTTPS / Bearer JWT (/api/* proxied to Render)
   ▼
API Server (Express 5, Render)
   │  Helmet • CORS Allowlist • Rate Limiters • RBAC
   ├──► Multer (5MB PDF limit) + pdf-parse ──► Gemini 2.5 Flash (JSON Schema)
   │                                              └── Fallback: ruleBasedMatcher.js
   └──► MongoDB Atlas (Users, Jobs, Applications, Interviews)
```

### Resilience & Fallbacks
* **AI Fallback (No Fabricated Metrics):** If Gemini is unconfigured, times out (35s limit), or errors, evaluations fall back to `ruleBasedMatcher.js` (`evaluationSource: 'fallback'`). Fallback scores use verified skill overlap only (`matchScore = skillsScore`), non-derived sub-scores and AI-estimated pool sizes are omitted, and the UI labels results as *"Keyword-based result (AI was unavailable)"*.
* **Code-Side Score Weighting:** When Gemini returns sub-scores (`skills`, `experience`, `domain`, `education`), the final score (`skills * 0.4 + experience * 0.3 + domain * 0.2 + education * 0.1`) and recommendation tier are computed deterministically in Node.js.
* **Server Unreachable Fallback:** If `/api/jobs` fails or the server is unreachable, the client displays static sample jobs with the notice *"Showing sample jobs (server unavailable). Applying is disabled."* and disables **Apply now** and **Check match** so no fake application can be submitted.

---

## REST API Reference

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/signup` | Public | Register a Candidate or Recruiter account |
| `POST` | `/api/auth/login` | Public | Authenticate user and issue 7-day Bearer JWT |
| `GET` | `/api/users/profile` | Bearer | Get authenticated user profile |
| `GET` | `/api/jobs` | Public | List jobs with search and filters |
| `GET` | `/api/jobs/:id` | Public | Get single job details |
| `POST` | `/api/jobs` | Recruiter | Create a new job posting |
| `POST` | `/api/jobs/score-jd` | Optional | Score JD quality, scan bias terms, and suggest rewrites |
| `POST` | `/api/jobs/:jobId/preview-match` | Optional | Preview candidate compatibility before applying |
| `POST` | `/api/applications` | Candidate | Submit application with PDF resume and match evaluation |
| `GET` | `/api/applications/my` | Candidate | Get candidate's submitted applications |
| `GET` | `/api/applications/job/:jobId` | Recruiter | Get applicants for a job |
| `PATCH` | `/api/applications/:id/status` | Recruiter | Update applicant Kanban stage |
| `POST` | `/api/interviews/generate-questions` | Optional | Generate 12 interview questions tailored to skill gaps |
| `POST` | `/api/interviews/schedule` | Recruiter | Schedule an interview |
| `GET` | `/api/analytics/insights` | Optional | Fetch pipeline metrics, funnel, and AI/rule insights |
| `GET` | `/api/health` | Public | Server, MongoDB connection, and Gemini mode status |

---

## Local Setup

### Prerequisites
* Node.js v20+ and npm v10+
* MongoDB (local instance or MongoDB Atlas URI)
* Google Gemini API key ([Google AI Studio](https://aistudio.google.com/))

### 1. Backend
```bash
git clone https://github.com/ayush-3945/Aptly.git
cd Aptly/JobMatch-AI
npm install
```

Create `JobMatch-AI/.env` (note: backend `src/config/db.js` and `scripts/seedDatabase.js` read `MONGO_URI`):
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key_minimum_32_chars
GEMINI_API_KEY=your_gemini_api_key
RESEND_API_KEY=your_resend_api_key_optional
CLIENT_URL=http://localhost:3000
```

Seed demo data and start the API server:
```bash
npm run seed
npm run dev
# Runs on http://localhost:5000
```

### 2. Frontend
In a second terminal from `JobMatch-AI/`:
```bash
cd client
npm install
npm run dev
# Vite runs on http://localhost:3000 (proxies /api to localhost:5000)
```

If `client/.env` points `VITE_API_URL` to a remote deployment, override it locally in `client/.env.development.local` (`VITE_API_URL=/api`) to test against `localhost:5000`.

---

## Security

* **HTTP Security Headers:** Express uses `helmet` middleware on the API, and Vercel configures `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy` in `client/vercel.json` (**MDN HTTP Observatory: Grade A+, 115/100**).
* **Rate Limiting:** General API (`200 req / 15 min`), auth routes (`25 req / 15 min`), AI/resume upload routes (`30 req / 15 min`), and public quick-match (`10 req / 15 min`, 20 KB body cap).
* **CORS Allowlist:** Explicit origin validation (`localhost`, `CLIENT_URL`, `https://aptly-zeta.vercel.app`, and `https://aptly*.vercel.app` preview origins).
* **Auth & RBAC:** 7-day signed Bearer JWT tokens (`JWT_SECRET`) with `candidateOnly` and `recruiterOnly` route guards.
* **Upload Validation:** Multer restricts resume uploads to `.pdf` MIME type + extension and a **5 MB** max file size.

---

## Known Limitations

* **Keyword Fallback Mode:** When Gemini is unavailable or times out, matching uses keyword overlap (`ruleBasedMatcher.js`) and hides non-derived sub-scores and pool-size estimates.
* **Public Demo Credentials:** Demo recruiter and candidate credentials (`password123`) are intentionally public for 1-click evaluation.
* **Optional Email Delivery:** Transactional emails via Resend only dispatch when a valid `RESEND_API_KEY` is configured; otherwise email payloads are logged in the server console.
* **Free-Tier Cold Starts:** Initial requests to the live Render backend after idle periods take ~30–50 seconds.

---

## License

MIT License — see [LICENSE](LICENSE). Built by [Ayush Kumar Pandey](https://github.com/ayush-3945).
