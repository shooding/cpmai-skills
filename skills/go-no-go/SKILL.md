---
name: go-no-go
description: Run a CPMAI Go/No-Go phase-gate assessment for an AI/ML project. Use when deciding whether an AI project should proceed to the next phase, be rescoped, or be stopped — at any of the six CPMAI phase gates. Also use when the user asks "should we proceed", "is this AI project viable", or wants a structured gate review. Evaluates business feasibility, data readiness, and implementation risk.
---

# CPMAI Go/No-Go Assessment

CPMAI places a Go/No-Go gate at the **end of every phase**. The gate evaluates three axes —
**business feasibility, data readiness, implementation risk** — and yields one of:

- **GO** — criteria met, proceed to next phase
- **CONDITIONAL GO** — proceed only after named conditions are met (list them)
- **ITERATE-BACK** — return to an earlier phase (normal and healthy; name the phase and why)
- **NO-GO / STOP** — stop the initiative. Frame this as a *success of the methodology*: a
  $50k stop in Phase I beats a $2M failure in production. Failed enterprise AI initiatives
  average $500k–$5M in sunk cost.

## How to run the gate

1. Ask which phase is ending (or infer from context).
2. Walk the phase's criteria below as a checklist with the user — score each 🟢/🟡/🔴 with a
   one-line justification grounded in their actual evidence (not optimism).
3. Any 🔴 on a "hard" criterion forces NO-GO or ITERATE-BACK. Multiple 🟡 → CONDITIONAL at best.
4. Output a short gate report: scorecard table, verdict, conditions/iterate-back target, and
   the single biggest risk going into the next phase.

## Phase I gate — Business Understanding (the most important gate)

Hard criteria:
- [ ] Business problem is specific and measurable (KPI + baseline + target + deadline)
- [ ] AI is genuinely appropriate — a simpler non-AI solution was considered and rejected
      with reasons (automation vs AI test)
- [ ] Matched to ≥1 of the Seven Patterns of AI
- [ ] Executive sponsor committed; post-deployment outcome owner identified
- [ ] Data plausibly exists at sufficient quality/quantity (to be verified in Phase II)
- [ ] ROI estimate (best/base/worst) justifies cost and risk
- [ ] Ethics/regulatory scan done; no unacceptable blocker

Classic NO-GO triggers: "AI in search of a problem" · success defined only in model metrics ·
no sponsor · data doesn't exist or is inaccessible · simpler solution wins.

## Phase II gate — Data Understanding

- [ ] Required datasets identified, accessible, with named owners
- [ ] 4 Vs assessment passed (volume, variety, velocity, veracity) for the chosen pattern
- [ ] Ground truth validated as reliable and representative
- [ ] Bias/representativeness scan done; mitigation path exists for findings
- [ ] Privacy/consent/regulatory basis confirmed for *this* use of the data
- [ ] If data is short: a credible limited-data strategy is chosen

## Phase III gate — Data Preparation

- [ ] Data meets the quality thresholds defined in the prep spec
- [ ] Labeling complete to required volume with measured inter-annotator agreement
- [ ] Dataset balanced / bias-mitigated, with decisions documented
- [ ] All transforms scripted and reproducible from raw data
- [ ] No data leakage (features available at prediction time only)
- [ ] Test set frozen and quarantined

## Phase IV gate — Model Development

- [ ] ≥1 candidate meets quality thresholds on *validation* data
- [ ] Candidate satisfies operational constraints (latency, cost, infra, explainability)
- [ ] Beats the simple baseline by enough to justify its complexity
- [ ] Fairness checked per segment during development
- [ ] Experiments documented (log with data/code versions)
- [ ] Test set still untouched

## Phase V gate — Model Evaluation

- [ ] Technical thresholds met on the frozen test set
- [ ] **Business translation shows the Phase I KPI target is achievable**
- [ ] No failing segment hidden behind the average; ethics report complete
- [ ] Overfit check passed (train/test gap acceptable)
- [ ] Drift plan exists: monitoring signals + alert/retrain/rollback/retire thresholds + owner
- [ ] Stakeholders accept the false-positive/false-negative trade-off in business terms

## Phase VI gate — Go-live readiness (within Operationalization)

- [ ] Integration tested with real enterprise systems (CRM/APIs/workflows)
- [ ] SLA defined; security sign-off and compliance review complete
- [ ] Fallback mechanism implemented; rollback procedure tested
- [ ] Monitoring live across system/data/model/business layers, alerts wired
- [ ] Named owner of post-deployment model performance
- [ ] Retraining pipeline and model registry operational
- [ ] Phased rollout plan (shadow → canary → full) approved

## Output format

```markdown
# Go/No-Go — Phase <N> gate — <project>

| Criterion | Score | Evidence |
|---|---|---|
| … | 🟢/🟡/🔴 | … |

**Verdict: <GO | CONDITIONAL GO | ITERATE-BACK to Phase N | NO-GO>**
Conditions / reason: …
Biggest risk entering next phase: …
```
