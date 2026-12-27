## 3. AlumniPulse — Verified Alumni Networking, Referrals & Mentorship

**Live Application:** [alumnipulse-dhruv.netlify.app](https://alumnipulse-dhruv.netlify.app)

> **Note:** The full source code repository is currently kept **private** during academic submissions. Live deployed application is active above, and I am happy to walk through the architecture, database schema, and codebase during an interview.

**AlumniPulse** is a verified college alumni networking, job referral, and 1-on-1 mentorship platform built to connect students, graduates, and the placement cell in one focused workspace.

> Currently, mentor recommendations and job skill-match percentages use deterministic rule-based matching logic. AI-powered resume analysis and smart summaries are planned as future enhancements.

### Screenshots

| Landing Page | Alumni Directory & Recommendations |
| :---: | :---: |
| ![AlumniPulse Landing Page](screenshots/alumnipulse-landing.png.png) | ![Alumni Directory](screenshots/alumnipulse-directory.png.png) |

| Job Referral Board & Incoming Requests | 1-on-1 Mentorship & 3-Point Action Plans |
| :---: | :---: |
| ![Job Referral Board](screenshots/alumnipulse-referrals.png.png) | ![Mentorship Hub](screenshots/alumnipulse-mentorship.png.png) |

### Core Capabilities

#### Student
* **Alumni Directory & Recommendations:** Browse Placement Cell–approved alumni by department, batch year, company, and skills, with rule-based mentor recommendations tailored to student goals.
* **Job Referral Board:** View internal openings shared by alumni with live Skill-Match %, missing skills, and experience level indicators.
* **Mandatory Resume-Backed Requests:** Submit referral requests only after completing a 3-point readiness checklist, attaching a PDF resume (with file preview/remove support), and adding a cover note.
* **Live Referral Tracking:** Track request status (`Pending`, `Referred`, `Rejected`), read mentor feedback/next-steps notes, and access official application portal links after referral.
* **1-on-1 Mentorship Booking:** Filter available IST weekend slots by date, book conflict-free sessions, add them to Google Calendar in one click, join meetings, and view saved 3-point action plans.
* **Self-Service Profile Editor:** Update department, batch year, target role, and skills directly from the app.

#### Alumni (Mentor)
* **Verification-Gated Access:** Only Placement Cell–approved alumni can publish job referrals or open mentorship slots.
* **Post Job Referrals:** Publish internal openings with company name, role title, experience level, required skills, and optional official job links.
* **Incoming Referral Request Tracker:** Review student requests alongside Skill-Match % and securely open attached PDF resumes via signed URLs.
* **Refer / Decline with Feedback Notes:** Mark requests as `Referred` or `Rejected` with optional next-steps notes or Referral IDs. Marking a request as `Referred` automatically awards **+15 Karma points**.
* **Mentorship Slot Management:** Publish weekend slots with start/end times (IST) and Google Meet/Zoom links, then save structured 3-point session summaries (*Strengths*, *Areas to Improve*, *Recommended Resources*).
* **Karma Leaderboard:** Earn recognition points from completed mentorship bookings and referrals.

#### Admin (Placement Cell)
* **Analytics Dashboard:** Monitor total students, verified alumni, job referrals, and mentorship bookings via clean KPI cards.
* **Department-Wise Distribution:** Interactive bar chart showing alumni representation across departments.
* **Alumni Verification Queue:** Approve or revoke alumni verification status in one click to keep the network trustworthy.

### Tech Stack
* **Frontend:** React, Vite, Tailwind CSS, Lucide Icons, Recharts
* **Backend & Database:** Supabase (PostgreSQL, Authentication, Storage, RLS Policies, Triggers, RPC Functions)
* **Deployment:** Netlify (Continuous Deployment from GitHub)

### Future Enhancements
* [ ] **AI Resume Analyzer & ATS Scoring:** Automatic skill extraction and resume feedback on PDF upload.
* [ ] **AI Semantic Mentor Matching:** Career-goal and resume-aware mentor recommendations.
* [ ] **AI Session Summary Drafting:** Convert quick mentor bullet points into structured 3-point action plans.
* [ ] **Email & Notification Alerts:** Notify students on referral status changes and upcoming booked sessions.
* [ ] **Pre-Session Q&A / Messaging:** Lightweight chat between student and mentor before a scheduled session.

---

## Author

**Dhruv Berwa**
GitHub: [@dhruvberwa](https://github.com/dhruvberwa)
