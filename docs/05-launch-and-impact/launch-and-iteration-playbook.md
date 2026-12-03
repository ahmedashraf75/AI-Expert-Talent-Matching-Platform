# Launch & Iteration Playbook — AI-Powered Expert Talent Matching Platform

> **Release Model:** Feature-Flagged Progressive Rollout (Alpha -> Beta -> GA -> Weekly Iteration)

---

## 13. Launch and Iteration

In a fast-moving AI startup, shipping once isn't the finish line—it's the start of high-speed learning loops. I owned **Release Planning** across 3 milestone gates followed by weekly data-driven iteration cycles.

### 3-Phase Release Timeline

```mermaid
flowchart LR
    A[Alpha: Weeks 3-4<br/>5 Internal Recruiters<br/>AI Screening + Ranking] --> B[Beta: Weeks 5-8<br/>Law & SWE Verticals<br/>Matching + Async Verification]
    B --> C[GA: Weeks 9-12<br/>Medicine & Finance Added<br/>Allocation Engine + Power BI]
    C --> D[Post-GA: Weekly Loops<br/>Mixpanel Drop-Off Fixes<br/>Algorithm Weight Tuning]
```

| Milestone | Scope & Users | Validation Metrics | Key Iteration Triggered |
| :--- | :--- | :--- | :--- |
| **Alpha (Sprint 2)** | 5 internal technical recruiters testing **AI Resume Screening** + **Automated Candidate Ranking** on 600 live CVs. | • Screening time per CV<br>• Recruiter override rate (`thumb down`) | Audit of boutique vs. BigLaw CV false negatives led to removing firm-prestige bias from the OpenAI extraction prompt. |
| **Beta (Sprint 4)** | Live client projects in **Software Engineering** and **Law** (`~450` expert seats) using **Matching Algorithm** + **Async Skill Verification**. | • Verification completion %<br>• Time-to-Match (target `<5d`) | **Mixpanel** exposed a 41% bounce on "30-min assessment" banner -> split into two 7-min micro-cases, lifting completion to 86%. |
| **General Availability (Sprint 6)** | All 4 verticals (**Law, Medicine, Finance, SWE**), **Project Allocation Engine** with 24h auto-backfill, and **Power BI** Executive Suite. | • Fill Rate (`>=90%`)<br>• Time-to-Match (`<=3d`)<br>• Matching Accuracy (`>=85%`) | Added Transparent Offer Cards (fixing 46% ignore rate) and bumped Historical IAA weight from `20%` -> `30%`. |

---

### Post-Launch Weekly Iteration Cadence
- **Monday 09:00 — Funnel & Fill Rate Pulse:** Reviewed **Mixpanel** onboarding conversion and **Power BI** open-seat aging across all active client cohorts.
- **Wednesday — Prompt & Weight Calibration:** Reviewed recruiter override reasons (`recruiter_candidate_override`) with Python/AI engineers to refine sub-domain synonyms (e.g., mapping *Derivatives Pricing* <-> *Stochastic Calculus*).
- **Friday 15:00 — Live Demo & Release Note:** Demonstrated newly shipped micro-improvements to Recruiters and Delivery Leads; maintained a changelog in Slack `#product-releases`.
