# Kodex — NBU OpenData Bank Dashboard (Python)

This project provides a clean, modular Python implementation to:
- browse NBU OpenData datasets (catalog),
- select a bank via a chosen "bank dimension",
- build a bank profile dashboard (KPI cards, dynamics, structure, peer comparison),
- export results to Excel.

## Why it's "Excel-like"
The data flow is: **API → tidy fact table → KPI tables → charts**.
Just like Power Query + Data Model + PivotCharts, but in Python.

## Data source
NBU OpenData REST API (GET requests, JSON responses).

## Quick start

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/Mac:
source .venv/bin/activate

pip install -r requirements.txt
streamlit run app/streamlit_app.py
```

## Configuration

Open `config/config.yaml` and set:
- `apikod_bs` : dataset mnemonic for bank statements (find it in the Catalog tab)
- `bank_dimension_kod` : which dimension corresponds to banks (pick from dataset dimensions)

If you don't know them, start the app → **Catalog** tab → search by keywords and inspect dimensions.

## Exports
The app can export:
- KPI snapshot table
- time series table
- peer comparison table
to `exports/`.

