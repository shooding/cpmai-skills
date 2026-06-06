---
name: phase6-operationalization
description: CPMAI Phase VI — Model Operationalization. Use when deploying an ML model to production, writing a deployment runbook, planning model monitoring/MLOps, integrating AI into business workflows and enterprise systems, defining SLAs/rollback/fallback for AI systems, planning model versioning and retraining pipelines, or measuring realized ROI of a deployed AI solution. AI projects don't end at go-live.
---

# CPMAI Phase VI — Model Operationalization

Purpose: move the model from experiment to **live business capability** — integrated,
monitored, governed, and maintained. This is where most AI initiatives collapse: launching a
capability is manageable; **sustaining it operationally across an enterprise is the real
challenge**. AI projects don't end at go-live; the lifecycle continues as long as the model
runs.

Prerequisite: a Phase V GO verdict with drift/lifecycle plan. Operational planning should have
*started* in Phase I — if it didn't, expect integration surprises and say so.

## Workflow

### Step 1 — Deployment architecture

- Training → inference transition: how the trained artifact becomes a serving system
- Target: cloud managed ML service (scalability) vs on-prem (sensitive data, latency) vs edge
- Integration map: every enterprise touchpoint — CRM, APIs, data pipelines, auth/security
  controls, business workflow systems. The model is not an island; it joins live processes
  (e.g., churn risk > 70% → CRM automatically triggers retention campaign to the
  relationship manager)
- Separate **training pipeline** from **inference pipeline** explicitly

### Step 2 — Phased rollout plan

- Stages: shadow mode (predict, don't act) → canary/small segment → phased % → full
- SLA definition: availability, latency, prediction freshness
- Security sign-off and compliance review **before** go-live
- **Fallback mechanism**: what happens when the model is down or low-confidence —
  rule-based default? Human queue? Previous model version?
- **Rollback plan**: one tested procedure to revert to the previous model/system state

### Step 3 — Monitoring & management (continuous — this never ends)

Implement the Phase V drift plan as running infrastructure:

| Layer | What to watch | Example signals |
|---|---|---|
| System | serving health | uptime, latency, error rate |
| Data | input drift | feature distributions vs training, schema breaks, missing rates |
| Model | prediction quality | prediction distribution shift, realized accuracy/precision vs threshold, false positives |
| Business | the Phase I KPI | churn rate, fraud losses, conversion, customer response behavior |

- Alerting wired to the Phase V thresholds (alert / retrain / rollback / retire)
- **Named ownership**: who owns model performance after deployment — by name/role, not
  "the team". Unowned models are the classic post-deployment failure.

### Step 4 — Model update & version control

- Model registry: every production model versioned with its training data version, code
  version, and evaluation scorecard
- Retraining pipeline: scripted end-to-end (Phase III prep scripts → Phase IV training →
  Phase V evaluation gates) so a retrain is routine, not a project
- Champion/challenger or A/B process for promoting a retrained model
- Audit trail of model decisions retained per the ethics/regulatory requirements

### Step 5 — Value realization (closes the loop to Phase I)

- At 6–12 months: measure the **realized** business KPI vs the Phase I target and compute
  actual ROI (e.g., "churn decreased 18% vs 15% target; ROI = $X")
- Report in business terms to the sponsor — this is the deliverable leadership invested in
- Lessons learned: what to reuse, what to avoid, feeding the organization's next AI initiative
- Decide: expand scope / maintain / retire

## Deliverable — Deployment Runbook & Operations Plan

Suggest `cpmai/06-operations-runbook.md`:

```markdown
# Operations Runbook — <project name>

## Architecture
Serving: <cloud/on-prem/edge> | Integrations: … | Pipelines: training=… inference=…

## Rollout
Stages & dates: shadow → canary → … | SLA: … | Security sign-off: <who/date>
Fallback: … | Rollback procedure: …

## Monitoring
| Layer | Signal | Threshold | Alert routed to |
Ownership: model performance owner = <name/role>

## Update & versioning
Registry: … | Retraining trigger: … | Promotion process: … | Audit trail: …

## Value realization
KPI baseline: … | Target: … | Realized (date): … | ROI: …
Lessons learned: …
```

## Guardrails

- **No go-live without fallback + tested rollback.** An AI system without a fallback takes
  the business process down with it.
- Monitoring is a budgeted, permanent operating cost — if there's no budget line for it,
  flag the project as not operationally ready.
- "Deployed" is not "done": success is declared at value realization (realized KPI), not at
  go-live.
- If ownership after deployment is unclear, escalate now — that ambiguity is the failure mode.
