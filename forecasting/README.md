# Layer 2 — Time Series Forecasting & Short-Term Market Predictability (NIFTY 50)

This layer analyzes whether **historical NIFTY 50 price data alone** can support
short-term forecasting, with a focus on **temporal structure, persistence, and
predictive limits**, rather than trading performance or profit claims.

The objective is to understand **how much information past prices actually contain**
when evaluated using proper time-series methodology and strong baselines.

---

## Problem Statement

Financial time series often exhibit apparent patterns, yet many of these patterns
disappear under rigorous evaluation.

This analysis addresses the question:

> *Can short-term movements of the NIFTY 50 index be meaningfully forecast using only
historical price data?*

Rather than optimizing predictive accuracy, the study emphasizes **methodological
correctness**, **baseline comparison**, and **honest assessment of predictability**.

---

## Data Sources

### Market Data
- **Source**: Yahoo Finance  
- **Instrument**: NIFTY 50 Index (`^NSEI`)  
- **Frequency**: Daily prices  
- **Fields Used**: Open, High, Low, Close, Volume  
- **Time Frame**: Multi-year historical data extending into 2026  

All analysis is conducted on a **fixed, locally stored CSV snapshot** to ensure
reproducibility and consistency across experiments.

---

## Methodology

### 1. Data Preparation
- Chronologically ordered daily observations
- Datetime normalization and type validation
- Construction of next-day forecasting targets
- Separation of training and testing periods using time-based splits

---

### 2. Baseline Modeling
Two baseline forecasting approaches were established:

- **Naive persistence model**  
  - Next day’s price assumed equal to the previous day’s price  

- **5-day moving average model**  
  - Forecast based on short-term smoothing of recent prices  

These baselines serve as **minimum benchmarks** against which more complex models
must demonstrate value.

---

### 3. Time Series Diagnostics
- Stationarity assessed using the **Augmented Dickey–Fuller (ADF) test**
- First differencing applied to remove trend components
- **ACF and PACF** plots examined to assess autocorrelation structure

Diagnostics indicated limited exploitable linear structure after differencing.

---

### 4. Classical Time Series Modeling
- ARIMA modeling applied to the differenced series
- ARIMA(0,1,0) selected based on diagnostics and theoretical considerations
- Model evaluated using **rolling one-step-ahead forecasts** to avoid look-ahead bias

---

### 5. Model Evaluation
- Strict time-aware train–test split
- Metrics used:
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
- Predictions from all models were persisted and compared in a consolidated evaluation
  notebook

---

## Key Results

### Forecasting Performance

- The **naive persistence model** proved to be a strong benchmark, reflecting short-term
  price continuity in index data
- The **moving average model** underperformed the naive baseline, indicating that
  smoothing introduced lag detrimental to short-horizon forecasts
- The **ARIMA(0,1,0)** model, when evaluated correctly using rolling forecasts,
  produced error metrics nearly identical to the naive model

No statistically meaningful improvement over the naive baseline was observed.

---

## Interpretation

The results suggest that:

- Short-term NIFTY 50 price movements exhibit strong persistence
- After removing trend, remaining variation behaves close to random noise
- Classical linear models primarily **confirm market efficiency** rather than exploit it

This behavior is consistent with established findings in financial econometrics for
liquid, broad-market indices.

---

## Assumptions

- Daily closing prices provide a reasonable summary of market behavior
- One-step-ahead forecasting reflects realistic information availability
- Historical prices are evaluated without exogenous or forward-looking variables
- Model performance is interpreted comparatively, not in isolation

---

## Limitations

- Analysis is restricted to daily frequency data
- No macroeconomic, fundamental, or sentiment variables included
- Results apply to index-level prices and may not generalize to individual stocks
- This is an analytical study, not a deployable trading system

---

## Key Takeaways

- Strong baselines are difficult to outperform in financial time series
- Model complexity does not guarantee predictive improvement
- Proper evaluation methodology is critical to avoid misleading conclusions
- The findings reinforce efficient-market behavior at short horizons

---

## Tools & Technologies

- Python  
- pandas, numpy  
- matplotlib  
- statsmodels (ARIMA, ADF, ACF, PACF)  
- scikit-learn (evaluation metrics)  

---
