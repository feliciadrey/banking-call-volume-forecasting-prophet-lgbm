# Multi-Site Banking Contact Center Demand Forecasting
### *Operationalizing Rolling H+14 Workforce Planning via Hybrid Prophet–LightGBM*

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Prophet](https://img.shields.io/badge/Prophet-Forecasting-1f77b4)
![LightGBM](https://img.shields.io/badge/LightGBM-Gradient%20Boosting-9ACD32)

> **Confidentiality & Data Disclaimer:**  
> *Operational figures, site identifiers, and proprietary banking attributes are censored to comply with banking confidentiality policies and data governance standards. To ensure full reproducibility while safeguarding sensitive information, the datasets and visualizations in this repository use **simulated synthetic data** engineered to mirror real-world seasonality, product volatility, and multi-site dynamics. Reported evaluation benchmarks reflect actual internship results.*

---

## 1. Business Context & The Operational Bottleneck

In retail banking contact centers, daily call volume forecasts serve as the direct input for **Erlang-C staffing calculators** to determine optimal agent headcount per shift and maintain Service Level Agreements (SLA).

### Solving the "Accuracy vs. Operational Usability" Gap
While previous forecasting iterations achieved reasonable accuracy, they could not be utilized by the **Workforce Management (WFM)** team because of three structural limitations:

| Dimension | Legacy Approach (Unusable for WFM) | Enhanced Solution (Production-Ready) |
| :--- | :--- | :--- |
| **Forecast Horizon** | **H+1 (Next-Day)** — Too late for shift planning | **Rolling H+14 to H+20** — Generated 2 weeks ahead of target shifts |
| **Operational Scope** | Single Site (`Site A1` only) | **All 5 Operational Sites** (`Site A1, A2, B1, B2, B3`) |
| **Product Granularity** | Single / Aggregated Product | **Dedicated Models by Product Line** (`Credit Card` vs. `Retail Banking`) |

---

## 2. Executive Summary & Business Impact

By redesigning the forecasting pipeline around a **two-stage Hybrid Prophet–LightGBM architecture**, the solution bridged the gap between statistical accuracy and real-world WFM scheduling constraints:

* **9.47% Average Daily MAPE** across all sites and product lines (`9.46%` on Credit Card; `9.48%` on Retail Banking).
* **36.9% Overall Error Reduction** compared to the weekday-average baseline (`-31.6%` on Credit Card; `-42.1%` on Retail Banking).
* **~62 Agents/Day Saved** in estimated staffing optimization by minimizing over-staffing while preserving SLA responsiveness.
* **High Daily Stability:** Over **90.1% (Credit Card)** and **92.3% (Retail Banking)** of evaluated days stayed within `<20%` error tolerance across a full quarterly evaluation window.

---

## 3. Model Benchmarking & Evaluation Results

Four forecasting methodologies were benchmarked across a 3-month quarterly evaluation period (`Month 1 – Month 3`) using **Daily Mean Absolute Percentage Error (MAPE)** on a rolling `H+14 to H+20` horizon:

### A. Credit Card Services (`CC`)
Characterized by structured weekly cycles and predictable billing/payroll patterns.

| Forecasting Method | Month 1 MAPE | Month 2 MAPE | Month 3 MAPE | **Quarterly Avg Daily MAPE** | **Error Reduction vs. Baseline** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Baseline (Weekday Avg) | 16.58% | 13.09% | 11.81% | **13.83%** | — |
| LSTM | 28.73% | 24.37% | 36.66% | **29.92%** | +116.3% *(Degraded)* |
| Meta Prophet | 11.32% | 9.28% | 13.61% | **11.40%** | -17.6% |
| **Hybrid Prophet + LightGBM** | **9.46%** | **7.48%** | **7.34% – 7.44%** | **9.46%** | **-31.6% (Best)** |

* **Daily Error Distribution:** **90.1%** of days achieved `<20%` error; only **2.2%** of days exceeded `≥30%` error during sudden anomalous spikes.

### B. Retail Banking Services (`RBK`)
Characterized by higher day-to-day volatility and sharper operational surges.

| Forecasting Method | Month 1 MAPE | Month 2 MAPE | Month 3 MAPE | **Quarterly Avg Daily MAPE** | **Error Reduction vs. Baseline** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Baseline (Weekday Avg) | 15.68% | 16.72% | 16.65% | **16.36%** | — |
| LSTM | 24.42% | 29.75% | 26.79% | **26.99%** | +65.0% *(Degraded)* |
| Meta Prophet | 10.52% | 8.87% | 11.97% | **10.45%** | -36.1% |
| **Hybrid Prophet + LightGBM** | **9.48%** | **8.43%** | **8.03% – 8.44%** | **9.48%** | **-42.1% (Best)** |

* **Daily Error Distribution:** **92.3%** of days achieved `<20%` error; only **3.3%** of days exceeded `≥30%` error despite higher baseline volatility.

---

## 4. Hybrid Architecture & Rolling H+14 Workflow

```text
┌────────────────────────────────────────────────────────────────────┐
│  Cut-Off Date (Week T): Historical Call Logs + Calendar Features   │
└─────────────────────────────────┬──────────────────────────────────┘
                                  │
                                  ▼
┌────────────────────────────────────────────────────────────────────┐
│  Stage 1: Meta Prophet (Trend & Seasonality Decomposition)         │
│  • Captures multi-year trends, day-of-week cycles & holidays       │
└─────────────────────────────────┬──────────────────────────────────┘
                                  │  Extract Residuals (Actual - Prophet)
                                  ▼
┌────────────────────────────────────────────────────────────────────┐
│  Stage 2: LightGBM (Non-Linear Residual & Spike Learning)          │
│  • Models payday surges, post-holiday backlogs & lag interactions  │
│  • Trained separately for Credit Card (CC) & Retail Banking (RBK)  │
└─────────────────────────────────┬──────────────────────────────────┘
                                  │
                                  ▼
┌────────────────────────────────────────────────────────────────────┐
│  Target Output (H+14 to H+20): Multi-Site Daily Call Forecast      │
│  ──► Fed into Erlang-C Calculator ──► WFM Agent Shift Schedule     │
└────────────────────────────────────────────────────────────────────┘
```

### Why Separate Models for Credit Card vs. Retail Banking?
* **Credit Card (`CC`):** Driven heavily by monthly billing cycles and recurring weekday distributions; the hybrid model excels at locking onto weekly patterns and quickly recalibrating after isolated spikes.
* **Retail Banking (`RBK`):** Experiences wider daily variance due to general account inquiries, digital banking updates, and payroll transfers; decoupling this model prevents high banking variance from distorting Credit Card staffing estimates.

