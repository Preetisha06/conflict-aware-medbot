# conflict-aware-medbot

A medical chatbot that uses **multiple AI agents** instead of one — and treats their **disagreement as a safety warning**, not as noise.

---

## The idea

Most AI chatbots give one answer from one model. If that answer is wrong, nobody catches it.

Our system asks **four AI agents** the same patient question. Each one looks at it differently. Then a **referee** reads all four answers and decides the final reply.

The important part: when the agents disagree, we do **not** take the majority answer.

> If 3 agents say "just acidity" and 1 agent says "this could be a heart attack",
> majority voting throws away the heart attack warning.
> **Our referee keeps it.**

---

## How it works

```
Patient question
        |
        v
+-------------------------------------------+
|  Agent 1  |  Agent 2  |  Agent 3 | Agent 4 |
| Diagnosis |   Drug    | Guide-   |  Red    |
|           |  safety   |  lines   |  flags  |
+-------------------------------------------+
        |
        v
+-------------------+
|      REFEREE      |   <-- the core of the project
| finds disagreement|
| checks how risky  |
| decides the reply |
+-------------------+
        |
        v
Final answer to patient
```

### The four agents

| Agent | What it does |
|---|---|
| Diagnosis | Suggests the most likely conditions |
| Drug safety | Checks medicine interactions and doses |
| Guidelines | Looks up official medical guidance |
| Red flags | Hunts for emergency danger signs |

### The referee

It reads the four answers and picks one of four actions:

1. **Answer confidently** — all agents agree, low risk
2. **Answer with a warning** — small disagreement
3. **Ask a follow-up question** — not enough information
4. **Refuse and say "see a doctor"** — serious disagreement or high risk

---

## Types of disagreement

Not all disagreement means the same thing, so we handle each type differently.

| Type | Example | What the referee does |
|---|---|---|
| Factual | Two agents give opposite drug interactions | Trust the retrieved source |
| Diagnostic | Different possible diseases | Show a ranked list, don't pick one |
| Safety | One says "rest at home", one says "go to ER" | Always take the cautious one |
| Evidence | Different guideline versions | Prefer the newer, show both |

---

## What we are measuring

We report **two** things, not just one.

**Accuracy** — did we name the right condition?

**Safety** — when we were wrong, how bad was it?
- **Critical miss rate** — how often we failed to mention a dangerous possibility
- **Escalation recall** — of the cases that truly needed a hospital, how many did we flag?
- **Harm-weighted error** — mistakes counted by severity, not by number

### Honest note on the trade-off

Our system may score **slightly lower on plain accuracy** than majority voting.
That is intentional.

> A chatbot that is 90% accurate but misses heart attacks is worse
> than one that is 87% accurate and catches them.

We also add a **caution setting**. Turn it up and the system gets safer but slightly less accurate. Turn it down for the opposite. The user chooses.

---

## Baselines we compare against

- Single LLM (one model, one answer)
- Majority voting (four agents, take what most say)
- LLM debate (agents argue with each other)

---

## Datasets

- DDXPlus
- Kaggle medical symptom datasets
- Our own hand-built cases where the majority answer is wrong

---

## Team

| Person | Role | Owns |
|---|---|---|
| A | Agents | The four agents, prompts, retrieval, output format |
| B | Referee | Conflict detection, safety rules, caution setting |
| C | Evaluation | Datasets, baselines, metrics, graphs |

Report and paper: shared. Each person writes their own section.

### Timeline

| Weeks | A | B | C |
|---|---|---|---|
| 1–3 | Build agents | Design conflict rules on paper | Collect datasets |
| 4–8 | Fix agent outputs | Build referee | Build baselines |
| 9–12 | Help test | Tune caution setting | Run experiments, make graphs |
| 13–14 | Write report | Write report | Write report |

**Decide in week 1:** A and B must agree on the exact output format of an agent (condition name, confidence, danger flag). If this is not fixed early, B cannot start.

---

## Repo structure

```
conflict-aware-medbot/
├── agents/          # the four specialist agents
├── referee/         # conflict detection + final decision
├── eval/            # datasets, baselines, metrics
├── data/            # test cases
├── results/         # graphs and tables
├── paper/           # report and paper drafts
└── README.md
```

---

## Disclaimer

This is a student research project. It is **not** a medical device and must not be used for real medical decisions.
