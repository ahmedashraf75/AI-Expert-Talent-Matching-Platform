# Product Strategy — AI-Powered Expert Talent Matching Platform

> **Product Owner:** Startup Talent Platform Pod | **North Star Metric:** *Verified High-Quality Matches Staffed Within 72 Hours*

---

## 5. Product Strategy

In a fast-moving Series A AI startup, building a bloated multi-sided HR suite would burn runway before solving our bottleneck. My product strategy focused on **speed-to-liquidity**, **explainable AI automation**, and **closed-loop quality compounding**.

### Strategic Pillars (Wedge -> Moat -> Scale)

| Horizon | Strategic Focus | Core Capabilities | Defensible Advantage |
| :--- | :--- | :--- | :--- |
| **Phase 1: Wedge (Months 1–2)** | **Eliminate Recruiter Screening Bottleneck** | • **AI Resume Screening** (OpenAI API structured extraction)<br>• **Automated Candidate Ranking** (Python + PostgreSQL)<br>• **Recruiter Dashboard** (Figma explainability cards) | Cuts screening time from 5.5 days to <4 hours; earns immediate recruiter adoption. |
| **Phase 2: Moat (Months 3–4)** | **Verify Expertise & Automate Matching** | • **Expert Skill Verification** (async domain micro-assessments + license check)<br>• **Matching Algorithm** (hybrid semantic + constraint optimization) | Replaces 4-day scheduling lag with 15-min async verification; pushes fill rate >85%. |
| **Phase 3: Scale (Months 5–6)** | **Compound Quality via Closed-Loop Allocation** | • **Expert Performance Analytics** (IAA, rework rate, on-time score)<br>• **Project Allocation Engine** (capacity + past performance weighting) | Creates a data moat: top-performing experts get matched faster, driving retention & client CSAT. |

---

### Strategic Build-vs-Buy & Architecture Decisions (PO Lens)

1. **OpenAI API + Python Ranking Engine vs. Off-the-Shelf ATS Plugins:**
   - Off-the-shelf ATS plugins only matched surface keywords (`"Python"`, `"Attorney"`). We needed nuanced sub-domain reasoning (e.g., distinguishing *SEC securities litigation* from *real estate law*).
   - **Decision:** Build a lean **Python** matching & extraction service calling **OpenAI API** (structured JSON outputs + embeddings) backed by **PostgreSQL (`pgvector`)** so every score is stored, queryable in **Power BI**, and auditable.
2. **Human-in-the-Loop Recruiter Approval (Co-Pilot, Not Auto-Hire):**
   - **Decision:** Never auto-offer projects without a 1-click recruiter/project-lead review. Automated ranking prepares the top-15 explainable shortlist; humans retain final offer authority—preserving client trust and mitigating AI bias risk.
3. **Transparent Offer Cards for Experts:**
   - Interview insight showed experts rejected vague invites. Strategy mandated upfront display of hourly rate band, weekly commitment, and domain rubric summary on every match invite.
