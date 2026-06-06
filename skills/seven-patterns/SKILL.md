---
name: seven-patterns
description: Map a business problem to the Seven Patterns of AI (Cognilytica/PMI framework) — hyperpersonalization, autonomous systems, predictive analytics, conversational/human interaction, patterns & anomalies, recognition, goal-driven systems. Use when scoping what kind of AI a use case needs, classifying AI use cases, or deriving data/algorithm/team implications from a chosen pattern. Part of CPMAI Phase I.
---

# The Seven Patterns of AI

Cognilytica's (now PMI's) thesis: virtually every AI use case is a combination of **seven
patterns**. Identifying the pattern(s) in Phase I determines the data you need, the algorithms
that fit, the team skills required, and realistic timelines. Most real solutions **combine
2–3 patterns**.

## The patterns

| # | Pattern | Essence | Typical examples | Data it demands |
|---|---|---|---|---|
| 1 | **Hyperpersonalization** | Unique, evolving profile per *individual* (not segments); experience adapts over time | Recommendations, individualized marketing/content, personalized health & finance | Rich per-user behavioral history, continuously refreshed |
| 2 | **Autonomous Systems** | Hardware or software that acts and decides with minimal human intervention | Self-driving vehicles, drones, robots, autonomous software agents | Environment/sensor data, action–outcome feedback, simulators |
| 3 | **Predictive Analytics & Decision Support** | Forecast outcomes to **augment human decisions** (not replace them) | Churn/demand/failure prediction, predictive maintenance, trend analysis | Labeled historical outcomes with relevant features over time |
| 4 | **Conversational / Human Interaction** | Natural, context-aware interaction via voice/text/image; includes generative content | Chatbots, virtual assistants, sentiment & intent analysis, translation, content generation | Dialogue/text corpora, intents, domain knowledge bases |
| 5 | **Patterns & Anomalies** | Learn what "normal" looks like; flag deviations | Fraud detection, risk analysis, equipment-anomaly & defect detection | High-volume normal data + (rare) labeled anomalies |
| 6 | **Recognition** | Identify/classify things in unstructured data (image, video, audio, text) | Image/object/facial recognition, OCR, speech recognition | Labeled unstructured media at scale |
| 7 | **Goal-Driven Systems** | Learn by trial-and-error toward an objective (reinforcement) | Game agents, route/resource optimization, automated bidding, simulation | Reward signal + safe environment/simulator to explore in |

## How to run a pattern-matching session

1. **Restate the business problem** in one sentence (outcome, not technology). If there is no
   Phase I problem statement yet, get one first (`cpmai:phase1-business-understanding`).
2. **Ask the discriminating questions:**
   - Is the output a *prediction for a human to act on* (→ 3) or an *action taken
     automatically* (→ 2)?
   - Is the unit of adaptation *each individual person* (→ 1) or the population?
   - Is the core difficulty *understanding unstructured input* (→ 6), *holding an
     interaction* (→ 4), or *spotting the unusual* (→ 5)?
   - Is there a *measurable objective to optimize through repeated trials* (→ 7)?
3. **Identify the combination.** Examples: a churn-rescue system = Predictive Analytics (3) +
   Hyperpersonalization (1) for the offers; a support chatbot = Conversational (4) +
   Recognition (6, intent) + Autonomous (2, if it resolves tickets unaided).
4. **Derive implications per chosen pattern:** data requirements (feed Phase II), algorithm
   families, build-vs-buy (patterns 4 & 6 usually start from pre-trained/foundation models;
   pattern 3 on tabular data usually favors classical ML), team skills, and the riskiest
   assumption to validate first.
5. **Output a Pattern Fit Matrix:**

```markdown
# AI Pattern Fit — <project>

Business problem: <one sentence>

| Pattern | Fit | Rationale |
|---|---|---|
| Hyperpersonalization | 🟢/🟡/⚪ | … |
| Autonomous Systems | … | … |
| Predictive Analytics | … | … |
| Conversational | … | … |
| Patterns & Anomalies | … | … |
| Recognition | … | … |
| Goal-Driven | … | … |

Primary pattern(s): … | Secondary: …
Data implications: … | Algorithm families: … | Build vs adapt vs buy: …
Riskiest assumption to validate in Phase II: …
```

## Guardrails

- If **no pattern fits**, the honest answer is that this may not be an AI problem —
  recommend the non-AI alternative. That's a valid Phase I outcome.
- Don't force pattern 7 (goal-driven/RL) onto problems solvable by 3 (prediction) — RL needs
  a safe environment to fail in and is rarely the pragmatic first choice.
- Pattern choice is about the *business need*, never about which technology is fashionable.
