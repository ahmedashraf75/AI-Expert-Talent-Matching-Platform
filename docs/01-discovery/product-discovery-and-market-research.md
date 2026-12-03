# Product Discovery & Market Research — AI-Powered Expert Talent Matching Platform

> **Confluence / Notion Doc:** `PO-DISCOVERY-01` | **Product Owner:** Startup Core Product Pod | **Stage:** Series A Growth

---

## 1. Product Discovery

### Startup Context & Trigger Event
Our AI data & evaluation company was winning enterprise contracts from frontier AI labs and Fortune 500 model builders needing **PhD/licensed domain experts** across **Law, Medicine, Finance, and Software Engineering** for RLHF (Reinforcement Learning from Human Feedback), rubric authoring, red-teaming, and domain benchmark grading.

However, our internal delivery engine was breaking under demand:
- Enterprise deals closed in 2 weeks, but **staffing qualified expert cohorts took an average of 14 days**.
- Clients canceled or delayed 32% of specialized project expansions because our **project fill rate stalled at 68%**.
- Recruiters were drowning in **4,000+ unstandardized PDF resumes per month**, manually scanning LinkedIn profiles, emailing Google Forms, and tracking candidates across Airtable and Slack.

### Discovery Framework (Continuous Opportunity Solution Tree)
As Product Owner, I ran a compressed **2-week Startup Discovery Sprint** paired with weekly **Mixpanel** funnel audits:
1. **Funnel Telemetry Audit:** Analyzed 6 months of recruitment & project staffing logs in **PostgreSQL** (`18,400` applicants -> `1,120` vetted -> `740` matched -> `503` active project starts).
2. **Time-Motion Study with 6 Technical Recruiters:** Measured where 14 days were actually lost:
   - **5.5 days** wasted manually reading resumes & rejecting obvious mismatches.
   - **4.0 days** spent scheduling ad-hoc skill checks & verifying licenses/credentials.
   - **3.0 days** matching vetted experts to fluctuating client project constraints (timezone, sub-specialty, hourly rate cap).
   - **1.5 days** waiting on expert offer acceptance due to poor project-to-expert fit.
3. **Churn Post-Mortem:** Reviewed 45 failed project allocations and found **38% of early expert drop-offs** happened because recruiters matched *"generalist"* lawyers or engineers to hyper-specific tasks (e.g., *Delaware M&A corporate tax* vs. *family law*, or *Rust kernel concurrency* vs. *React frontend*).

---

## 2. Market Research

To avoid reinventing generic ATS features and instead build a defensible wedge, I benchmarked 4 competitor archetypes:

| Competitor Archetype | Examples | Strengths | Fatal Weakness for AI Training & Eval | Our Product Opportunity |
| :--- | :--- | :--- | :--- | :--- |
| **Traditional Enterprise ATS** | Greenhouse, Lever | Strong pipeline hygiene, email templates | Zero semantic skill understanding; keyword-only search fails for *"board-certified oncologist with prior RLHF experience"*. | **OpenAI API** semantic resume parsing + domain taxonomy. |
| **Generalist Freelance Marketplaces** | Upwork, Toptal | Large talent pool, payments infrastructure | Slow human screening (2–3 weeks); weak verification for niche medical/legal/quant domains; low expert retention for ongoing AI evals. | Automated **Expert Skill Verification** + micro-rubric screening. |
| **Managed AI Data Vendors** | Scale AI (Outlier), Surge AI | Huge crowd scale, task tooling | High crowd churn, uneven domain rigor, opaque matching—enterprise clients complain about inconsistent expert quality. | **Expert Performance Analytics** feeding directly into the **Matching Algorithm**. |
| **AI Recruiting Point Tools** | Mercor, Eightfold | Fast AI resume ranking & automated interviews | Often disconnected from post-hire project allocation, utilization, and quality feedback loops. | Closed-loop **Matching + Project Allocation Engine** tied to live QA scores. |

### Key Market Insights That Shaped Product Strategy
1. **Speed + Precision Beats Pool Size:** AI labs don't want 50,000 unvetted profiles; they want **15 verified, high-accuracy specialists staffed in 72 hours**.
2. **Past Evaluation Performance Is the Ultimate Matching Signal:** Unlike traditional recruiting (which ends at Day 1 hire), our platform sees *how accurately an expert grades AI outputs*—letting us feed **Expert Performance Analytics** back into **Automated Candidate Ranking**.
