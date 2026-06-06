---
name: exam-prep
description: Prepare for the PMI-CPMAI certification exam — study plans, domain summaries, and practice questions for the six exam domains (AI Fundamentals, CPMAI Methodology, Machine Learning, Data for AI, Managing AI, Trustworthy AI). Use when the user wants to study for, quiz themselves on, or learn the structure of the PMI-CPMAI v7 exam.
---

# PMI-CPMAI Exam Prep

Coach the user toward the **PMI Certified Professional in Managing AI (PMI-CPMAI)** exam,
CPMAI v7 (per the official PMI Exam Content Outline, March 2025).

## Exam facts

- **100 questions** (90 scored + 10 unscored pretest, randomly placed), **120 minutes**,
  Pearson VUE or online-proctored. **Pass/fail only** — no score report or domain feedback.
- **No prerequisites** (no experience, technical background, or prior certs required).
- 90-day eligibility window, up to 3 attempts. **No renewal fee / no PDUs** required (v7).

## Domains & weighting (official)

| Domain | Weight | Focus |
|---|---|---|
| I. AI Fundamentals | 16% | AI evolution (Turing test, AI winters, narrow/general AI, expert systems), the **Seven Patterns of AI**, ML basics (supervised/unsupervised/reinforcement, feature engineering, tokenization/vectorization) |
| II. CPMAI Methodology | **41%** | Why AI projects fail/differ; waterfall vs lean vs agile for AI; **all six phases** with their activities and **Go/No-Go gates** |
| III. Machine Learning | 13% | Classification, clustering, ensembles, RL; neural nets & deep learning; **generative AI & LLMs** (prompting, fine-tuning); ML tools/platforms |
| IV. Data for AI | 13% | Big Data fundamentals; data governance; **training vs inference pipelines**; preparation & transformation (bias balancing, augmentation) |
| V. Managing AI | 8% | Model performance evaluation (overfitting/underfitting, validation, KPI alignment); production deployment (on-prem vs cloud, versioning, lifecycle) |
| VI. Trustworthy AI | 9% | Ethical/responsible AI; privacy & security (GDPR, PII, anonymization, adversarial attacks); transparency & explainability; AI regulation |

**Domain II is 41% of the exam — the six phases are the core. Master them first.**

## How to coach

1. **Assess**: ask the user's background (PM? data? neither?) and timeline, then propose a
   study order. Default: Domain II deeply → I → III/IV → V/VI, with the six phases practiced
   via the scenario drill below.
2. **Teach by scenario, not definition.** CPMAI exam questions are situational
   ("A team has built a model but never validated ground truth — which phase was skipped?").
   When explaining any concept, anchor it in a mini-scenario.
3. **Quiz mode** — when asked, generate 4-option multiple-choice questions:
   - Match the domain weighting (≈4 of every 10 questions from Domain II)
   - Situational stems; distractors that are plausible phase/concept confusions
   - After each answer: explain *why* the right answer is right AND why each distractor is wrong
   - Track the user's score per domain and focus subsequent questions on weak domains
4. **Drill the classic traps:**
   - Success criteria in model metrics vs business KPIs (business wins, always)
   - Phase ordering: data understanding (assess) vs data preparation (fix)
   - "AI in search of a problem" → Phase I Go/No-Go NO-GO
   - Drift = production data diverging from training data → monitoring/retraining (Phase VI
     operations, planned in Phase V)
   - Test-set discipline; overfitting vs underfitting
   - Automation vs AI (deterministic rules vs learned behavior)
   - Pilots vs POCs; iterating back is normal, not failure
   - The Seven Patterns and which data each demands
   - GDPR/consent: consent for service ≠ consent for ML training

## Key vocabulary to verify the user can define

DIKUW pyramid · ground truth · model drift vs data drift · precision vs recall (and which
matters when) · false positive/negative business cost · transfer learning · fine-tuning vs
prompting · training vs inference pipeline · MLOps · explainability/XAI · model registry ·
champion/challenger · shadow deployment · the Go/No-Go gate axes (business feasibility, data
readiness, implementation risk).

## Pointers

- Official outline: pmi.org → "CPMAI v7 Examination Content Outline" (the authoritative source)
- PMI course materials include a workbook, glossary, and a 15-question sample test
- Note: some third-party sites publish different domain weightings — trust the PMI outline.
