---
name: phase2-data-understanding
description: CPMAI Phase II — Data Understanding. Use when assessing whether data exists and is sufficient for an AI/ML project, building a dataset inventory, validating ground truth, evaluating training data quantity/quality/bias, running a data privacy impact assessment, or dealing with limited training data. Profiling and assessment only — cleaning belongs to Phase III.
---

# CPMAI Phase II — Data Understanding

Purpose: determine **what data the AI solution needs, whether it exists, where it lives, and
whether it can be trusted** — without modifying it yet (cleansing/labeling is Phase III).
Data is the #1 AI project risk variable; this phase is where most fatal flaws are caught cheaply.

Prerequisite: a Phase I business problem and AI pattern. If missing, route to
`cpmai:phase1-business-understanding` first — data needs are derived from the pattern.

## Workflow

### Step 1 — Derive data requirements from the business problem

For the chosen AI pattern, list: target/label (what the model predicts), candidate features,
granularity, history depth, and refresh frequency needed. E.g., churn prediction → per-customer
transaction history, service interactions, app behavior, engagement patterns + churn labels.

### Step 2 — Dataset inventory

For each candidate dataset capture: name/system of record · owner · access method · volume ·
update cadence · time coverage · known quality issues · cost/licensing · consent basis.

### Step 3 — The 4 Vs assessment

| V | Question | Red flag |
|---|---|---|
| Volume | Enough examples for the model to learn? Enough per class? | Rare positive class with few examples |
| Variety | All needed modalities/sources covered? | Key signal lives in a system you can't access |
| Velocity | Can data arrive as fast as inference needs it? | Training data is batch but decisions are real-time |
| Veracity | Is it accurate, complete, consistent? | Fields populated differently across eras/systems |

### Step 4 — Ground truth validation

- Where do labels come from, and how reliable is that source?
- Are labels consistent across annotators/systems/time periods?
- Is the labeled population representative of the production population?
- Spot-check: sample records and verify labels against reality.

### Step 5 — Bias & representativeness scan

- Compare dataset demographics/segments vs the population the model will serve.
- Look for historical bias baked into labels (e.g., past human decisions as ground truth —
  the Amazon hiring-tool failure mode).
- Flag proxy variables that encode protected attributes (zip code, name, etc.).

### Step 6 — Privacy, consent & regulatory check (DPIA-lite)

- PII present? Lawful basis/consent for *this* use (consent for service ≠ consent for ML)?
- Cross-border transfer, retention limits, right-to-erasure implications for trained models?
- Regulated domain rules (HIPAA, PCI, GDPR, EU AI Act risk class)?

### Step 7 — Limited-data strategy (if volume is short)

Options to evaluate: data augmentation · synthetic data · transfer learning / pre-trained or
foundation models · semi-supervised or weak supervision · active learning · buying/partnering
for data · narrowing scope to a data-rich segment.

### Step 8 — Go/No-Go gate

Run `cpmai:go-no-go` for Phase II. Iterating back to Phase I (rescoping the problem to match
data reality) is a normal, healthy outcome — say so explicitly.

## Deliverable — Data Understanding Report

Suggest `cpmai/02-data-understanding.md`:

```markdown
# Data Understanding Report — <project name>

## Data requirements (from business problem)
Target/label: … | Features: … | Granularity: … | History: … | Refresh: …

## Dataset inventory
| Dataset | Owner | Access | Volume | Coverage | Quality issues | Consent basis |

## 4 Vs assessment
Volume: 🟢/🟡/🔴 … | Variety: … | Velocity: … | Veracity: …

## Ground truth
Source: … | Reliability: … | Representativeness: … | Spot-check result: …

## Bias & representativeness
Findings: … | Proxy-variable risks: …

## Privacy & regulatory
PII: … | Lawful basis: … | Constraints: …

## Limited-data strategy (if applicable)
…

## Phase II Go/No-Go
Verdict: GO / NO-GO / ITERATE-BACK — <reason>
```

## Guardrails

- **Do not clean or transform data in this phase** — assess only. Mixing assessment with
  fixing hides how bad the data really is.
- "We have lots of data" ≠ "we have the right data." Volume without relevant features or
  reliable labels is a NO-GO.
- If ground truth cannot be validated, the project cannot succeed regardless of the model.
