# Backlog Creation, Sprint Planning & Product Owner Operating Cadence

> **Methodology:** High-Velocity 2-Week Startup Scrum | **Team:** 1 PO, 1 Product Designer, 3 Python/Backend Eng, 2 Frontend Eng, 1 Data Analyst

---

## 8. Backlog Creation & 9. Sprint Planning

### How I Built and Maintained a Healthy Jira Backlog
1. **Outcome-First Epic Structure:** Organized `TMATCH` around measurable marketplace bottlenecks (`E1 Screening` -> `E2 Ranking & Dashboard` -> `E3 Matching` -> `E4 Verification` -> `E5 Allocation & Analytics`), ensuring every sprint produced a testable user workflow.
2. **Vertical Slicing Over Horizontal Layers:** Rather than building all backend APIs in Sprints 1–3 and UI in Sprints 4–6, each sprint delivered a thin vertical slice (e.g., Sprint 2 shipped both ranking scores *and* the Figma Recruiter Shortlist Table so recruiters tested real candidates in Week 4).
3. **Always 2 Sprints Ready ("Deep" Backlog):** Kept Sprints $N+1$ and $N+2$ refined with Gherkin ACs and **Figma** mocks, while leaving later quarters as high-level Epics to preserve startup agility.

---

### 6-Sprint Delivery Roadmap & Velocity Calibration (12 Weeks to Full GA)

| Sprint | Sprint Goal (PO Defined) | Committed Points | Completed Points | Key Shipped Value |
| :---: | :--- | :---: | :---: | :--- |
| **Sprint 1** | **Parse & Structure Incoming Talent** | `10` | `10` | `TMATCH-101`, `TMATCH-102` — OpenAI resume parser + 4-domain taxonomy live in staging. |
| **Sprint 2** | **First Explainable Shortlist in Recruiter Hands** | `16` | `16` | `TMATCH-103`, `TMATCH-110`, `TMATCH-111` — Pre-filled profile + Ranked Shortlist Table (Alpha begins). |
| **Sprint 3** | **Semantic Matching + 1-Click Outreach** | `18` | `18` | `TMATCH-107`, `TMATCH-112` — `pgvector` hybrid matching + transparent offer cards + Mixpanel events. |
| **Sprint 4** | **Kill the 4-Day Screening Call Bottleneck** | `16` | `16` | `TMATCH-108`, `TMATCH-109`, `TMATCH-104` — Structured intake + async 15-min domain skill verification. |
| **Sprint 5** | **Automate Verification & Seat Backfill** | `16` | `16` | `TMATCH-105`, `TMATCH-106`, `TMATCH-115` — OpenAI rubric pre-grader + 24h auto-backfill allocation engine. |
| **Sprint 6** | **Close the Loop with Performance Analytics & BI** | `18` | `18` | `TMATCH-116`, `TMATCH-118`, `TMATCH-119`, `TMATCH-120` — Quality feedback loop + Power BI Executive Suite (GA Launch). |

---

### Complete Product Owner Responsibility Matrix

| PO Responsibility | Concrete Ritual / Action Taken on This Project | Cadence |
| :--- | :--- | :--- |
| **Writing Requirements** | Authored lightweight 2-page Notion/Confluence PRDs, Gherkin acceptance criteria in **Jira**, and **PostgreSQL** metric definitions. | Continuous (2 sprints ahead) |
| **Managing Backlog** | Groomed 80+ tickets across `TMATCH`, split >8-point epics, archived obsolete ideas, and enforced Definition of Ready. | Tue/Thu Refinement (45 min) |
| **Running Sprint Planning** | Set the Sprint Goal first, walked through top RICE-ranked stories, resolved dependency conflicts, and locked realistic capacity (~16–18 pts). | Bi-weekly Monday (60 min) |
| **Prioritization** | Applied MoSCoW + RICE (`AI Resume Screening 11.40` first; rejected `Video AI Avatar 0.56` and `Payroll 0.41`). | Bi-weekly + ad-hoc scope triage |
| **Stakeholder Communication** | Ran Friday Sprint Review live demos with Recruiters & Delivery Leads; sent Monday executive Slack/email pulse on Fill Rate & Time-to-Match. | Weekly / Bi-weekly |
| **KPI Monitoring** | Tracked daily **Mixpanel** funnel drop-offs and **Power BI** cohort fill rates; triggered immediate UX fixes when drop-offs appeared. | Daily (15 min) + Weekly Deep Dive |
| **Release Planning** | Orchestrated Alpha (5 recruiters) -> Beta (Law & SWE verticals) -> GA (Medicine & Finance + full Allocation Engine) with feature flags. | Milestone-driven (Sprints 2, 4, 6) |
