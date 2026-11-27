# Industrial Shipment Anomaly Detection

Detecting anomalies in industrial shipment data.

**Status: in progress.** The project structure is set up; data, analysis and models are coming next.

## Project structure

```
data/
  raw/          original data, never edited
  processed/    cleaned data used for modeling
notebooks/      exploration and experiments
src/            reusable code
reports/        findings and figures
tests/          tests for the code in src/
requirements.txt
```

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Plan

- [ ] Choose and document the data source
- [ ] Explore and clean the data
- [ ] Build a first baseline for detecting anomalies
- [ ] Describe how the results are evaluated
- [ ] Write up findings in `reports/`