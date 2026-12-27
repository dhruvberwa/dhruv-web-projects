## 2. Supportive Moderation Dashboard (SMD)

**Live Application:** [supportive-moderation-dashboard.netlify.app](https://supportive-moderation-dashboard.netlify.app)

> **Note:** The full source code repository is currently kept **private** during academic submissions. Live deployed application is active above, and I am happy to walk through the architecture, database schema, and codebase during an interview.

A full-stack, real-time AI-powered customer support moderation dashboard built with **React**, **Supabase**, and **Google Gemini AI**. SMD automatically analyses incoming customer messages for sentiment and toxicity, flags harmful content in real time, lets admins draft empathetic AI replies, enforces custom moderation policies, and secures data access using PostgreSQL Row-Level Security (RLS).

### Screenshots

| Landing Page | User Live Feed |
| :---: | :---: |
| ![SMD Landing Page](screenshots/smd-landing.png) | ![SMD User Feed](screenshots/smd-user-feed.png) |

| Admin Analytics & Moderation Dashboard |
| :---: |
| ![SMD Admin Dashboard](screenshots/smd-admin-dashboard.png) |

### Key Features
* **Real-Time Live Feed:** Powered by Supabase PostgreSQL Realtime subscriptions—new messages, AI sentiment classifications, support replies, and moderation status updates appear across connected clients instantaneously without page reloads.
* **Automated AI Moderation (Gemini Edge Function):** Every incoming message triggers a Supabase Edge Function (`analyze-message` using `gemini-3-flash-preview`) that classifies sentiment (`Positive`, `Neutral`, `Negative`), detects verbal abuse/threats/spam, applies custom moderation policies, generates a flagging reason, and automatically hides flagged messages based on channel rules.
* **AI Auto-Reply Suggestions (`draft-reply`):** Moderators can click **Draft Reply** on any `Negative` or `Flagged` message to generate a calm, polite, context-aware response draft via Gemini AI, edit it inline, and publish it directly beneath the user's message as a visible **Support Reply** card.
* **Custom Moderation Policy Settings:** Admins can configure community rules directly from the dashboard—adjusting **Strictness Levels** (`Relaxed`, `Balanced`, `Strict`), managing comma-separated **Custom Banned Keywords / Phrases**, and toggling per-channel **Auto-Hide Rules** (`#general`, `#support`, `#billing`, `#feedback`).
* **Interactive Analytics & Trend Charts:** Built with **Recharts** to give admins visual visibility into **Sentiment Trends** (`Positive`, `Negative`, `Flagged`) and **Channel Volume Breakdown** (`Safe` vs. `Flagged`) over time.
* **Role-Based Access Control (RBAC) & Row-Level Security (RLS):**
  * **Admin (`ROLE: ADMIN`):** Full visibility across all messages (including `HIDDEN` alerts), live KPI counters, analytics charts, policy settings, AI reply drafting, and one-click moderation actions (`Approve`, `Hide`, `Delete`).
  * **Standard User (`ROLE: USER`):** Isolated at the database level via PostgreSQL RLS policies—standard users can post messages and view approved posts, their own submissions, and admin support replies, while hidden toxic content from others remains invisible.
* **Multi-Criteria Search & Filtering:** Instant client-side filtering by keyword/user email, support channel (`#general`, `#support`, `#billing`, `#feedback`), sentiment (`Positive`, `Neutral`, `Negative`, `Flagged Only`), and moderation status (`Approved`, `Pending`, `Hidden`).
* **Live KPI Metrics:** Real-time summary cards tracking **Total Messages**, **Positive Sentiment**, **Negative Sentiment**, and **Flagged Alerts**.

### System Architecture

```text
React Frontend (Vite + Auth + Recharts)
   |
   |-- 1. INSERT Message / Policy Update --> Supabase PostgreSQL DB (messages, profiles, moderation_policies)
   |<-- 5. Realtime Update -----------------      |
   |                                              |-- 2. DB Webhook --> Edge Function: analyze-message
   |-- 4. Draft Reply (Invoke) ---------------------------------------> Edge Function: draft-reply
                                                                              |
                                                                              |-- 3. Analyze / Draft --> Google Gemini AI (gemini-3-flash-preview)
                                                                              
### Tech Stack
* **Frontend:** React, Vite, Tailwind CSS, Lucide Icons, Recharts
* **Backend & Database:** Supabase (PostgreSQL, Auth, Realtime, Edge Functions, Database Webhooks)
* **AI Engine:** Google Gemini API (`gemini-3-flash-preview`)
* **Security:** PostgreSQL Row-Level Security (RLS) & Role-Based Access Control (RBAC)
* **Deployment:** Netlify (SPA Routing configured via `netlify.toml`)

### Roadmap
* [x] **AI Auto-Reply Suggestions:** Context-aware, empathetic support reply drafts using Gemini AI (`draft-reply`).
* [x] **Interactive Analytics & Trend Charts:** Sentiment trends and channel-wise volume charts built with Recharts.
* [x] **Custom Moderation Policy Rules:** Admin panel for strictness levels, custom banned keywords, and per-channel auto-hide toggles.
* [ ] **Automated Webhook Alerts:** Slack / Email notifications for high-severity flagged messages.
* [ ] **Audit Log History:** Moderation audit trail recording which admin approved, hid, or deleted specific messages.
* [ ] **Multi-Modal Image Moderation:** Scan uploaded image attachments for unsafe content.

---

## Author

**Dhruv Berwa**
GitHub: [@dhruvberwa](https://github.com/dhruvberwa)
