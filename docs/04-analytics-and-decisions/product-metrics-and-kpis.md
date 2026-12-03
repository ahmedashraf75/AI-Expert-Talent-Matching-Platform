# Product Metrics, Mixpanel Taxonomy & Power BI KPI Spec

> **Analytics Stack:** Mixpanel (Behavioral Funnels) · PostgreSQL (Operational Store) · Power BI (Executive & Marketplace KPIs)

---

## 12. Product Metrics

### Core Marketplace & Operations KPI Scorecard

| KPI | Exact Formula | Baseline (Pre-Platform) | 90-Day Target | Achieved Post-Launch |
| :--- | :--- | :---: | :---: | :---: |
| **Time-to-Match** *(Sourcing & Staffing Time)* | Median elapsed calendar days from `project_req_submitted` to `cohort_fill_>=_90pct`. | **14.0 days** | **<= 4.0 days** | **3.0 days** *(78.6% faster)* |
| **Matching Accuracy** | `%` of matched & staffed experts who pass Week-1 project calibration ($\ge 85\%$ rubric IAA) without replacement. | **63.0%** | **>= 85.0%** | **87.0%** *(+38% relative lift)* |
| **Recruiter Productivity** | Verified expert matches completed per recruiter per week. | **4.2 matches/wk** | **>= 5.8 matches/wk** | **6.1 matches/wk** *(+45% lift)* |
| **Project Fill Rate** | `%` of requested expert seats filled within client SLA window across Law, Medicine, Finance & SWE. | **68.0%** | **>= 88.0%** | **91.0%** *(+23 pp)* |
| **Candidate Acceptance Rate** | `%` of sent project offer cards accepted by invited experts within 24 hours. | **54.0%** | **>= 72.0%** | **76.5%** *(+22.5 pp)* |
| **Expert Retention (60-Day)** | `%` of verified active experts completing $\ge 2$ evaluation projects within 60 days of onboarding. | **49.0%** | **>= 65.0%** | **71.0%** *(+22 pp)* |
| **Customer Satisfaction (Client & Expert)** | Post-cohort Client Delivery CSAT (`1–5`) + Expert Onboarding NPS. | **3.8 / 5.0** *(CSAT)* | **>= 4.4 / 5.0** | **4.56 / 5.0** *(CSAT)* / **+52 NPS** |

---

### Mixpanel Event Taxonomy (Defined by Product Owner)

| Event Name | Trigger Moment | Key Properties Tracked | Purpose |
| :--- | :--- | :--- | :--- |
| `resume_uploaded` | Expert submits PDF/DOCX | `domain`, `source_channel`, `file_type` | Top-of-funnel volume |
| `ai_screening_completed` | OpenAI parser finishes | `parse_duration_ms`, `sub_specialties_count`, `parse_status` | Parser latency & error audit |
| `skill_verification_started` / `completed` | Expert opens & submits async check | `domain`, `completion_time_sec`, `pregrade_score`, `outcome` | Funnel drop-off optimization |
| `shortlist_generated` | Matching engine returns Top-15 | `project_id`, `domain`, `top_score`, `candidates_returned` | Algorithm supply coverage |
| `recruiter_candidate_override` | Recruiter rejects #1–#5 or promotes >#10 | `project_id`, `rank_position`, `override_reason` | Continuous ranking calibration |
| `project_invite_sent` / `responded` | Offer card sent & accepted/declined | `project_id`, `hourly_rate`, `response_time_hrs`, `decline_reason` | **Candidate Acceptance Rate** |

---

### PostgreSQL -> Power BI KPI Query Contract

```sql
-- Weekly Staffing Velocity & Project Fill Rate Contract (Power BI Dataset)
SELECT
    DATE_TRUNC('week', p.created_at)::date AS cohort_week,
    p.domain,
    COUNT(p.project_id) AS total_projects,
    ROUND(AVG(EXTRACT(EPOCH FROM (p.staffed_at - p.created_at)) / 86400.0), 2) AS avg_time_to_match_days,
    ROUND(SUM(p.filled_seats)::numeric / NULLIF(SUM(p.requested_seats), 0) * 100, 1) AS project_fill_rate_pct,
    ROUND(AVG(CASE WHEN a.passed_week1_calibration THEN 1.0 ELSE 0.0 END) * 100, 1) AS matching_accuracy_pct
FROM talent.projects p
LEFT JOIN talent.allocations a ON p.project_id = a.project_id
WHERE p.status IN ('STAFFED', 'ACTIVE', 'COMPLETED')
GROUP BY 1, 2
ORDER BY 1 DESC, 2;
```
