# User Stories & Acceptance Criteria — AI-Powered Expert Talent Matching Platform

> **Jira Project Key:** `TMATCH` | **PO Responsibility:** Requirements Authoring, Story Splitting, Gherkin AC & Acceptance Sign-Off

---

## 7. User Stories (Covering All 7 Key Platform Features)

### Story `TMATCH-101` — AI Resume Screening & Sub-Domain Extraction (OpenAI API)
- **Feature:** AI Resume Screening | **Story Points:** `5` | **Sprint:** `Sprint 1`
- **User Story:**
  > *As a **Technical Recruiter**, I want uploaded PDF/DOCX resumes automatically parsed via the OpenAI API into structured credentials, sub-specialties (e.g., Corporate Tax Law, Oncology, Quant Risk, Distributed Systems), years of practice, and verifiable evidence snippets, so that I eliminate manual CV reading and form re-entry for experts.*
- **Acceptance Criteria (Gherkin):**
  - **Given** a candidate uploads a resume (PDF or DOCX, up to 10MB)
  - **When** the Python ingestion worker calls the OpenAI structured output endpoint
  - **Then** within 15 seconds the candidate profile in **PostgreSQL** is populated with `primary_domain`, `sub_specialties[]`, `credentials_licenses[]`, `years_experience`, `resume_summary`, and `evidence_quotes[]`
  - **And** if the file is unreadable or password-protected, the candidate sees a clear inline prompt to upload an unlocked PDF without losing session state.

---

### Story `TMATCH-104` — Asynchronous Expert Skill Verification
- **Feature:** Expert Skill Verification | **Story Points:** `8` | **Sprint:** `Sprint 4`
- **User Story:**
  > *As a **Domain Expert (Physician / Attorney / Finance / SWE)**, I want to complete a 15-minute asynchronous domain case check and upload my license/bar/GitHub proof directly in the portal, so that I get verified without waiting days for a recruiter phone screen.*
- **Acceptance Criteria (Gherkin):**
  - **Given** an expert passes initial AI Resume Screening
  - **When** they open their personalized verification link
  - **Then** they see 2 domain-calibrated rubric prompts (specific to Law, Medicine, Finance, or SWE) + 1 credential upload field
  - **And** upon submission, an OpenAI rubric pre-grader scores clarity & reasoning depth (`0–100`), setting status to `VERIFIED` (score $\ge 80$ + valid credential) or `MANUAL_REVIEW` (score `60–79`).

---

### Story `TMATCH-107` — Multi-Factor Matching Algorithm (Python + PostgreSQL `pgvector`)
- **Feature:** Matching Algorithm | **Story Points:** `8` | **Sprint:** `Sprint 3`
- **User Story:**
  > *As an **AI Project Lead**, I want the matching algorithm to combine semantic skill similarity, hard constraint filtering (active license, timezone overlap, hourly rate cap, weekly availability), and past evaluation quality scores, so that only truly qualified, available experts appear for my project.*
- **Acceptance Criteria (Gherkin):**
  - **Given** a project requisition with `domain`, `required_sub_specialties`, `max_hourly_rate`, `min_hours_per_week`, and `target_timezones`
  - **When** the Python matching engine queries PostgreSQL (`pgvector` cosine similarity + SQL constraint filters)
  - **Then** hard constraints exclude ineligible candidates strictly, and eligible experts are scored via the PO-defined weighted formula:
    - `45%` Semantic Sub-Domain Fit + `25%` Skill Verification Score + `20%` Historical Performance (IAA) + `10%` Availability & Rate Fit.

---

### Story `TMATCH-110` — Automated Candidate Ranking with Explainability Snippets
- **Feature:** Automated Candidate Ranking | **Story Points:** `5` | **Sprint:** `Sprint 2`
- **User Story:**
  > *As a **Technical Recruiter**, I want every ranked candidate to display an overall match score (`0–100`) alongside the top 3 matching evidence bullets and any missing constraint flags, so that I can validate a Top-15 shortlist in under 5 minutes.*
- **Acceptance Criteria (Gherkin):**
  - **Given** a project shortlist is generated
  - **When** the recruiter views the ranked list
  - **Then** each candidate card shows `match_score`, `verification_badge`, `top_3_evidence_reasons`, `rate_fit_status`, and `historical_qa_rating` (or `"New Expert"` if first project).

---

### Story `TMATCH-112` — Recruiter Shortlist Dashboard & 1-Click Batch Invite (Figma Spec)
- **Feature:** Recruiter Dashboard | **Story Points:** `5` | **Sprint:** `Sprint 3`
- **User Story:**
  > *As a **Technical Recruiter**, I want a unified Figma-designed dashboard to filter ranked candidates, approve a shortlist, and send transparent project offer cards with 1 click, so that I can staff cohorts 3x faster without switching between Airtable, Drive, and Gmail.*
- **Acceptance Criteria (Gherkin):**
  - **Given** a recruiter selects 1–20 ranked experts on the Recruiter Dashboard
  - **When** they click **"Send Project Invite"**
  - **Then** each expert receives an invite card displaying exact project domain, hourly rate, weekly hours, and start date, and **Mixpanel** logs `shortlist_invites_sent` with `project_id` and `match_rank`.

---

### Story `TMATCH-115` — Project Allocation Engine & Automated Backfill
- **Feature:** Project Allocation Engine | **Story Points:** `8` | **Sprint:** `Sprint 5`
- **User Story:**
  > *As a **Delivery Operations Manager**, I want the allocation engine to track real-time expert seat acceptance against target cohort size, prevent double-booking above weekly hour caps, and automatically queue the next-ranked backup candidate if an expert declines or times out in 24 hours, so that project fill rates exceed 90%.*
- **Acceptance Criteria (Gherkin):**
  - **Given** a project requires `20` Corporate Law experts and `2` invited candidates decline (or 24h TTL expires)
  - **When** the Project Allocation Engine reconciles remaining open seats
  - **Then** it automatically promotes the `#21` and `#22` ranked available experts into the recruiter's 1-click approval queue (or auto-invites if `auto_backfill = true`) and updates the live fill-rate bar.

---

### Story `TMATCH-118` — Expert Performance Analytics & Feedback Loop
- **Feature:** Expert Performance Analytics | **Story Points:** `5` | **Sprint:** `Sprint 6`
- **User Story:**
  > *As an **AI Project Lead**, I want post-project expert quality metrics (Inter-Annotator Agreement, rubric pass rate, rework %, on-time delivery) ingested into PostgreSQL and surfaced in Power BI and future matching rankings, so that high-performing experts are prioritized for future cohorts.*
- **Acceptance Criteria (Gherkin):**
  - **Given** an expert completes >= 10 evaluation tasks on a project
  - **When** weekly evaluation metrics sync to `talent.expert_performance`
  - **Then** **Power BI** updates the Expert Quality & Retention dashboard, and the **Matching Algorithm** incorporates the expert's rolling `quality_index` in all subsequent searches.
