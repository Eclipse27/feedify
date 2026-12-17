<div align="center">

# 🍲 Feedify · PeriRoute

**Get surplus food to the right NGO before it spoils, not just to the nearest one.**

This is a bridge between the excess food getting wasted and the people who sleep on an empty stomach.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ensemble%20ML-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-surplus%20model-EB5424)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-Vite%20%2B%20Tailwind-61DAFB?logo=react&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20realtime-3FCF8E?logo=supabase&logoColor=white)

<img src="periRoute/results/figures/fig03_temperature_decay_curves.png" width="760" alt="Temperature-aware perishability decay curves for different foods">

</div>

---

## The idea

Most food-redistribution apps send a donation to the **closest** NGO. That ignores the things that decide whether the food actually gets eaten:

- how fast *this* food spoils at *today's* temperature,
- whether the NGO can store it (cold chain),
- how much the NGO will actually need, and
- whether the same NGOs keep getting everything while others get nothing.

Feedify scores every candidate NGO with a **Perishability-Aware Priority Score (PAPS)** that folds all of that into one number, then routes the pickup.

## How PAPS works

For each surplus batch, every candidate NGO gets sub-scores:

| Sub-score | Formula | Meaning |
|---|---|---|
| **DS** demand | `min(1, predicted_demand / surplus_kg)` | Will they use it? (demand is ML-predicted per NGO) |
| **DistS** distance | `max(0, 1 − dist_km/50) × cold_score` | Close enough, and can they store it? |
| **CS** capacity | `min(1, capacity_kg / surplus_kg)` | Can they take all of it? |
| **TU** urgency | `1.0` if expiry < 6h, `0.5` if < 12h, else `0.2` | How close to spoiling? |
| **Fairness** | `1 − 0.20 × overserved` | Penalise NGOs that are already over-served |

```text
obj1 = 1 − waste_fraction     obj2 = DistS     obj3 = DS
PAPS = (0.40·obj1 + 0.30·obj2 + 0.30·obj3) × fairness
```

### Six building blocks

| | Contribution | What it does |
|---|---|---|
| NC1 | Temperature-aware decay | Perishability index decays exponentially (`k = 0.05`), faster in heat |
| NC2 | NGO demand prediction | Per-NGO ML model forecasts how much each NGO needs |
| NC3 | Weather-adjusted expiry risk | Sigmoid risk from heat index and hours since cooking |
| NC4 | Fairness monitoring | Tracks the Gini coefficient of food served across NGOs |
| NC5 | Multi-objective scalarization | Waste, distance and demand combined into one score |
| NC6 | Cold-chain routing | Highly perishable food (sabzi, roti, biryani, salad) only scores well at NGOs with cold storage |

## Data

| | |
|---|---|
| Donor surplus records | **30,000** (2020 – 2024) |
| Cities | **14** (Ahmedabad, Bengaluru, Chennai, Delhi, Hyderabad, Indore, Kochi, Kolkata, Lucknow, Mumbai, Nagpur, Prayagraj, Pune, Surat) |
| NGOs | **500** |
| Donor types | Temples, restaurants, corporates, college canteens, hospitals, weddings |
| NGO demand time series | 913,500 rows |

Donor surplus is **synthetic, calibrated to FAO food-loss statistics** (30% average loss). The undernourishment baseline (15%) comes from the real World Bank API.

Preprocessing: KNN imputation, IQR winsorization, temporal / lag / 7-day rolling features, one-hot encoding, MinMax scaling and a **time-based 80/20 split**.

<p align="center">
  <img src="periRoute/results/figures/fig01_surplus_by_city.png" width="49%" alt="Surplus by city">
  <img src="periRoute/results/figures/fig02_surplus_time_series.png" width="49%" alt="Surplus over time">
</p>

## Results

### Surplus prediction (how many kg will be left over?)

| Model | MAE (kg) | RMSE (kg) | R² | MAPE |
|---|---:|---:|---:|---:|
| Linear Regression | 3.26 | 4.28 | 0.821 | 14.7% |
| Random Forest | 2.94 | 3.98 | 0.844 | 12.8% |
| XGBoost | 2.93 | 3.93 | 0.848 | 12.8% |
| **Gradient Boosting** | **2.92** | **3.92** | **0.849** | **12.7%** |

<p align="center">
  <img src="periRoute/results/figures/fig05_model_comparison.png" width="62%" alt="Model comparison">
  <img src="periRoute/results/figures/fig06_actual_vs_predicted.png" width="36%" alt="Actual vs predicted surplus">
</p>

**Ablation:** removing the rolling features raises RMSE by **9.1%** and removing festival/weekend flags by **8.2%**, so those carry the most signal. Removing the perishability features barely changes surplus prediction (they matter for *allocation*, not for predicting kg).

<p align="center"><img src="periRoute/results/figures/fig07_ablation_rmse.png" width="70%" alt="Ablation study"></p>

### Allocation (200 simulated events)

| Method | Food saved (kg) | Meals | Gini ↓ |
|---|---:|---:|---:|
| **PAPS** | 3,909.6 | 9,774 | **0.600** |
| Random | 3,909.6 | 9,774 | 0.725 |
| Nearest NGO | 3,909.6 | 9,774 | 0.721 |
| Demand only | 3,909.6 | 9,774 | 0.998 |

PAPS spreads food **17.3% more evenly** than random allocation (Gini 0.725 → 0.600).

<p align="center">
  <img src="periRoute/results/figures/fig12_fairness_gini.png" width="49%" alt="Fairness Gini comparison">
  <img src="periRoute/results/figures/fig13_cold_chain_routing.png" width="49%" alt="Cold-chain routing">
</p>

NGO clustering: K-Means picks **k = 6** (best silhouette 0.360).

### Honest notes

- In this simulation **every method delivers all the food** (zero waste for all four), so the waste and food-saved numbers do not separate the methods. The real win is **fairness**.
- **2-opt route optimisation was longer than the greedy route** on average (5,400 km vs 4,786 km, −12.8%). Greedy nearest-neighbour is the better choice on this data.
- Per-NGO demand prediction is modest: mean MAE 12.6 kg, mean R² 0.36.
- The PAPS weights are stable: ±0.05 changes to each weight left waste unchanged ([`weight_sensitivity.csv`](periRoute/results/metrics/weight_sensitivity.csv)).

## Architecture

```text
 Donor app ──► FastAPI backend ──► surplus model (Gradient Boosting)
 (React)          │                       │
                  │                       ▼
                  ├──► PAPS scoring ◄── NGO demand model + cold-chain + fairness
                  │          │
                  │          ▼
                  │    route (greedy / 2-opt)
                  ▼
             Supabase (Postgres + realtime) ──► NGO / admin dashboards, live map
```

**Frontend pages:** Landing, Donor dashboard, NGO dashboard, Admin dashboard, Analytics, plus a live route-tracking map.

**Backend endpoints** (`backend/main.py`): `POST /predict-surplus`, `POST /allocate`, `GET /analytics`, `GET /ngos`, `GET /health`.

## Run it

### Research pipeline

```bash
python part1_data_and_models.py   # data, features, models  → periRoute/data, periRoute/models
python part2_analysis.py          # allocation, routing, fairness → periRoute/results
python part3_paper.py             # paper draft → periRoute/paper/paper_draft.md
```

### App

```bash
# backend (needs SUPABASE_URL and SUPABASE_ANON_KEY in the environment)
cd backend
pip install fastapi uvicorn supabase joblib numpy scikit-learn
uvicorn main:app --reload

# frontend (needs VITE_API_URL, VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY in frontend/.env)
cd frontend
npm install
npm run dev
```

The database schema is in [`periRoute/schema.sql`](periRoute/schema.sql).

## Project layout

```text
feedify/
├── part1_data_and_models.py   data generation, features, surplus + demand models
├── part2_analysis.py          PAPS allocation, baselines, routing, fairness, figures
├── part3_paper.py             writes the paper draft from the results
├── backend/                   FastAPI app + Supabase helpers + NGO seeding
├── frontend/                  React + Vite + Tailwind dashboards
└── periRoute/
    ├── api/                   standalone prediction/allocation API
    ├── data/processed/        donor surplus, NGO demand, distance matrix
    ├── models/                trained models + summaries
    ├── results/figures/       fig01 – fig14
    ├── results/metrics/       every number in this README
    └── paper/                 paper draft
```

## Team

Built by **Rajat Pandey** and **Achintya Dwivedi**.

<div align="center">

[Portfolio](https://portfolio-xi-liart-19.vercel.app) · [GitHub](https://github.com/Eclipse27)

</div>
