---
name: phase1-business-understanding
description: CPMAI Phase I — Business Understanding. Use when starting a new AI/ML initiative, deciding whether AI is the right solution, writing an AI project charter or problem statement, estimating AI project ROI, or defining business success criteria for an AI project. Produces a problem statement, AI-fit assessment, pattern match, ROI estimate, and project charter.
---

# CPMAI Phase I — Business Understanding

Purpose: align the AI initiative to a **specific, measurable business need before any technical
work**. Business-first, not AI-first. This phase prevents the single biggest cause of AI project
failure: solving the wrong problem (or solving a non-problem with AI).

## Workflow

Interview the user step by step (don't dump all questions at once), then generate the
deliverables. If the user already has answers in context (docs, code, prior discussion), use
them and confirm rather than re-asking.

### Step 1 — Problem statement (business terms only)

Elicit:
- What business problem are we solving? (not "we want to use AI")
- Who feels the pain, and what does it cost today? (baseline)
- What does success look like as a **measurable business outcome with a deadline**?
  - Good: "reduce customer churn by 15% within 6 months"
  - Bad: "achieve 90% model accuracy"
- Who is the executive sponsor, and who owns the outcome after deployment?

Reject technical success criteria. Convert any model metric the user proposes into the business
KPI it is supposed to move.

### Step 2 — Is AI even the right solution?

Apply these tests:
1. **DIKUW check** — does the problem require learning from data (Data → Information →
   Knowledge → Understanding → Wisdom), or just retrieving/aggregating it?
2. **Automation vs AI** — could deterministic rules, RPA, a dashboard, or a process change
   solve it faster and cheaper? If yes, recommend that and stop. Separate the cognitive
   components (need ML) from non-cognitive components (plain engineering).
3. **Probabilistic tolerance** — can the business tolerate being wrong X% of the time? If a
   single wrong answer is unacceptable, AI may be the wrong tool.

### Step 3 — Match to the Seven Patterns of AI

Map the need to one or more patterns (delegate detail to `cpmai:seven-patterns` if the user
wants depth): Hyperpersonalization · Autonomous Systems · Predictive Analytics & Decision
Support · Conversational/Human Interaction · Patterns & Anomalies · Recognition · Goal-Driven
Systems. The pattern determines data needs, algorithms, and team skills.

### Step 4 — ROI and feasibility

- Estimate time-to-ROI with **best / base / worst** scenarios.
- Cost side: data acquisition & prep (usually the largest), talent, infrastructure, ongoing
  monitoring/retraining (never zero), compliance.
- Pilot vs proof-of-concept: a POC proves technical feasibility; a pilot proves business value
  in a bounded real setting. Name which one phase-1 output funds.

### Step 5 — Team, governance & ethics at kickoff

- Roles: sponsor, product/business owner, data scientist(s), data engineer, ML engineer,
  domain SMEs. Prefer T-shaped members who bridge business and technical.
- Run a kickoff **AI ethics risk scan**: Does this application make or influence decisions about
  people? Bias risk across groups? Consent/privacy exposure (GDPR/PII)? Explainability
  requirements? Regulated domain (health, finance, HR → high-risk under EU AI Act)?

### Step 6 — Go/No-Go gate

Run `cpmai:go-no-go` for Phase I, or apply its Phase-I criteria inline.

## Deliverable — AI Project Charter

Produce a markdown file (suggest `cpmai/01-project-charter.md` in the user's project) with:

```markdown
# AI Project Charter — <project name>

## Problem statement
<business problem, who/what/cost of status quo>

## Business success criteria
- KPI: <metric> | Baseline: <today> | Target: <goal> | By: <date>

## AI appropriateness
- DIKUW / cognitive-vs-automation verdict: <AI justified because…>
- Simpler alternatives considered: <list, why rejected>

## AI pattern(s)
<pattern(s) + 1-line rationale>

## ROI estimate
| Scenario | Cost | Benefit | Time-to-ROI |
|---|---|---|---|
| Best / Base / Worst | … | … | … |

## Team & ownership
- Sponsor: … | Outcome owner (post-deploy): … | Roles: …

## Ethics & governance risk scan
- Decisions about people: y/n | Bias risk: … | Consent/privacy: … | Explainability need: … | Regulatory: …

## Phase I Go/No-Go
- Verdict: GO / NO-GO / CONDITIONAL — <conditions>
```

## Guardrails

- If the user cannot state a measurable business outcome, **do not proceed to data or model
  discussion** — that is the #1 failure mode CPMAI exists to stop.
- "Leadership wants AI" is not a problem statement. Push back constructively.
- Success metrics must be observable by the business without ML knowledge.
