# EV smart charging when drivers misjudge departure times

> **Decision:** _to be filled in when the analysis is done._ Correcting for drivers' departure bias cuts peak demand by X kW and raises the share of requested energy delivered from A% to B%, worth $Y a month in demand charges.

**Status:** set up 2026-11-27; analysis not started.

**The question:** How much does drivers' misjudgement of departure times hurt smart charging, and can correcting for it recover the loss?

## The problem
Workplace charging sites share a limited power supply, so a smart scheduler decides which car charges when. It depends on drivers telling the app when they'll leave and how much energy they need, and people are bad at predicting that (planning fallacy, optimism bias). Caltech ACN-Data records both what drivers declared and what actually happened. Forecasting on this dataset is already published; treating human estimation error as an input to an optimisation model is not.

## Approach
1. Pull charging sessions from the ACN-Data API (Caltech, JPL, office site).
2. Measure the bias: declared vs actual departure time and energy, by driver, time of day and day of week.
3. Compare three schedulers under the site power limit: uncontrolled, earliest-deadline-first, and a linear programme.
4. Run each on declared departures, then on actual ones: the gap is the cost of misjudgement.
5. Add a bias correction and measure how much performance comes back.

## Repo layout
| Folder | Contents |
|---|---|
| `data/` | Raw data (not committed) and processed files |
| `notebooks/` | Numbered analysis notebooks |
| `src/` | Reusable scripts |
| `app/` | Streamlit dashboard |
| `reports/` | Decision memo and charts |
| `notes/` | Learning log, SQL log, setup guide, project map |

## Data
See [DATA_REGISTER.md](DATA_REGISTER.md). Raw data is not re-hosted here.

## How AI was used
See [AI_USE.md](AI_USE.md).

## Reproduce
```bash
git clone https://github.com/abd2467/ev-smart-charging.git
cd ev-smart-charging
python3 -m venv .venv
# Mac/Linux: source .venv/bin/activate    Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
