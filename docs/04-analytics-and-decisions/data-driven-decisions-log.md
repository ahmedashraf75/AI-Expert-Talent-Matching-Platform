# Data-Driven Product Decisions Log

> **Tooling Used:** Mixpanel Funnels · PostgreSQL Cohorts · OpenAI Error Audits · Power BI

---

## 11. Data-Driven Decisions

As Product Owner in a fast-moving AI startup, every major iteration was triggered by hard behavioral or operational telemetry rather than gut feel. Below are **4 pivotal data-driven product decisions** made between Alpha and Post-GA:

### Decision 1: Fixing a 41% Drop-Off in Expert Skill Verification (Mixpanel Funnel Discovery)
- **The Data Signal:** In Week 5 (Beta), **Mixpanel** funnel analysis (`ai_screening_completed` -> `skill_verification_started` -> `skill_verification_completed`) revealed a **41% drop-off** right after experts opened the Medicine & Law verification screen.
- **Root-Cause Investigation:** Session properties showed median time-on-page was `18 seconds`—experts were bouncing when confronted with a *"30-minute proctored assessment"* banner.
- **Product Pivot:** Split the verification into **two 7-minute micro-cases** with an explicit *"Save & Resume Anytime"* progress bar and upfront compensation tier preview.
- **Measured Result:** Verification completion rate jumped from **59% to 86% (+27 pp)** within 10 days, expanding verified Medical & Legal supply by **2.1x**.

### Decision 2: Auditing OpenAI Resume Screening False Negatives in Finance & Law
- **The Data Signal:** In Sprint 2, recruiters flagged that strong M&A attorneys from boutique firms were scoring lower than BigLaw associates with identical sub-domain experience.
- **Root-Cause Investigation:** Audited `200` rejected CVs in **PostgreSQL** (`ai_screening_logs`) and discovered the initial **OpenAI API** prompt over-weighted *employer brand prestige* instead of *transaction complexity & bar admission depth*.
- **Product Pivot:** Updated the PO-owned extraction rubric to strip firm-name weighting during initial skill scoring and require explicit extraction of deal/case types and licensure status.
- **Measured Result:** False-negative rejection rate on qualified boutique specialists dropped from **19% to 4.5%**, contributing directly to our **+38% matching accuracy lift**.

### Decision 3: Introducing Transparent Offer Cards to Fix 46% Invite Declines
- **The Data Signal:** **Mixpanel** `project_invite_responded` events showed `46%` of invited experts ignored or declined offers—with `decline_reason = "Unclear scope / rate"` accounting for 61% of responses.
- **Product Pivot:** Redesigned the invite template in **Figma** to lead with **Hourly Rate Range**, **Exact Weekly Hours**, **Project Duration**, and **1-Paragraph Sample Task**.
- **Measured Result:** **Candidate Acceptance Rate** rose from **54.0% to 76.5%**, cutting recruiter follow-up emails by half.

### Decision 4: Re-Weighting Matching Algorithm Toward Past Performance (`20%` -> `30%`)
- **The Data Signal:** **Power BI** cohort analysis across 1,400 project allocations showed that experts with $\ge 90\%$ prior Week-1 IAA scores were **3.4x less likely** to be replaced mid-project than brand-new experts with identical CV scores.
- **Product Pivot:** Increased `Historical Performance (IAA)` weight in the Python matching formula from `20%` to `30%` for repeat cohorts while reserving `15%` of project seats as a "verified newcomer lane" so new talent wasn't starved.
- **Measured Result:** Pushed overall **Matching Accuracy** to **87.0%** and lifted **60-Day Expert Retention** to **71.0%**.
