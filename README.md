# Evaluating Shot Selection, Rebounding, and Game Pace as Predictors of NBA Offensive Efficiency (2004–2025)

**Authors:** Ishana Bhandari & Tegan Danaher  
**Date:** December 2026

## Overview
An empirical replication and diagnostic evaluation of league-wide NBA Offensive Rating (`ORtg`) across 21 regular seasons (`2004–05` through `2024–25`). This project reproduces the multiple linear regression model from **Cui et al. (2026)**, runs formal OLS diagnostic checks (multicollinearity, autocorrelation, heteroscedasticity, normality, and influential seasons), and proposes a non-nested, era-adjusted specification accounting for the NBA's **2018–19 14-second offensive rebound shot-clock rule change**.

---

## Dataset
* **File:** `Ishana_Tegan_data.csv`
* **Source:** Supporting Information (S1 Data) from Cui et al. (2026)
* **Scope:** $n = 21$ complete NBA regular-season league aggregates (`Year` = 2005 to 2025)

| Variable | Role | Description | Mean (SD) |
| :--- | :--- | :--- | :--- |
| `ORtg` | Response | League-average Offensive Rating (points per 100 possessions) | 108.842 (3.253) |
| `ThreePAr` | Predictor | Three-point attempt rate (`3PA / FGA`) | 0.294 (0.079) |
| `ORB_pct` | Predictor | Offensive rebounding percentage | 25.080 (1.918) |
| `Pace` | Predictor (Published) | Estimated possessions per 48 minutes | 95.101 (3.438) |
| `Post2018` | Predictor (Alternative) | Era indicator (`1` if `Year >= 2019`, `0` otherwise) | — |

---

## Methodology & Models

1. **Published Model (Cui et al., 2026):**
   $$\text{ORtg}_t = \beta_0 + \beta_1(\text{ThreePAr}_t) + \beta_2(\text{ORB\_pct}_t) + \beta_3(\text{Pace}_t) + \epsilon_t$$
2. **Alternative Era-Adjusted Model:**
   $$\text{ORtg}_t = \gamma_0 + \gamma_1(\text{ThreePAr}_t) + \gamma_2(\text{ORB\_pct}_t) + \gamma_3(\text{Post2018}_t) + u_t$$

---

## Key Findings

* **Exact Replication & Data Ordering Discovery:** All parameter estimates, standard errors, $R^2$ (`0.859`), and VIFs reproduce Cui et al. (2026) to three decimal places. Sorting the raw dataset chronologically (2005–2025 rather than reverse chronological order) updates the Durbin-Watson statistic from `1.058` to `1.366` ($p = 0.020$).
* **Diagnostic Trade-Offs:** While linearity, homoscedasticity (Breusch-Pagan $p = 0.481$), and residual normality (Shapiro-Wilk $p = 0.201$) hold, the published model exhibits severe multicollinearity between `ThreePAr` and `Pace` ($r = 0.964$, $\text{Pace VIF} = 24.86$) and positive serial correlation across seasons.
* **Alternative Model Performance:** Replacing `Pace` with `Post2018` improves Adjusted $R^2$ (`0.8404` vs. `0.8341`), lowers in-sample RMSE (`1.1694` vs. `1.1923`), reduces peak VIF (`13.000` vs. `24.860`), and lowers endpoint influence on the 2024–25 season (Cook's $D$ drops from `0.3655` to `0.2586`).
* **Basketball Takeaway:** Perimeter shot selection (`ThreePAr`, $p = 0.008$) and second-chance rebounding (`ORB_pct`, $p = 0.048$) remain the primary statistically significant drivers of league offensive efficiency, even after controlling for the post-2018 shot-clock regime.

---

## Repository Structure

```text
├── Ishana_Tegan_data.csv       # 21-season NBA league-average dataset (2004–05 to 2024–25)
├── Ishana_Tegan_Project.pdf    # Full statistical report, tables, and diagnostic plots
├── analysis.R                  # R script for replication, diagnostics, and alternative modeling
└── README.md                   # Project overview and summary of results

