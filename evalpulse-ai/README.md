## 1. EvalPulse AI — Multi-Tenant AI Coding Assessment Platform

**Live Application:** [evalpulse-ai.netlify.app](https://evalpulse-ai.netlify.app)

> **Note:** The full source code repository is currently kept **private** during academic submissions. Live deployed application is active above, and I am happy to walk through the architecture, database schema, and codebase during an interview.

**EvalPulse AI** is a multi-tenant, AI-assisted technical coding assessment and decision-support platform built for modern engineering hiring workflows. It combines an in-browser timed Monaco code editor with mandatory written complexity justifications, automated asymptotic Big-O analysis, behavioral focus telemetry, side-by-side cohort benchmarking, adaptive follow-up interview questions, human-vs-AI scoring calibration, transparent candidate feedback (XAI), and enterprise reporting exports.

### Screenshots

| Landing Page | Recruiter Command Dashboard |
| :---: | :---: |
| ![EvalPulse Landing Page](screenshots/evalpulse-landing.png.png) | ![Recruiter Dashboard](screenshots/evalpulse-recruiter.png.png) |

| Candidate Coding Sandbox (Monaco IDE) | Side-by-Side Cohort Skill Radar |
| :---: | :---: |
| ![Candidate Editor](screenshots/evalpulse-editor.png.png) | ![Cohort Skill Radar](screenshots/evalpulse-radar.png.png) |

### Core Capabilities
* **Multi-Tenant Organization Isolation:** Enforced at the PostgreSQL database layer via Row-Level Security (RLS) with strict role separation (`ADMIN`, `RECRUITER`, `CANDIDATE`) across organizations, assessments, and submissions.
* **Recruiter Assessment Command:** Author coding challenges across 14+ programming languages (JavaScript, TypeScript, Python, Java, C++, Scala, Go, Rust, SQL, and more) with starter templates, target Big-O bounds, and one-click WhatsApp invite sharing.
* **Timed Candidate Coding Sandbox:** Distraction-free Monaco IDE with live countdown timer, automatic submission on expiry, anti-reset `sessionStorage` state recovery, and mandatory written approach & Time/Space complexity justification.
* **4-Pillar Evaluation Rubric & Big-O Review:** Evaluates submissions via a secure Supabase Edge Function (Gemini API) across:
  1. **Algorithmic Correctness** (`0–100`)
  2. **Code Quality & Readability** (`0–100`)
  3. **Edge-Case Handling** (`0–100`)
  4. **Explanation Alignment** (`0–100`)
* **Behavioral Focus Telemetry & Session Integrity Index:** Tracks browser tab switches and clipboard paste events during active sessions to compute a deterministic Integrity Index (`max(0, 100 - 10 * tab_switches - 15 * pastes)`).
* **Enterprise Reporting Pipeline:** One-click printable A4 Candidate Evaluation Dossiers (PDF) and ATS-compatible CSV cohort exports (including calibration metrics).
* **Platform Governance (Super Admin Console):** Read-only monitoring dashboard displaying registered organizations, global assessment activity, evaluation health, and `is_active` access control toggles while preserving multi-tenant privacy.

### Core AI Research Modules
* **Recruiter AI Core (3 Modules):**
  1. **Multi-Candidate Cohort Benchmarking & 4-Axis Skill Radar:** Interactive SVG radar visualization and side-by-side matrix comparing 2–3 shortlisted candidates across *Correctness*, *Code Quality*, *Edge Cases*, and *Explanation Alignment*.
  2. **Adaptive Follow-Up Question Generator:** Generates **5 sharp, language-specific technical interview questions** grounded strictly in each candidate's submitted code, logic flaws, and written complexity notes.
  3. **Human vs. AI Scoring Calibration (MAE & Agreement):** Records an independent `Human Score (0–100)` alongside the AI score to compute live **Absolute Error**, **Mean Absolute Error (MAE)**, and **High Agreement %** ($\le 10$ points gap).
* **Candidate AI Core (2 Modules):**
  1. **Anonymous Percentile Rank:** Privacy-preserving benchmarking powered by a tie-aware PostgreSQL `SECURITY DEFINER` RPC (`get_candidate_percentile`) without exposing peer identities or scores.
  2. **Transparent 4-Pillar Rubric & Actionable Roadmap (XAI):** Clear progress bars across all four rubric pillars with approach verification and concrete refactoring hints.

### Tech Stack
* **Frontend:** React 19, Vite, Tailwind CSS, Lucide Icons, `@monaco-editor/react`
* **Backend & Database:** Supabase (PostgreSQL, Auth, Realtime Subscriptions, Edge Functions, RPC Functions, Row-Level Security)
* **AI Evaluation Engine:** Google Gemini API (server-side via Supabase Edge Functions with strict JSON output)
* **Visualization & Reporting:** Custom 4-Axis SVG Radar Engine, Isolated Iframe PDF Dossier Generator, Native CSV Exporter
* **Deployment:** Netlify (Continuous Deployment from GitHub)

### System Architecture (3-Tier Serverless Multi-Tenant Flow)

| Tier | Stack | Core Responsibility |
| :--- | :--- | :--- |
| **Client Tier** | React 19, Vite, Tailwind CSS, Monaco Editor | Role-based UI, timed coding sandbox, live telemetry, SVG radar charts, and PDF/CSV exports |
| **Backend & Data Tier** | Supabase (PostgreSQL, Auth, RLS, RPC, Realtime) | Multi-tenant isolation, authentication, JSONB storage, privacy-preserving RPCs, and live state sync |
| **AI Evaluation Tier** | Supabase Edge Functions (TypeScript/Deno), Gemini API | Secure server-side code evaluation, Big-O verification, XAI feedback, and 5 follow-up question generation |
