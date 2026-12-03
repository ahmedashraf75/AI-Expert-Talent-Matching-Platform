# Feature Prioritization Framework (MoSCoW + RICE)

> **Confluence / Notion Doc:** `PO-PRIORITIZATION-03` | **Cadence:** Bi-Weekly Prioritization Review with CEO & Eng Lead

---

## 10. Feature Prioritization

In a resource-constrained startup pod (1 PO, 1 Designer, 3 Backend/Python Engineers, 2 Frontend Engineers, 1 Data Analyst), saying **no** to low-leverage requests was just as critical as shipping core AI features. I combined **MoSCoW** (release gating) with **RICE** (`Reach × Impact × Confidence / Effort`) to sequence all 7 core platform capabilities and defer distractions.

### Prioritized Feature Matrix

| Rank | Feature / Capability | MoSCoW | Reach (1–10) | Impact (0.25–3) | Confidence (%) | Effort (Wks) | RICE Score | Release Phase |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | **AI Resume Screening** *(OpenAI API structured parsing + evidence extraction)* | **Must Have** | 10 | 3.0 | 95% | 2.5 | **11.40** | **MVP (Sprints 1–2)** |
| **2** | **Automated Candidate Ranking** *(multi-factor shortlist scoring + explainability)* | **Must Have** | 10 | 3.0 | 90% | 3.0 | **9.00** | **MVP (Sprints 2–3)** |
| **3** | **Recruiter Dashboard** *(Figma-designed shortlist workspace & 1-click outreach)* | **Must Have** | 9 | 2.5 | 95% | 3.0 | **7.13** | **MVP (Sprints 2–3)** |
| **4** | **Matching Algorithm** *(Python + PostgreSQL `pgvector` semantic + constraint fit)* | **Must Have** | 10 | 3.0 | 85% | 4.0 | **6.38** | **V1.0 (Sprints 3–4)** |
| **5** | **Expert Skill Verification** *(async domain micro-checks + license validation)* | **Must Have** | 8 | 2.5 | 85% | 3.5 | **4.86** | **V1.0 (Sprints 4–5)** |
| **6** | **Project Allocation Engine** *(cohort capacity, backfill rules & utilization)* | **Should Have** | 8 | 2.5 | 80% | 4.0 | **4.00** | **V1.1 (Sprints 5–6)** |
| **7** | **Expert Performance Analytics** *(IAA/quality feedback loop into Power BI & ranking)* | **Should Have** | 7 | 2.0 | 85% | 3.0 | **3.97** | **V1.1 (Sprint 6)** |
| **8** | **Automated Video Avatar AI Interviewer** *(real-time voice/video bot)* | **Won't Have (V1)** | 6 | 1.5 | 50% | 8.0 | **0.56** | **Deferred** |
| **9** | **Built-In Global Payroll & Tax Invoicing Engine** | **Won't Have (V1)** | 7 | 1.0 | 70% | 12.0 | **0.41** | **Rejected (Use Deel/Stripe)** |

---

### Startup Trade-Offs & PO Rationale
1. **Why We Rejected the Voice/Video AI Avatar Interviewer (`0.56`):**
   - An investor suggested building a live video AI interviewer in Month 1. Discovery interviews with **physicians and attorneys** proved they *hated* talking to video bots and preferred 15-minute async written case rubrics. Deferring it saved **8 engineering weeks** and kept MVP launch under 6 weeks.
2. **Why We Kept Payroll Out of Scope (`0.41`):**
   - Building custom international tax/payout workflows would derail the core matching wedge. I integrated webhooks to our existing Deel/Stripe payout provider instead.
3. **Why Explainability Shipped Inside MVP (`#3`):**
   - Ranking without explainability had 0% recruiter trust in interviews. Bundling evidence snippets inside the Recruiter Dashboard ensured adoption from Day 1.
