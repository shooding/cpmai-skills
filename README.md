# CPMAI Skills — a Claude Code plugin for AI project management

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin that turns the
**PMI-CPMAI v7** (Cognitive Project Management for AI) methodology into hands-on skills.
Use it to run real AI/ML projects through the six CPMAI phases — producing concrete
deliverables at each phase — or to prepare for the PMI-CPMAI certification exam.

> CPMAI was created by Cognilytica (acquired by PMI in 2024). It is a vendor-agnostic,
> data-centric, AI-specific, iterative methodology that evolved from CRISP-DM, designed to
> address why ~80% of AI projects never reach production.

## Installation

```
/plugin marketplace add shooding/cpmai-skills
/plugin install cpmai@cpmai-skills
```

Or clone and load locally:

```
git clone https://github.com/shooding/cpmai-skills.git
claude --plugin-dir ./cpmai-skills
```

## Skills

| Skill | What it does | Deliverable |
|---|---|---|
| `cpmai:cpmai-coach` | Explains the methodology, locates your project's phase, routes to the right skill | — |
| `cpmai:phase1-business-understanding` | Is AI the right solution? Business-first scoping, ROI, ethics kickoff scan | AI Project Charter |
| `cpmai:phase2-data-understanding` | Dataset inventory, 4 Vs assessment, ground-truth validation, bias & privacy scan | Data Understanding Report |
| `cpmai:phase3-data-preparation` | Cleansing plan, labeling guidelines, balancing/bias mitigation, split discipline | Data Readiness Document |
| `cpmai:phase4-model-development` | Model requirements, build-vs-adapt-vs-buy, hypothesis-driven experiment log | Model Development Record |
| `cpmai:phase5-model-evaluation` | Technical + business evaluation, ethics report, drift/retraining thresholds | Evaluation Scorecard |
| `cpmai:phase6-operationalization` | Deployment runbook, phased rollout, monitoring layers, value realization | Operations Runbook |
| `cpmai:go-no-go` | Structured phase-gate review at any of the six gates | Gate Report |
| `cpmai:seven-patterns` | Maps a business problem to the Seven Patterns of AI | Pattern Fit Matrix |
| `cpmai:exam-prep` | Study coaching + practice questions for the PMI-CPMAI v7 exam (official domain weights) | — |

Skills trigger automatically from natural requests ("help me scope an AI project",
"is our data ready for ML?", "quiz me for the CPMAI exam"), or invoke them explicitly.

## Example session

```
> We want to use AI to reduce customer churn at our bank.

→ cpmai:phase1-business-understanding kicks in: turns "use AI" into
  "reduce churn 15% within 6 months", checks AI is actually warranted,
  matches the problem to Predictive Analytics + Hyperpersonalization,
  drafts the charter, and runs the Phase I Go/No-Go gate.
```

## The six CPMAI phases

```
I. Business        II. Data           III. Data
   Understanding ──▶  Understanding ──▶  Preparation
        ▲                                    │
        │          (iterate back anytime)    ▼
VI. Operationali- ◀── V. Model        ◀── IV. Model
    zation (∞)         Evaluation          Development
```

Every phase ends with a **Go/No-Go gate**. Phase VI never ends — monitoring, drift
management, and retraining continue for the life of the model.

## Sources

- PMI **CPMAI v7 Examination Content Outline** (March 2025) — authoritative domain/task source
- PMI blogs: *Seven Patterns of AI*, *Why Most AI Projects Fail*, *6 Stages to Run a Successful AI Project*
- NetCom Learning webinar: [*PMI-CPMAI Explained: Skills to Lead AI Projects in Modern Organizations*](https://www.youtube.com/watch?v=fmtqUZ7Ei28) (Arun Prakash Sharma)

This plugin is an independent study/practice aid. It is **not affiliated with or endorsed by
PMI**. "CPMAI" and "PMI" are trademarks of the Project Management Institute. Verify exam
details against the official PMI outline before scheduling.

## License

MIT — see [LICENSE](LICENSE).
