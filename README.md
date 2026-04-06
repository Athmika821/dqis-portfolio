# Data Quality Intelligence System (DQIS)

> A self-monitoring data intelligence system that predicts customer churn with confidence scoring, catches data quality issues across 5 layers, and improves its own accuracy over time through 4 feedback loops.
>
> **Full source code available on request** — [LinkedIn](https://www.linkedin.com/in/athmika-t-p-a0a22b94/) · athmikatp75@gmail.com

---

## What This System Does

Most data pipelines produce numbers and hope they're right.

This system produces numbers, tells you how confident it is, detects when something breaks, diagnoses why, and recommends exactly what to fix.

## Architecture

SIGNAL          → Is the data arriving? Is it clean? Is it complete?
7 staging models · 21 schema checks · freshness monitoring
INTERPRETATION  → What do the events mean?
Session stitching · funnel analysis · cohort retention
Churn signal extraction · cross-table consistency
CONFIDENCE      → How much should we trust this prediction?
6-signal churn model · 3-component confidence scoring
Signal agreement + data completeness + recency
ACTION          → Who should do what, ranked by revenue impact?
Revenue-ranked action queue · team routing
Decision latency tracking · expansion opportunities
LEARNING        → Was the prediction right? How do we get better?
TP/FP/FN/TN tracking · false negative investigation
Threshold auto-adjustment · alert quality monitoring

## By The Numbers

| | |
|---|---|
| **Events processed** | 473,115 |
| **Users tracked** | 2,455 |
| **Quality checks** | 43 automated |
| **dbt models** | 28 |
| **Feedback loops** | 4 |
| **Automation workflows** | 4 (n8n) |
| **Churn signals per user** | 6 |

## The Self-Improvement Story

The system doesn't just predict. It tracks whether its predictions were right and tells you how to fix them.

**Iteration 1:**
- Precision: 100% · Recall: 0.8%
- Caught 1 churner. Missed 120.
- System self-diagnosis: *"Thresholds too conservative. Lower from 0.55 to 0.40."*

**After following the system's recommendation:**
- True positives: 1 → 21
- Revenue at risk identified: $29 → $5,220
- Action queue: 1 user → 20 users ranked by MRR

**Current state:**
- Precision: 30.1% · Recall: 18.2%
- System assessment: *"Add new signals to reduce false positives."*

The system investigates every missed churner: which signal was borderline? Was there insufficient data? Every miss teaches the system something new.

## Confidence Scoring

Every prediction has two outputs: a risk score and a confidence score.

Confidence is built from:
- **Signal agreement** - do all 6 indicators agree?
- **Data completeness** - do we have all 6 signals or only 3?
- **Recency** - measured yesterday or 45 days ago?

High confidence → auto-trigger action.
Low confidence → stay silent.

A prediction based on 6 fresh, agreeing signals is treated differently from one based on 3 stale, conflicting ones.

## What Makes This Different

| Traditional | This System |
|------------|-------------|
| Pipeline runs, hope it works | Pipeline verifies its own output |
| Dashboard shows numbers | Numbers come with confidence scores |
| Issues found manually | Issues ranked by revenue impact |
| Predictions never validated | Every prediction checked after 30 days |
| Thresholds set once | Thresholds auto-adjust based on accuracy |
| System stays the same | System gets smarter each iteration |

## Stack

Supabase (PostgreSQL) · dbt Core · n8n · Claude API · Metabase

**Philosophy:** 90% deterministic SQL, 10% AI for ambiguity. Not an AI project with some SQL .A SQL-first intelligence system that uses AI only where rules can't reach.


## Built By

**Athmika T.P.** - Analytics Engineer building systems that make decisions, not just dashboards.

[LinkedIn](https://www.linkedin.com/in/athmika-t-p-a0a22b94/) · [GitHub](https://github.com/Athmika821)
