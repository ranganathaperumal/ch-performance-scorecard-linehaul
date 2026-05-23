# 📊 Cluster Head Performance Scorecard — Line Haul Operations

> *A structured, data-driven performance management framework for Cluster Head evaluation across Non-Large and Large asset operations — covering scorecard design, daily automation, formal review governance with senior leadership, and monthly circulation as the official performance rating mechanism across PAN India line haul.*

---

## 📌 What This Project Is Really About

This is not a dashboard. It is a **performance management system**.

The Cluster Head Scorecard is the official mechanism through which field operations leaders are evaluated every month. It is reviewed at the Associate Director and Senior Director level before being circulated to each Cluster Head as their formal monthly rating — making it one of the most consequential analytics outputs in the operations function.

The project covers the complete lifecycle:

```
Design          →    Automate         →    Review           →    Circulate        →    Act
────────────────     ─────────────────     ────────────────     ────────────────     ──────────────
Define metrics       Daily data feed       AD & SD review       Scorecard sent       CH improvement
Build scoring        Score computation     Findings discussed    to each CH           plans triggered
logic & variants     & aggregation         Action agreed        as official rating    Tracked monthly
```

---

## 🎯 Business Context

Evaluating field operations leadership fairly and consistently across geographically dispersed clusters — with different fleet types, different route profiles, and different operational constraints — is genuinely hard.

Before this framework, performance conversations were subjective, retrospective, and inconsistently structured. There was no single source of truth. Different reviewers applied different mental models.

This scorecard replaced that with a **transparent, formula-driven, daily-refreshing framework** that:
- Gives every Cluster Head clear visibility into exactly where they stand and why
- Provides senior leadership a structured, data-backed basis for performance rating conversations
- Creates a consistent national standard applied fairly across all clusters and zones

---

## 🏗️ Framework Architecture

### Scorecard Structure — 13 Metrics, 4 Sections, 100 Points

| Section | Weight | Metrics Covered |
|---|---|---|
| **Reliability** | 55% | Placement Score, Fleet Placement Adherence, ETA Breach, CPD Score, O/B Pendency, 8Hr Delay, 4Hr Delay |
| **Efficiency** | 10% | Technology adoption metrics across mid-mile and fleet operations |
| **Safety** | 5% | Digital lock adherence across operated vehicles |
| **Cost** | 30% | Vendor rate adherence, loadability utilisation, cost vs. budget |

### Overall Score Composition
```
Overall Score = (Non-Large Score × 70%) + (Large Score × 30%)
```

### Variant Weightage Design
A key design principle is **fairness through contextualisation**. Four weightage variants ensure Cluster Heads are not penalised for metrics outside their operational scope:

| Variant | Applicable When | Key Adjustment |
|---|---|---|
| Standard | All metrics applicable | General weightages apply |
| NL – No CPD & Fleet | CPD and fleet metrics excluded | Redistributed to remaining metrics |
| NL – No Fleet | Fleet metrics excluded | CPD and others reweighted |
| Large – No O/B Pendency | O/B Pendency not tracked for Large | Weight redistributed |

---

## 📋 Scorecard Views

### Monthly Scorecards

#### Non-Large Scorecard (Monthly)
Individual Cluster Head scores across all 13 metrics for Non-Large asset operations, ranked by overall score.

![Non-Large Monthly Scorecard](ch_nl_scorecard_apr26.png)

---

#### Large Scorecard (Monthly)
Individual Cluster Head scores for Large asset operations with the O/B Pendency metric excluded per the Large variant design.

![Large Monthly Scorecard](ch_large_scorecard_apr26.png)

---

#### Overall Scorecard (Monthly)
Blended scorecard combining Non-Large (70%) and Large (30%) scores to produce the final composite rank. This is the primary output reviewed with senior leadership and circulated to Cluster Heads as their official monthly rating.

![Overall Monthly Scorecard](ch_overall_scorecard_apr26.png)

---

### Quarterly Scorecards

#### Non-Large Scorecard (Quarterly — Zone View)
Quarter-level aggregation at zone level for Non-Large operations, enabling regional benchmarking.

![Non-Large Quarterly Scorecard](ch_nl_scorecard_q1_2026.png)

---

#### Large Scorecard (Quarterly — Zone View)
Quarter-level aggregation at zone level for Large operations.

![Large Quarterly Scorecard](ch_large_scorecard_q1_2026.png)

---

#### Overall Scorecard (Quarterly — Zone View)
Blended quarterly scorecard used for zonal performance benchmarking with senior leadership.

![Overall Quarterly Scorecard](ch_overall_scorecard_q1_2026.png)

---

### Rank Trend Views (4-Month Rolling)

#### Non-Large — Score & Rank Trend
Month-over-month score and rank movement for every Cluster Head on Non-Large operations.

![Non-Large Rank Trend](ch_rank_trend_nl.png)

---

#### Large — Score & Rank Trend
Month-over-month tracking for Large asset operations.

![Large Rank Trend](ch_rank_trend_large.png)

---

#### Overall — Score & Rank Trend
Composite rank movement over 4 months — the primary trend view used in senior leadership reviews.

![Overall Rank Trend](ch_rank_trend_overall.png)

---

## 🔄 Governance & Review Process

> *This is where the scorecard becomes a performance management instrument — not just a report.*

### The Monthly Review Cycle

The scorecard operates within a formal monthly governance cadence. Each cycle follows this sequence:

```
Step 1            Step 2                 Step 3                  Step 4
──────────────    ─────────────────────  ──────────────────────  ──────────────────────
Data computed     Internal review        Senior Leadership        Official scorecard
& scores locked   & findings prepared    review — AD & SD level   circulated to each CH
(daily refresh    Key insights, rank     Scores discussed,        as their formal
through month)    movements & risks      ratings endorsed         monthly rating
                  summarised
```

### Step 1 — Daily Data Computation
Scores refresh daily from 13 source systems across reliability, efficiency, safety, and cost. Cluster Heads and managers can track in-month progress before the month closes.

### Step 2 — Internal Review & Insight Preparation
Before the senior leadership review, outputs are analysed for key movements — who has improved, who has declined, which metrics are dragging scores network-wide, and which Cluster Heads need focused attention. Rank trend data across 4 months provides context beyond the current month snapshot.

### Step 3 — Associate Director & Senior Director Review
The scorecard and supporting analysis are presented to the Associate Director and Senior Director. This is a structured review, not an information dump:
- Composite scores and ranks are walked through
- Significant MoM movements are highlighted with operational context
- Section-level (Reliability / Efficiency / Safety / Cost) breakdowns surface where the network is strong and where it is vulnerable
- Specific Cluster Heads flagged for improvement plans or recognition are discussed and agreed

### Step 4 — Official Circulation to Cluster Heads
Following the senior leadership review, the scorecard is formally circulated to each Cluster Head as their **official monthly performance rating**. This is not an informal share — it is the documented basis on which their performance is assessed, feeding into appraisal and rating cycles.

Each Cluster Head receives:
- Their individual scores across all 13 metrics
- Their rank relative to peers
- Their score and rank trend over the past 4 months
- The context of where they stand vs. the network average

### Monthly Review Conversation
The scorecard serves as the structured agenda for each Cluster Head's monthly review conversation. The discussion follows a consistent format:
- Current composite rank and score vs. last month — what moved and why
- Section-level diagnosis — which of Reliability / Efficiency / Safety / Cost is the gap
- Metric-level root cause — the specific operational driver behind the score
- Action plan for the next month with clear ownership and a measurable outcome

---

## 📊 Metric Design — Key Principles

All 13 metrics follow a consistent design philosophy:

- **Formula transparency** — every metric has a clearly defined numerator and denominator, published in the Scorecard Playbook
- **Daily data refresh** — scores update daily from source systems; no manual entry or subjectivity
- **Defined scoring bands** — explicit thresholds mapped to discrete scores, not subjective ratings
- **Section weighting** — metrics grouped into 4 sections with fixed weights adding to 100%
- **Variant handling** — metrics not applicable to a Cluster Head carry 0% weight; remaining weights proportionally redistributed so total always equals 100%
- **Individual calibration where needed** — CPD Score uses cluster-volume-calibrated thresholds per Cluster Head, ensuring the standard is demanding but contextually fair

---

## 💼 Business Value Delivered

| Outcome | How the Scorecard Enabled It |
|---|---|
| Official monthly performance rating for all Cluster Heads | Scorecard circulated post-AD & SD review as the formal rating document |
| Objective basis for appraisal conversations | Formula-driven scores replaced subjective assessments; every rating is traceable to metric performance |
| Senior leadership visibility into field operations | Monthly AD & SD review creates a structured, data-backed forum for operations performance governance |
| Fair evaluation despite operational heterogeneity | Variant weightage structures ensure Cluster Heads rated only on metrics relevant to their operations |
| In-month course correction enabled | Daily data refresh means issues surface in-month, not just at month-end review |
| Consistent national standard | Same framework applied across all zones, clusters, and asset types — PAN India |
| Metric-level accountability | Section and metric breakdown gives each CH and their manager a precise action target |
| Quarterly zonal benchmarking | Zone-level aggregation identifies structural performance patterns for regional interventions |

---

## ⚙️ Technical Implementation

| Component | Detail |
|---|---|
| **Scoring engine** | Automated daily computation from 13 source systems |
| **Data sources** | FDP reports, fleet trackers, functional breach trackers, accruals, national trip trackers |
| **Aggregation logic** | Daily → Monthly → Quarterly, with LZN (Last Zone Night) alignment |
| **Variant handling** | Conditional weightage logic per Cluster Head and asset type |
| **Output views** | Monthly individual, quarterly zone, 4-month rank trend — for Non-Large, Large, and Overall |
| **Overall blending** | Non-Large × 70% + Large × 30% composite |
| **Circulation** | Post-review formal distribution to all Cluster Heads as official rating |

---

## 🛠️ Skills This Project Demonstrates

| Skill Area | Specifics |
|---|---|
| **Performance Framework Design** | End-to-end design of a 13-metric, 4-section weighted scorecard with variant handling for operational heterogeneity |
| **Governance & Process Ownership** | Owns the monthly review cycle end-to-end — from data computation through senior leadership review to official CH circulation |
| **Senior Stakeholder Management** | Monthly structured review with Associate Director and Senior Director; translates data into leadership-ready narratives |
| **People Performance Analytics** | Scorecard serves as the formal rating mechanism for Cluster Heads — directly feeds appraisal and performance management |
| **Fairness by Design** | Variant weightage structures ensure individuals evaluated only on metrics relevant to their operational context |
| **Data Engineering** | Multi-source daily pipeline across FDP, fleet trackers, breach trackers, and accrual systems |
| **Documentation & Governance** | Authored the Scorecard Playbook defining metric logic, data owners, scoring bands, and variant structures |
| **Operational Insight Translation** | Converts metric-level scores into actionable intervention priorities discussed at the leadership level |

---

## 🔒 Data Privacy

All Cluster Head names, individual performance thresholds, actual scores, and ranking data shown in screenshots are masked. Zone and cluster identifiers are anonymised. No personally identifiable operational performance data is present in this repository. The scoring logic, metric definitions, governance process, and framework structure are shared for portfolio purposes only.

---

## 👤 Author

Designed, built, and operationally owns this framework — including monthly data governance, senior leadership review facilitation, and formal scorecard circulation to Cluster Heads.

The framework was formally proposed, reviewed, and signed off at the Senior Director level before deployment.

*Open to conversations about performance framework design, operational governance, or data-driven people management.*

---

*PAN India · Non-Large & Large Operations · Monthly Rating Mechanism · Quarterly Benchmarking*
