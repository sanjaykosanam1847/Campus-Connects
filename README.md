# CampusConnect — Frontend (Static Demo)

A static, framework-free HTML/CSS/JS build of the CampusConnect UI —
"Learn from Seniors. Crack Your Dream Offer."

This is **frontend only**, with mock data in `js/data.js` standing in
for the real API. No build step, no dependencies — open `index.html`
directly in a browser, or serve the folder with any static server.

## Pages
- `index.html` — dashboard: hero stats, trending companies, recent placements, top contributors
- `auth.html` — login / register tabs, college-email validation
- `profiles.html` — senior directory with search, filters, pagination
- `profile-detail.html` — full profile (`?id=sr1` etc.), strategy, tips, linked interview experience
- `resumes.html` — resume repository, filterable table, bookmarking
- `experiences.html` — interview experiences, difficulty filter pills
- `companies.html` — per-company hiring process + alumni
- `resources.html` — roadmaps/PDFs/notes hub, type filter
- `admin.html` — sidebar dashboard: approvals, spam queue, content management, analytics

## Design system
Tokens and components live in `css/style.css`. The signature element is
the **credential card** — senior profiles, resumes, and resources are
all rendered as certificate/ID-card-style panels with a dashed
tear-edge and punch-hole, echoing the real artifacts (resumes,
certificates, ID cards) the platform is built around. Palette:
academic navy/paper with a gold "achievement" accent and maroon/sage
status accents. Type: Fraunces (display) + Inter (body) + JetBrains
Mono (data/meta).

Dark mode, mobile nav, scroll-reveal animation, skeleton loading, and
search/filter interactions are all in `js/app.js` (shared) and inline
per-page scripts.

## Wiring up the real backend later
Every place that currently reads `CC_DATA` from `js/data.js` is where
an Axios call to the Express API would go instead — e.g.
`CC_DATA.seniors` → `GET /api/seniors`, the auth forms in `auth.html`
→ `POST /api/auth/login` / `/register`, admin actions → the relevant
`/api/admin/*` routes. The component structure (credential card,
ledger table, toolbar/filters) was built to map directly onto
reusable React components if you migrate to the full MERN stack later.
