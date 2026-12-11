# MyXL: an HR system built for a real 100-person firm

MyXL is the HR system I build and run for XL KPO, an accounting and KPO firm with 100+ staff across Ahmedabad, Mumbai and Jamnagar. Before MyXL, hiring lived in one flat Excel sheet and staff records lived in Zoho. Today HR runs recruitment and staff records in MyXL, in production.

I'm a 3rd-year CSE student and the only developer. The source code is private because the app holds real people's data, so this page explains what it does and how it is built.

> Every screenshot here uses generated demo data. No real candidate or employee appears on this page.

![Pipeline board](screenshots/1-pipeline.png)

## What it does

**Recruitment (live since October 2026)**
- A pipeline board from Applied to Hired, with interview rounds, who took each interview, and offer tracking
- Openings with job-description files, and a searchable candidate database with server-side filters and paging
- CV upload with auto-fill: the CV is parsed and an LLM (Groq) pre-fills the application for HR to check
- Excel export, so HR is never locked in
- 545 candidates imported from the old Excel tracker straight into production

**People (shipped December 2026)**
- Employee records with job and pay history, exits, and an activity history of every change
- Staff import from Zoho (113 people) and export back to Excel
- An org chart you drill into team by team, with search and a warning when a manager leaves with people still reporting to them
- Users & roles: admins and HR see different things, and logins are handed out as one-time links

| | |
|---|---|
| ![Candidates](screenshots/2-candidates.png) | ![Candidate profile](screenshots/3-candidate-profile.png) |
| ![Employees](screenshots/4-employees.png) | ![Org chart](screenshots/5-org-chart.png) |
| ![Users and roles](screenshots/6-users-roles.png) | ![Openings](screenshots/7-openings.png) |

## Stack

| Layer | Choice |
|---|---|
| Frontend | React 19, TypeScript (strict), Vite, Tailwind v4, TanStack Query |
| Backend | Node.js, Express |
| Database | PostgreSQL with JSONB, numbered migrations through a runner |
| Files | Cloudflare R2 (S3 API) for CVs and job descriptions |
| Hosting | Render: one web service serves the API and the built app from one origin, with managed Postgres in the same region (Singapore) |
| CI | GitHub Actions: tests (node:test), build, Semgrep, gitleaks |

## Security choices

The app holds salaries and personal details of real people, so security was designed in from the start.

- **Deny by default.** Every API route needs a session and a named permission. A missing permission answers 404, not 403, so a user can't even learn that a page exists.
- **Sessions** are server-side, with a 2-hour idle and 12-hour absolute timeout, and logins are rate-limited on email + IP.
- **CSRF:** a same-origin check on every request that changes data.
- **A strict Content Security Policy** and security headers via helmet. One origin means no CORS surface.
- **Nobody sees anyone's password:** new logins and resets use single-use links, never a password sent over chat or email.
- **Data minimisation:** Aadhaar, PAN and bank details are deliberately not stored.
- **Personal data stays out of logs and URLs:** the request log drops query strings, search terms never go in the URL, form drafts live only in memory, and server errors are logged without PII.
- **SQL:** parameterised queries only, and malformed ids are rejected before they reach the database.
- **CI:** Semgrep static analysis and gitleaks secret scanning run on every push.

## What I learned

- **Model the data the way users actually work.** I copied HR's own Excel columns, quirks included, rather than the tidy process I would have designed. Free-text fields like "45k" or "15 days" keep the original text, with a normalised number beside it only when it can be derived.
- **Stage and status are separate axes.** "Where is this candidate in the process" and "are they still in play" looked like one field until they weren't.
- **Test every create flow, not just edits.** An insert path once broke silently because I had only tested editing.
- **Production behaves differently from dev.** A strict CSP blocks things the dev server never complains about.

## What's next

Attendance and leave, then projects, tasks and performance tracking for the firm's client work.

---

Built by **Vedant Zala** · [LinkedIn](https://linkedin.com/in/vedantzala) · [vedant.zala24@gmail.com](mailto:vedant.zala24@gmail.com)

Happy to walk through the code on a call.
