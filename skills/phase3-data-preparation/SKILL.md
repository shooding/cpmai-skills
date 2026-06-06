---
name: phase3-data-preparation
description: CPMAI Phase III — Data Preparation. Use when planning or executing data cleansing, feature engineering specs, data labeling/annotation guidelines, dataset balancing for bias prevention, data augmentation, or judging whether a dataset is model-ready. The most labor-intensive CPMAI phase — typically the bulk of AI project effort.
---

# CPMAI Phase III — Data Preparation

Purpose: transform raw data into **model-ready inputs**. This is typically the most
labor-intensive phase of an AI project and where projects are won or lost. CPMAI v7 groups
cleansing **and** augmentation here.

Prerequisite: a Phase II data understanding report (inventory, 4 Vs, ground-truth verdict).
If the user hasn't assessed the data yet, route to `cpmai:phase2-data-understanding` first —
preparing unassessed data wastes the most expensive part of the project.

## Workflow

### Step 1 — Data preparation requirements spec

Define before touching data:
- **Features & labels**: exact fields, derivations, and formats the model needs
- **Transformations**: joins, aggregations, encodings, normalization/scaling rules
- **Quality thresholds**: max missing-value %, dedup rules, validity ranges, freshness
- **Reproducibility**: every transform scripted/versioned — no manual spreadsheet edits

### Step 2 — Cleansing plan

Checklist (adapt to the dataset):
- [ ] Remove/repair corrupt and duplicate records
- [ ] Resolve inconsistent formats (dates, units, encodings, categorical spellings)
- [ ] Handle missing values — deletion vs imputation, justified per field
- [ ] Reconcile conflicting records across source systems (define survivorship rules)
- [ ] Outlier policy: investigate before removing (outliers may be the signal — e.g., fraud)
- [ ] Leakage check: no feature may contain information unavailable at prediction time

### Step 3 — Labeling requirements (if supervised)

- Which examples need annotation, and how many (from Phase II volume analysis)?
- Write **labeling guidelines**: class definitions, edge-case rules, ≥3 worked examples per class
- Quality process: inter-annotator agreement target, gold-standard audit set, adjudication path
- Sourcing: internal SMEs vs vendor vs programmatic/weak labeling vs LLM-assisted pre-labeling

### Step 4 — Balancing & bias mitigation

- Check class balance; plan over/under-sampling or class weights if skewed
- Check segment balance (the Phase II bias scan findings) — augment or re-weight
  under-represented groups so "garbage in, garbage out" doesn't become "bias in, bias out"
- Document every balancing decision — it must be explainable later (Phase V ethics report)

### Step 5 — Augmentation & generative AI assists (where appropriate)

- Synthetic data for rare classes (mark synthetic records; never let them leak into test sets)
- LLM-assisted: auto-labeling drafts (human-verified), feature-transform suggestions,
  data-quality rule generation
- Transfer-learning route: if using pre-trained/foundation models, prep shifts to building
  high-quality fine-tuning/eval sets instead of massive training sets

### Step 6 — Train/validation/test discipline

- Split **before** any fitting-dependent transforms (scalers, encoders fit on train only)
- Time-series → temporal splits, never random
- Freeze a holdout test set now; it must stay untouched until Phase V

### Step 7 — Go/No-Go gate

Run `cpmai:go-no-go` for Phase III: data meets the quality thresholds and labeling
requirements from Step 1, documented and reproducible.

## Deliverable — Data Readiness Document

Suggest `cpmai/03-data-readiness.md`:

```markdown
# Data Readiness — <project name>

## Prep requirements spec
Features/labels: … | Transforms: … | Quality thresholds: …

## Cleansing performed
| Issue | Action | Records affected | Script/ref |

## Labeling
Guidelines: <link> | Volume labeled: … | IAA score: … | Audit result: …

## Balancing & bias mitigation
Class balance before/after: … | Segment adjustments: … | Rationale: …

## Augmentation
Synthetic/augmented volume: … | Marked & excluded from test: ✅

## Splits
Train/val/test: …/…/… | Method: <random|temporal|grouped> | Test set frozen: ✅

## Phase III Go/No-Go
Verdict: GO / NO-GO / ITERATE-BACK — <reason>
```

## Guardrails

- **No leakage**: any feature computed with post-outcome information invalidates everything
  downstream. Check joins and aggregation windows explicitly.
- Reproducibility is non-negotiable — if prep can't be re-run from raw data by script,
  retraining in production (Phase VI) will be impossible.
- Don't gold-plate: data only needs to meet the thresholds in the spec, not perfection.
