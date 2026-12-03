# User Journey Mapping — Recruiter, Domain Expert & Project Lead

> **Figma Board:** `TALENT-MATCH / End-to-End Service Blueprint` | **Owned By:** Product Owner

---

## 6. User Journey Mapping

To ensure our **7 key features** worked cohesively across supply (Experts) and demand (Recruiters & AI Project Leads), I mapped all three parallel journeys and pinned each pain point to a targeted product feature.

### End-to-End Marketplace Matching Flow

```mermaid
flowchart LR
    A[Client Submits Project Spec] --> B[Project Allocation Engine Parses Requirements]
    C[Expert Uploads CV] --> D[AI Resume Screening Extracts Sub-Domains]
    D --> E[Async Expert Skill Verification]
    E --> F[PostgreSQL + Python Matching Algorithm]
    B --> F
    F --> G[Automated Candidate Ranking Top-15]
    G --> H[Recruiter Dashboard: 1-Click Shortlist & Invite]
    H --> I[Expert Accepts Transparent Offer Card]
    I --> J[Expert Performance Analytics Feeds Next Match]
```

---

### Journey 1: Technical Recruiter (Internal Power User)

| Stage | Before (14-Day Manual Flow) | Pain Point / Emotion | Future State (3-Day AI-Powered Flow) | Supporting Feature |
| :--- | :--- | :--- | :--- | :--- |
| **1. Intake** | Reads Slack thread + messy Google Doc from Project Lead. | *Frustrated* — unclear sub-specialty & rate constraints. | Structured project requisition auto-parsed into skill, license, timezone & budget weights. | **Project Allocation Engine** |
| **2. Screening** | Opens 300+ PDF resumes manually in Google Drive. | *Overwhelmed* — 65% of time spent rejecting mismatched CVs. | **OpenAI API** extracts structured credentials, sub-domains & evidence snippets in seconds. | **AI Resume Screening** |
| **3. Vetting** | Emails candidates to book 30-min phone screens across timezones. | *Exhausted* — 4 days lost to calendar tag & no-shows. | Candidates complete 15-min async domain check & credential upload before shortlist review. | **Expert Skill Verification** |
| **4. Shortlisting** | Copies names into Airtable; guesses who is best. | *Anxious* — no proof of ranking accuracy. | Opens **Recruiter Dashboard** showing Top-15 ranked experts with explainable match reasons & past QA scores. | **Automated Candidate Ranking + Recruiter Dashboard** |
| **5. Allocation** | Sends manual emails; tracks declines in spreadsheets. | *Burned out* — 32% seats go unfilled. | Sends batch invites with 1 click; real-time acceptance & capacity tracking auto-backfills declines. | **Project Allocation Engine** |

---

### Journey 2: Specialized Domain Expert (Law / Medicine / Finance / SWE)

| Stage | Before | Future State | Target KPI Impact |
| :--- | :--- | :--- | :--- |
| **1. Apply** | Uploads CV, then forced to re-type 10 years of work history into 25 form fields. | Uploads CV -> **AI Resume Screening** pre-fills 90% of profile; expert confirms in 90 seconds. | Drops onboarding abandonment by >50%. |
| **2. Verify** | Waits 4–5 days for a recruiter phone screen during work hours. | Completes async domain micro-assessment & license check anytime (evenings/weekends). | Cuts time-to-verified from 4 days to <18 hours. |
| **3. Match & Accept** | Receives generic email *"AI project available"* with wrong specialty & hidden pay. | Receives tailored invite matching exact sub-specialty + clear hourly rate, hours/wk & duration. | Increases **Candidate Acceptance Rate**. |
| **4. Perform & Retain** | Disappears into pool after 1 project; must re-apply for next cohort. | High **Expert Performance Analytics** score unlocks priority invites to new high-paying cohorts. | Boosts **Expert Retention**. |
