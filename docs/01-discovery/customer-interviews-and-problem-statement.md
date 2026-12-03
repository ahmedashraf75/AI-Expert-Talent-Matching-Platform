# Customer Interviews & Problem Statement

> **Confluence / Notion Doc:** `PO-DISCOVERY-02` | **Sample Size:** 18 Structured 45-Min Interviews | **Conducted By:** Product Owner & Lead Designer

---

## 3. Customer Interviews

I recruited and interviewed **18 participants** across all three sides of our talent marketplace to uncover unstated friction before writing the V1 backlog:

| Segment | Count | Roles Interviewed | Core Themes Discovered |
| :--- | :---: | :--- | :--- |
| **Internal Recruiters & Talent Ops** | 6 | Senior Technical Recruiters, Medical/Legal Sourcers, Ops Manager | • Spent **65% of week** reading irrelevant CVs.<br>• Keyword search missed strong candidates whose CVs used non-standard terminology.<br>• Zero trust in "black-box" AI scores without seeing *why* a candidate ranked #1. |
| **Domain Experts (Supply Side)** | 7 | 2 Corporate Attorneys, 2 Physicians (MD), 2 Quant Finance Analysts, 1 Staff SWE | • Hated filling out 45-minute redundant intake forms after uploading a CV.<br>• Rejected offers because project briefs lacked clear hourly rates, expected hours/week, and domain fit.<br>• Wanted fast asynchronous skill verification rather than waiting 5 days for a recruiter phone screen. |
| **AI Project Leads & Clients (Demand Side)** | 5 | Client Delivery Managers, Frontier Lab Eval Leads | • Needed cohorts of **10–30 specialists** spun up in `< 4 days` when a new benchmark launched.<br>• Complained of **32% unfilled seats** on urgent Finance & Medicine projects.<br>• Had no visibility into which experts consistently produced high-inter-annotator-agreement (IAA) evaluations. |

### Verbatim Quotes That Directly Changed the Product
- **Recruiter:** *"If your AI gives me a 94% match score and I can't see the exact evidence on their resume in 5 seconds, I'll still open the PDF and read it myself—so you haven't saved me any time."* -> **Led to Explainable AI Screening Cards in Figma.**
- **Physician Expert:** *"I'm an ER doctor working shifts. I'm not waiting 4 days to schedule a 30-minute Zoom screen just to verify my medical license and explain clinical reasoning. Give me a 15-minute async case check I can do at 10 PM."* -> **Led to Async AI-Assisted Skill Verification.**
- **Project Lead:** *"I don't just need 'a Python developer'—I need someone who knows distributed systems AND scored >90% on our last two code-review rubrics, and is available 15 hours this week."* -> **Led to Performance-Weighted Project Allocation Engine.**

---

## 4. Problem Statement

### Primary Problem Statement (Demand & Ops Lens)
> *Technical recruiters and AI project leads spend an average of **14 days** manually screening thousands of unstructured resumes and coordinating ad-hoc vetting calls—resulting in a **68% project fill rate**, low recruiter capacity, and mismatched domain experts across Law, Medicine, Finance, and Software Engineering.*

### Secondary Problem Statement (Expert Supply Lens)
> *Highly specialized domain experts abandon slow, repetitive onboarding and reject poorly matched project invitations—suppressing candidate acceptance rates and long-term expert retention.*

### Hypothesis Statement
> *By combining **OpenAI API** semantic resume screening, asynchronous domain skill verification, a **Python + PostgreSQL** weighted matching engine, and a **Figma**-designed Recruiter Dashboard backed by live **Expert Performance Analytics**, we can reduce time-to-match from **14 days to <= 3 days**, lift matching accuracy by **>= 30%**, boost recruiter productivity by **>= 40%**, and raise project fill rate above **90%**.*
