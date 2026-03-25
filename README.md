# 50MWp-storageMODEL — Techno-Economic Analysis & Price Forecasting for Grid-Scale Battery Storage

> **MSc Renewable Energy · Cranfield University**  
> Electricity price forecasting and profitability analysis for a 50MWp / 100MWh grid-connected BESS asset

---

## Overview

This project models the financial performance of a **50MW / 100MWh grid-scale battery storage system** operating in the UK electricity market. It combines electricity price forecasting with revenue stack modelling to generate profitability insights that inform investment decisions for storage asset developers.

The analysis addresses a real challenge in energy storage finance: BESS assets earn revenue across multiple stacked markets simultaneously, and the relative value of each stream is shifting rapidly as the grid decarbonises. A model that only looks at wholesale arbitrage will significantly undervalue — or overvalue — a storage asset depending on the year of analysis.

---

## What This Model Does

**1. Electricity Price Forecasting**  
Time-series analysis of UK half-hourly settlement prices from Elexon/National Grid ESO data, identifying patterns in price volatility, seasonal spread, and negative pricing events driven by high renewable generation. The `Electricity_forecast.ipynb` notebook builds and evaluates forecasting models for day-ahead price estimation.

**2. Revenue Stack Modelling**  
The 50MWp asset is modelled across its full revenue stack:
- Wholesale energy arbitrage (buy low / sell high)
- Capacity Market (CM) payments
- Ancillary services (frequency response, reserve)
- Balancing Mechanism (BM) participation

**3. Profitability & Investment Metrics**  
- Net Present Value (NPV) across a 15-year asset life
- Internal Rate of Return (IRR)
- Levelised Cost of Storage (LCOS)
- Payback period under multiple revenue scenarios
- Sensitivity analysis on key assumptions (degradation rate, market prices, capex)

---

## Key Outputs

| Metric | Base Case | Optimistic | Conservative |
|--------|-----------|------------|--------------|
| NPV (15yr) | *[your result]* | *[your result]* | *[your result]* |
| IRR | *[your result]* | *[your result]* | *[your result]* |
| Payback Period | *[your result]* yrs | *[your result]* yrs | *[your result]* yrs |
| LCOS | *[your result]* £/MWh | *[your result]* £/MWh | *[your result]* £/MWh |

> 📝 *Update this table with your actual results from the notebook*

---

## Data Sources

- **Elexon BMRS API** — UK half-hourly settlement prices and imbalance data
- **National Grid ESO** — Ancillary service tender results and dynamic service prices
- **BEIS / DESNZ** — Capacity Market auction clearing prices
- **NREL ATB** — Battery cost assumptions (CAPEX trajectories)

---

## Notebook Structure

```
50MWp-storageMODEL/
└── Electricity_forecast.ipynb   # Price forecasting + full techno-economic model
```

The notebook is structured in four sections:
1. **Data Loading & Cleaning** — import and pre-process UK market price data
2. **Price Forecasting** — time-series models for day-ahead price prediction
3. **Revenue Modelling** — dispatch simulation across stacked revenue streams
4. **Financial Analysis** — NPV, IRR, LCOS, payback and sensitivity outputs

---

## Installation & Usage

```bash
git clone https://github.com/lawal-sbh/50MWp-storageMODEL.git
cd 50MWp-storageMODEL
pip install jupyter pandas numpy matplotlib scipy
jupyter notebook Electricity_forecast.ipynb
```

---

## Why This Matters

The UK now has over 5GW of operational grid-scale battery storage, with a further 10GW+ in the planning pipeline. Investment decisions for these assets depend entirely on the quality of revenue forecasting and financial modelling. This project develops the analytical toolkit needed to evaluate those decisions rigorously — directly applicable to roles in energy storage project finance, asset management, and grid planning.

---

## Related Work

Part of a portfolio on AI-enabled grid integration and energy storage:
- [batteryCLASS](https://github.com/lawal-sbh/batteryCLASS) — RL-based optimal dispatch for the same asset class
- [idaes-ptl-setup](https://github.com/lawal-sbh/idaes-ptl-setup) — Power-to-Liquid process modelling environment

---

**Author:** Hassan Lawal · Cranfield University · [LinkedIn](https://linkedin.com/in/hassanlawal-13943475)  
**Stack:** Python · pandas · NumPy · Matplotlib · Jupyter
