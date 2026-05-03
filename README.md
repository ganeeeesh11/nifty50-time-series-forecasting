# Nifty 50 — Financial Time Series Forecasting

Univariate time series modelling on 5 Nifty 50 equities using ARIMA and Holt-Winters Exponential Smoothing. The objective is not just point forecasting — it is characterising the distributional properties of each series, validating stationarity assumptions, diagnosing model residuals, and quantifying forecast uncertainty through confidence intervals.

**Data:** Yahoo Finance via `yfinance` | **Period:** 2022-01-01 to 2026-04-30 | **Frequency:** Daily (Business Days)

---

## Stocks Analysed

| Ticker | Company |
|---|---|
| RELIANCE.NS | Reliance Industries |
| TCS.NS | Tata Consultancy Services |
| HDFCBANK.NS | HDFC Bank |
| INFY.NS | Infosys |
| ICICIBANK.NS | ICICI Bank |

---

## Methodology

### 1. Stationarity Testing
Raw close price series are tested for unit roots using two complementary tests:

- **ADF (Augmented Dickey-Fuller):** H₀ — series has a unit root (non-stationary). Lag order selected via AIC.
- **KPSS (Kwiatkowski–Phillips–Schmidt–Shin):** H₀ — series is stationary around a deterministic trend.

Using both tests together avoids the risk of conflicting conclusions from either test alone. All 5 raw price series are confirmed non-stationary. After first-order log differencing, stationarity is achieved across all series (confirmed via ADF rejection at p < 0.05).

### 2. Distributional Analysis
Daily log returns are examined for:
- **Skewness and excess kurtosis** — returns exhibit fat tails and negative skew, inconsistent with the normality assumption
- **Shapiro-Wilk test** on a 500-observation sample per stock (H₀: data is normally distributed)
- **30-day rolling annualised volatility** — computed as σ × √252 to surface volatility clustering

### 3. Seasonal Decomposition
Multiplicative decomposition (period = 252 trading days) applied to the Reliance Industries series to separate trend, seasonal, and residual components.

### 4. ACF / PACF Diagnostics
Autocorrelation and partial autocorrelation functions plotted on log-differenced returns (lags = 40) to identify candidate ARIMA orders prior to auto-selection.

### 5. ARIMA Modelling
- **Order selection:** `pmdarima.auto_arima` with stepwise search, AIC minimisation, max p/q = 4, d determined by stationarity tests
- **Train/Test split:** 85% / 15% (no shuffling — temporal order preserved)
- **Evaluation:** MAPE and RMSE on held-out test set
- **Forecast:** 30 business days forward with 95% confidence intervals

### 6. Holt-Winters Exponential Smoothing
- **Configuration:** Additive trend, additive seasonality (period = 252), damped trend
- **Parameter estimation:** MLE optimisation (`optimized=True`)
- Smoothing parameters α (level) and β (trend) reported per stock

### 7. Residual Diagnostics
**Ljung-Box test** (lags = 10) applied to ARIMA residuals.
- H₀: Residuals are independently distributed (white noise)
- Rejection indicates remaining autocorrelation structure — model misspecification

### 8. Model Comparison
ARIMA vs Holt-Winters evaluated side-by-side on MAPE and RMSE across all 5 stocks.

---

## Results Summary

| Stock | ARIMA Order | ARIMA MAPE (%) | HW MAPE (%) | Better Model |
|---|---|---|---|---|
| Reliance Industries | auto | — | — | — |
| TCS | auto | — | — | — |
| HDFC Bank | auto | — | — | — |
| Infosys | auto | — | — | — |
| ICICI Bank | auto | — | — | — |

> Run the notebook to populate this table with live results.

---

## Project Structure

```
├── Nifty50_Time_Series_Forecasting.ipynb   # Main analysis notebook
├── README.md
└── requirements.txt
```

---

## Requirements

```
yfinance
pmdarima
statsmodels
scikit-learn
pandas
numpy
matplotlib
seaborn
scipy
```

Install all at once:
```bash
pip install -r requirements.txt
```

Or run directly in Colab — the notebook installs dependencies in the first cell.

---

## Key Statistical Findings

- Raw price series: Non-stationary under both ADF and KPSS
- Log-differenced returns: Stationary — I(1) process confirmed
- Return distributions: Leptokurtic with negative skew — normality rejected for all 5 stocks (Shapiro-Wilk, p < 0.05)
- Volatility clustering visible in 30-day rolling vol — consistent with ARCH effects
- ARIMA residuals: White noise confirmed via Ljung-Box for fitted models

---

## Limitations

- ARIMA assumes linearity — does not capture volatility clustering (GARCH would be appropriate extension)
- Seasonal period of 252 is approximate — actual trading days vary by year
- No exogenous variables incorporated (macro indicators, earnings events)
- Point forecasts at longer horizons carry wide confidence intervals — uncertainty compounds

---

## Author

**Ganesh Kamble**  
B.Sc. Statistics — Kishinchand Chellaram College, Mumbai  
[LinkedIn](https://linkedin.com/in/ganeshkamble) · [GitHub](https://github.com/ganeshkamble)
