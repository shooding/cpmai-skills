---
name: phase5-model-evaluation
description: CPMAI Phase V — Model Evaluation. Use when evaluating an ML model before deployment, building an evaluation scorecard, translating model metrics (precision/recall/F1) into business outcomes, checking for overfitting or bias, writing an AI ethics report, or defining drift/retraining/rollback thresholds. Judges models against technical AND business criteria.
---

# CPMAI Phase V — Model Evaluation

Purpose: decide whether the candidate model is good enough to operationalize — judged against
**both technical metrics and business criteria**. A model can hit 94% accuracy and still fail
the business. This phase also defines how the model will be watched and retired *before* it
ships.

Prerequisite: candidate model(s) from Phase IV and the untouched frozen test set from Phase III.

## Workflow

### Step 1 — Evaluation questions & criteria (write these first)

Turn Phase I business success criteria into pass/fail checks:
- **Technical**: metric thresholds on the frozen test set (accuracy, precision, recall, F1,
  AUC — chosen per use case), latency, cost-per-prediction
- **Business**: projected impact on the Phase I KPI (e.g., "at this recall and this campaign
  conversion rate, projected churn reduction = X% vs 15% target"), acceptable
  false-positive/false-negative *business* costs, expected alert volume vs team capacity
- **Trust**: fairness across segments, explainability requirement met, audit trail exists

Pick the metric that matches the business risk: missed fraud (false negatives) usually costs
more than false alarms; for spam filtering it's the reverse. Make the trade-off explicit.

### Step 2 — Run the evaluation

- Single pass on the **frozen test set** — this is its first and only use
- Compare against the Phase IV baseline and current business-as-usual performance
- Overfit/underfit check: train vs test gap analysis
- Segment breakdown: every metric per protected group / key customer segment
- Stress/edge cases: out-of-range inputs, missing features, adversarial-ish inputs

### Step 3 — Translate to business terms

Produce the sentence leadership actually needs, e.g.:
> "At the chosen threshold, the model flags 1,200 customers/month; ~840 are genuine churn
> risks (70% precision). If retention offers convert at the historical 20%, projected churn
> reduction is ~17% — exceeding the 15% target, at a campaign cost of $X."

Never present a confusion matrix without its business translation.

### Step 4 — Ethics report

- Fairness results per segment, with mitigation decisions
- Explainability: how individual decisions will be explained to affected people/regulators
- Documented limitations and approved/unapproved use cases for the model

### Step 5 — Drift & lifecycle plan (decide now, not in production)

- **Monitoring signals**: input data distribution drift, prediction distribution shift,
  realized-outcome metric decay, business KPI tracking
- **Thresholds**: at what measured decay do we (a) alert, (b) retrain, (c) roll back,
  (d) retire the model
- **Retraining**: cadence or trigger-based; who owns it; where the budget lives
- Drift is certain — customer behavior, markets, and data pipelines all change. A model
  trained on 2022 behavior quietly degrades by 2025. Plan for it as a scoped deliverable.

### Step 6 — Go/No-Go gate

Run `cpmai:go-no-go` for Phase V. Outcomes: GO to operationalize · ITERATE back (commonly to
Phase III/IV — better data beats better algorithms) · NO-GO/stop (a legitimate, money-saving
outcome — say so).

## Deliverable — Evaluation Scorecard

Suggest `cpmai/05-evaluation-scorecard.md`:

```markdown
# Evaluation Scorecard — <project name>

## Criteria & results (frozen test set)
| Criterion | Type | Threshold | Result | Pass |
|---|---|---|---|---|
| <recall> | technical | ≥ … | … | ✅/❌ |
| <projected KPI impact> | business | ≥ … | … | ✅/❌ |
| <segment fairness gap> | trust | ≤ … | … | ✅/❌ |
| <latency p95> | operational | ≤ … | … | ✅/❌ |

## Business translation
<the leadership sentence>

## Overfit check
Train vs test gap: … | Verdict: …

## Ethics report
Fairness: … | Explainability: … | Limitations & approved uses: …

## Drift & lifecycle plan
Monitor: … | Alert at: … | Retrain at: … | Roll back at: … | Retire at: … | Owner: …

## Phase V Go/No-Go
Verdict: GO / ITERATE-BACK / NO-GO — <reason>
```

## Guardrails

- The test set is used **once**. If the model fails and you iterate, future evaluation needs
  fresh holdout data or strict cross-validation discipline.
- Don't let an averaged metric hide a failing segment — segment breakdown is mandatory.
- An evaluation without business translation is incomplete; leadership does not invest in AUC.
