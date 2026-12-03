# 15–20 Minute Product Owner Interview Walkthrough Script

---

## Structured 18-Minute Presentation Flow

| Timestamp | Topic | Key PO Narrative & Evidence to Cite |
| :--- | :--- | :--- |
| **0:00–2:30** | **Startup Context & Discovery** | Explain why enterprise AI clients needed Law/Medicine/Finance/SWE specialists fast—and how our time-motion study proved **14 days** were lost to manual CV screening (`5.5d`), phone scheduling (`4d`), and bad matches (`68%` fill rate). |
| **2:30–5:00** | **Market Research & 18 Interviews** | Contrast vs. Greenhouse, Upwork, Scale AI, and Mercor. Quote the 3 decisive interviews: Recruiters needing **5-second CV evidence**, Physicians needing **10 PM async checks**, and Project Leads needing **past IAA quality**. |
| **5:00–8:00** | **Product Strategy & Prioritization** | Walk through **Wedge -> Moat -> Scale**. Explain how **MoSCoW + RICE** prioritized AI Screening (`11.40`) & Explainable Ranking (`9.00`) while killing an investor-pitched **Video AI Avatar (`0.56`)** and **Custom Payroll (`0.41`)**—saving 20 dev weeks. |
| **8:00–11:30** | **Backlog, User Stories & Sprint Cadence** | Show how you vertically sliced 6 two-week sprints (`94` story points), wrote Gherkin ACs in **Jira**, kept 2 sprints refined ahead, and ran Sprint Planning + Friday live stakeholder demos. |
| **11:30–15:00** | **Mixpanel Pivots & Data-Driven Decisions** | Tell the 3 sharpest data stories: **(1)** Mixpanel 41% bounce -> two 7-min micro-cases (`86%` completion); **(2)** PostgreSQL audit exposing OpenAI firm-prestige bias (`19% -> 4.5%` false negatives); **(3)** Transparent Offer Cards (`54% -> 76.5%` acceptance). |
| **15:00–18:00** | **Launch, KPIs & Business Impact** | Close with Alpha -> Beta -> GA rollout and verified results: **14d -> 3d sourcing**, **+38% matching accuracy**, **+45% recruiter productivity**, **68% -> 91% fill rate**, and **4.56/5 CSAT**. |

---

## High-Probability Interview Follow-Up Questions

1. **"How did you balance speed vs. quality when using OpenAI for resume screening?"**
   - *Answer:* We kept humans in the loop via **explainable evidence cards** (no black-box auto-rejects without auditability) and ran weekly 200-CV false-negative audits in PostgreSQL—which is how we caught and fixed firm-prestige bias in Sprint 2.
2. **"How did you manage stakeholders when every vertical lead wanted custom features first?"**
   - *Answer:* Used transparent **RICE scoring** and **Alpha/Beta vertical gating** (started Beta with Law & SWE where volume was highest, then rolled out Medicine & Finance in GA once verification micro-cases hit 86% completion).
3. **"What metrics did you watch daily vs. weekly as PO?"**
   - *Answer:* **Daily:** Mixpanel verification funnel drop-offs and invite acceptance rate. **Weekly:** Power BI Time-to-Match, Project Fill Rate, Week-1 Calibration Accuracy, and 60-day Expert Retention.
