# AI-Powered Expert Talent Matching Platform

> **Role:** Product Owner (0-to-1 AI Startup) | **Verticals:** Law · Medicine · Finance · Software Engineering | **Stack:** OpenAI API · Python · PostgreSQL · Jira · Mixpanel · Power BI · Figma

A comprehensive **Product Owner portfolio case study and artifact suite** detailing how I owned the end-to-end lifecycle—from discovery and customer interviews through backlog creation, sprint planning, prioritization, Mixpanel/Power BI telemetry, and GA launch—for an **AI-Powered Expert Talent Matching Platform** connecting vetted domain specialists to AI training and evaluation projects.

---

## Executive Impact Snapshot

| Key Metric / KPI | Pre-Launch Baseline | 90 Days Post-Launch | Measurable Outcome |
| :--- | :---: | :---: | :--- |
| **Time-to-Match (Sourcing Time)** | `14 days` | **`3 days`** | **Reduced sourcing time from 14 days to 3 days** |
| **Matching Accuracy** | `63.0%` | **`87.0%`** | **Increased matching accuracy by 38%** |
| **Recruiter Productivity** | `4.2 matches/wk` | **`6.1 matches/wk`** | **Improved recruiter productivity by 45%** |
| **Project Fill Rate** | `68.0%` | **`91.0%`** | **Increased project fill rate from 68% to 91%** |
| **Candidate Acceptance Rate** | `54.0%` | **`76.5%`** | **+22.5 pp** via Transparent Offer Cards |
| **Expert Retention (60-Day)** | `49.0%` | **`71.0%`** | **+22 pp** via quality-weighted re-allocation |
| **Customer Satisfaction (CSAT)** | `3.80 / 5.0` | **`4.56 / 5.0`** | **+0.76 pts** (+52 Expert NPS) |

---

## Repository Structure (Product Owner Artifacts)

```text
AI-Expert-Talent-Matching-Platform/
├── README.md                                                     # Complete 13-section startup PO case study
├── docs/
│   ├── 01-discovery/
│   │   ├── product-discovery-and-market-research.md              # Discovery time-motion study & market benchmark
│   │   └── customer-interviews-and-problem-statement.md          # 18 interviews (Recruiters, Experts, Clients)
│   ├── 02-strategy/
│   │   ├── product-strategy.md                                   # Wedge -> Moat -> Scale & build-vs-buy calls
│   │   ├── user-journey-mapping.md                               # Recruiter & Domain Expert service blueprints
│   │   └── feature-prioritization-framework.md                   # MoSCoW + RICE across all 7 key features
│   ├── 03-backlog-and-agile/
│   │   ├── user-stories-and-acceptance-criteria.md               # Gherkin user stories across all 7 features
│   │   ├── backlog-creation-and-jira-export.csv                  # Full Jira CSV backlog (Sprints 1–6)
│   │   └── sprint-planning-and-po-cadence.md                     # 6-sprint velocity, ceremonies & PO duties
│   ├── 04-analytics-and-decisions/
│   │   ├── product-metrics-and-kpis.md                           # 6 KPIs, Mixpanel taxonomy & PostgreSQL SQL
│   │   ├── data-driven-decisions-log.md                          # 4 concrete Mixpanel/cohort product pivots
│   │   └── ux-wireframes-and-figma-specs.md                      # Figma Recruiter Co-Pilot & Offer Card specs
│   └── 05-launch-and-impact/
│       ├── launch-and-iteration-playbook.md                      # Alpha -> Beta -> GA & weekly iteration loop
│       └── business-impact-and-stakeholder-report.md             # 90-day commercial ROI & stakeholder comms
└── portfolio/
    ├── cv-and-linkedin-assets.md                                 # ATS CV bullets & LinkedIn Featured Project
    └── interview-20min-walkthrough.md                            # 15–20 min PO interview talk track & Q&A
```

---

## Complete Case Study Summary (13 Core Sections & 7 Key Features)

### 1. Product Discovery
Conducted a 2-week discovery sprint combining a **PostgreSQL** pipeline audit (`18,400` applicants), a recruiter time-motion study (pinpointing `5.5d` lost to CV reading + `4.0d` to scheduling phone screens), and churn post-mortems showing 38% of early drop-offs stemmed from sub-specialty mismatches. *(See [product-discovery-and-market-research.md](docs/01-discovery/product-discovery-and-market-research.md))*

### 2. Market Research
Evaluated Traditional ATS (Greenhouse/Lever), Freelance Marketplaces (Upwork/Toptal), Managed AI Data Vendors (Scale/Surge), and AI Recruiting Point Tools (Mercor)—identifying our winning wedge: **fast verified precision (72h staffing)** powered by **closed-loop evaluation performance data**.

### 3. Customer Interviews
Synthesized **18 structured interviews** (6 Recruiters, 7 Domain Experts in Law/Medicine/Finance/SWE, 5 AI Project Leads), uncovering three decisive insights: recruiters refused black-box AI scores without evidence quotes, physicians/lawyers wanted async evening assessments, and project leads needed past IAA quality factored into staffing. *(See [customer-interviews-and-problem-statement.md](docs/01-discovery/customer-interviews-and-problem-statement.md))*

### 4. Problem Statement
Recruiters spent **14 days** manually screening CVs and scheduling vetting calls, capping **project fill rate at 68%**, while experts abandoned repetitive onboarding and vague invites.

### 5. Product Strategy
Executed a 3-stage **Wedge -> Moat -> Scale** strategy centered on **OpenAI API** semantic extraction, **Python + PostgreSQL (`pgvector`)** hybrid matching, human-in-the-loop recruiter sign-off, and closed-loop performance weighting. *(See [product-strategy.md](docs/02-strategy/product-strategy.md))*

### 6. User Journey Mapping
Mapped end-to-end journeys for **Technical Recruiters** and **Domain Experts** in **Figma**, eliminating redundant profile forms (90s confirmation), replacing 4-day phone screens with 15-min async verification, and unifying shortlisting on a single dashboard. *(See [user-journey-mapping.md](docs/02-strategy/user-journey-mapping.md))*

### 7. User Stories
Authored Gherkin (`Given/When/Then`) user stories in **Jira (`TMATCH`)** covering all **7 Key Features**:
1. **AI Resume Screening** (`TMATCH-101`)
2. **Expert Skill Verification** (`TMATCH-104`)
3. **Automated Candidate Ranking** (`TMATCH-110`)
4. **Matching Algorithm** (`TMATCH-107`)
5. **Recruiter Dashboard** (`TMATCH-111`, `TMATCH-112`)
6. **Project Allocation Engine** (`TMATCH-115`)
7. **Expert Performance Analytics** (`TMATCH-118`, `TMATCH-119`)
*(See [user-stories-and-acceptance-criteria.md](docs/03-backlog-and-agile/user-stories-and-acceptance-criteria.md))*

### 8. Backlog Creation & 9. Sprint Planning
Built and groomed an 18-item vertical-sliced **Jira** backlog across **6 two-week sprints** (`94` story points shipped), maintaining 2 sprints ready at all times and running Monday Sprint Planning, Tue/Thu Refinement, and Friday live stakeholder demos. *(See [backlog-creation-and-jira-export.csv](docs/03-backlog-and-agile/backlog-creation-and-jira-export.csv) and [sprint-planning-and-po-cadence.md](docs/03-backlog-and-agile/sprint-planning-and-po-cadence.md))*

### 10. Feature Prioritization
Applied **MoSCoW + RICE**, prioritizing **AI Resume Screening (`11.40`)**, **Automated Candidate Ranking (`9.00`)**, and **Recruiter Dashboard (`7.13`)** first while explicitly deferring a requested **Video Avatar AI Interviewer (`0.56`)** and **Custom Global Payroll (`0.41`)**—saving 20 engineering weeks. *(See [feature-prioritization-framework.md](docs/02-strategy/feature-prioritization-framework.md))*

### 11. Data-Driven Decisions
Executed 4 telemetry-backed pivots via **Mixpanel** and **PostgreSQL**:
- Split a 30-min verification banner causing a **41% bounce** into two 7-min micro-cases -> **86% completion**.
- Removed firm-prestige bias from OpenAI screening -> cut boutique expert false negatives from **19% to 4.5%**.
- Launched Transparent Offer Cards -> raised **Candidate Acceptance Rate** from **54% to 76.5%**.
- Increased Historical IAA weight (`20% -> 30%`) -> pushed **Matching Accuracy to 87%**. *(See [data-driven-decisions-log.md](docs/04-analytics-and-decisions/data-driven-decisions-log.md))*

### 12. Product Metrics
Instrumented **Mixpanel** event funnels alongside **PostgreSQL -> Power BI** reporting for **Time-to-Match**, **Candidate Acceptance Rate**, **Recruiter Productivity**, **Expert Retention**, **Matching Accuracy**, and **Customer Satisfaction**. *(See [product-metrics-and-kpis.md](docs/04-analytics-and-decisions/product-metrics-and-kpis.md))*

### 13. Launch and Iteration
Rolled out progressively via **Alpha** (5 internal recruiters) -> **Beta** (Law & SWE live cohorts) -> **GA** (Medicine & Finance + Allocation Engine + Power BI), delivering **14d -> 3d sourcing**, **+38% matching accuracy**, **+45% recruiter productivity**, and **68% -> 91% project fill rate**. *(See [launch-and-iteration-playbook.md](docs/05-launch-and-impact/launch-and-iteration-playbook.md) and [business-impact-and-stakeholder-report.md](docs/05-launch-and-impact/business-impact-and-stakeholder-report.md))*
