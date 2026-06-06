---
name: phase4-model-development
description: CPMAI Phase IV — Model Development. Use when defining model requirements, choosing algorithms or pre-trained/foundation models, structuring ML experiments, setting up experiment tracking/logs, or deciding between building, fine-tuning, and buying a model. Hypothesis-driven, iterative experimentation — experimentation is the process, not failure.
---

# CPMAI Phase IV — Model Development

Purpose: build the model(s) and supporting AI components through **structured, hypothesis-driven
experimentation**. In CPMAI, experiments that "fail" are not failures — they are the process.
Fail fast, learn fast, improve faster. Test multiple approaches, not one.

Prerequisite: model-ready data with frozen test set (Phase III). If data prep isn't done,
route back — modeling on unprepared data produces unreliable conclusions.

## Workflow

### Step 1 — Model development requirements

Translate the Phase I business criteria into model requirements **before** training:
- **Task**: what exactly is predicted/classified/generated, at what granularity
- **Quality thresholds**: minimum acceptable metric values, chosen for the business risk
  profile (e.g., recall-weighted for fraud, precision-weighted for spam)
- **Operational constraints**: inference latency, throughput, cost-per-prediction,
  memory/hardware, on-prem vs cloud
- **Explainability requirement**: from the Phase I ethics scan — does a regulator/customer
  need to understand individual decisions? This constrains model choice.

### Step 2 — Approach selection (build vs adapt vs buy)

Evaluate in this order, simplest first:
1. **Baseline**: a trivial model (majority class, simple heuristic, linear/logistic
   regression). Every later model must beat this to justify its complexity.
2. **Classical ML** (trees/GBMs, etc.) — often best for tabular business data; explainable
3. **Pre-trained / foundation models + fine-tuning or prompting** — when the pattern is
   language, vision, or speech; shifts effort from training to evaluation
4. **Custom deep learning** — only with the data volume and team to support it

CPMAI lesson: **simpler, explainable models often deliver more business value than complex
ones.** Recommend the simplest approach that meets requirements.

### Step 3 — Experiment design & tracking

Every experiment gets a log entry *before* it runs:

```markdown
| ID | Hypothesis | Change vs baseline | Dataset ver | Result (val metric) | Decision |
|----|------------|--------------------|-------------|---------------------|----------|
| E01 | GBM beats logistic baseline on churn AUC | model=xgboost | data-v3 | … | keep/drop |
```

Rules:
- One variable per experiment where feasible
- Validation set only — the frozen test set is untouched until Phase V
- Track: code version, data version, hyperparameters, seed, metric, wall-time/cost
- Time-box iterations; review the log at each iteration boundary with the team

### Step 4 — Fairness checks during development (not after)

For each candidate model, compute the chosen quality metrics **per segment/protected group**
from the Phase II bias scan. A model that wins on average but fails a segment is not a winner.

### Step 5 — Go/No-Go gate

Run `cpmai:go-no-go` for Phase IV: at least one candidate meets the Step 1 thresholds on
validation data within operational constraints, experiments are documented, fairness checked.
If no candidate gets close → iterate back (often to Phase III for better features/labels, or
Phase I to renegotiate thresholds).

## Deliverable — Model Development Record

Suggest `cpmai/04-model-development.md`:

```markdown
# Model Development — <project name>

## Model requirements
Task: … | Quality thresholds: <metric ≥ x, per business rationale> |
Latency: … | Cost/prediction: … | Explainability: …

## Approaches tested
Baseline: <approach + score> | Candidates: …

## Experiment log
<table as above, or link to tracking tool>

## Fairness snapshot
| Segment | Metric | Δ vs overall |

## Recommended candidate(s)
<model, version, why — including simplicity justification>

## Phase IV Go/No-Go
Verdict: GO / NO-GO / ITERATE-BACK — <reason>
```

## Guardrails

- **Never report test-set numbers in this phase.** Touching the holdout before Phase V
  invalidates the evaluation.
- A model that can't meet the latency/cost constraint is a dead end no matter its accuracy —
  check operational constraints early, not after tuning.
- Watch for overfitting: large train-vs-validation gaps must be investigated before a
  candidate advances.
- Build the sustainment hooks now (model serialization, versioning, retraining script) —
  Phase VI depends on them.
