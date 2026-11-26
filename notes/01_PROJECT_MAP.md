# Project map

## The question
How much does drivers' misjudgement of departure times hurt smart charging, and can correcting for it recover the loss?

## How the pieces connect

```mermaid
flowchart LR
    A[ACN-Data API<br/>sessions] --> B[Declared vs actual<br/>bias analysis]
    A --> C[Schedulers<br/>uncontrolled, EDF, LP]
    B --> D[Run on declared<br/>vs actual departures]
    C --> D
    D --> E[Bias correction<br/>recovered performance]
    E --> F[Dashboard + memo]
```

## Folder map

```
ev-smart-charging/
├── README.md              Decision and headline at the top (last day)
├── AGENTS.md, CLAUDE.md   Rules for the coding agent
├── DATA_REGISTER.md       Add download dates on day 1
├── AI_USE.md              Log AI use every day
├── requirements.txt       Pin versions on day 1
├── data/raw/              Downloaded source files (never committed)
├── data/processed/        Cleaned files and small result files
├── notebooks/
│   ├── 01_pull_sessions.ipynb
│   ├── 02_declaration_bias.ipynb
│   ├── 03_schedulers.ipynb
│   ├── 04_bias_correction.ipynb
├── src/                   Reusable scripts
├── app/                   Streamlit dashboard
├── reports/               Two-page decision memo, charts
└── notes/                 Learning log, SQL log, this map
```

## Plan (2 days in the master plan)

| Day | Question answered | Output |
|---|---|---|
| 1 | How wrong are drivers about when they'll leave? | Sessions pulled and checked; bias measured; uncontrolled and EDF baselines |
| 2 | What does that bias cost, and can a correction recover it? | LP scheduler, declared vs actual comparison, bias correction, dashboard, memo |

## The working loop for every step
Concept (Claude explains) → Spec (I write the agent prompt, Claude reviews) → Generate (agent codes on a branch) → Verify (I check numbers) → Review (pull request; CodeRabbit comments; I decide which to act on) → Explain back → Document → Merge.
