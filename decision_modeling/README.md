# Layer 3 — Decision Modeling Under Market Uncertainty (NIFTY 50)

This layer shifts focus from price prediction to **decision-oriented market signals**,
examining how directional bias and risk regimes can be identified when short-term price
predictability is limited.

Rather than forecasting exact outcomes, the objective is to understand **how market
participants might adapt decisions under uncertainty**, using simple, interpretable
signals derived from historical prices.

---

## Problem Statement

Financial markets often exhibit weak short-term predictability, particularly at the
index level. However, the absence of strong predictive power does not imply the absence
of useful information.

This analysis addresses the questions:

> *Can short-term market direction be predicted better than chance?*  
> *Can periods of elevated uncertainty be identified to support risk-aware decisions?*

The emphasis is on **decision support**, not return maximization or trading strategies.

---

## Data Sources

### Market Data
- **Source**: Cleaned dataset derived from Layer 2  
- **Instrument**: NIFTY 50 Index (`^NSEI`)  
- **Frequency**: Daily prices  
- **Derived Fields**:
  - Daily returns
  - Direction labels (up / down)
  - Rolling volatility measures  

All analysis is based on a **fixed, locally generated dataset** to ensure reproducibility
and consistency across layers.

---

## Methodology

### 1. Data Transformation
- Converted daily prices into percentage returns
- Removed initial missing values due to differencing
- Preserved chronological order for all subsequent analysis

---

### 2. Directional Signal Modeling
- Reformulated forecasting as a **binary classification problem** (up vs down)
- Constructed a direction label based on daily returns
- Evaluated multiple baselines:
  - Random guessing
  - Always-up strategy
  - Persistence (tomorrow equals today)
- Tested a simple logistic regression model using lagged returns

The goal was to assess whether any method meaningfully improves upon naive heuristics.

---

### 3. Risk Regime Identification
- Computed rolling volatility as a proxy for market uncertainty
- Defined **low-, medium-, and high-risk regimes** using volatility quantiles
- Assigned each trading day to a risk regime without using future information

This approach focuses on **descriptive risk classification**, not prediction.

---

## Key Results

### Directional Modeling
- Directional accuracy hovered near 50–55% across all methods
- Persistence proved to be the strongest baseline
- Logistic regression did not outperform simple heuristics

These results indicate **limited short-term directional predictability** at the
index level.

---

### Risk Regime Analysis
- Rolling volatility naturally segmented the market into distinct regimes
- High-risk periods aligned with increased price variability
- Low-risk periods reflected more stable market conditions

Risk regimes provided **interpretable context** even when directional prediction was weak.

---

## Interpretation

The findings suggest that:

- Short-term market direction is difficult to predict beyond naive baselines
- Simple heuristics often capture most available signal
- Risk-aware decision frameworks can still be informative without forecasting returns

This supports a shift from **prediction-centric modeling** toward **uncertainty-aware
decision support**.

---

## Assumptions

- Daily returns adequately summarize short-term market behavior
- Directional labels capture meaningful movement for decision framing
- Rolling volatility serves as a reasonable proxy for market uncertainty
- Analysis reflects realistic information availability at decision time

---

## Limitations

- Analysis is limited to daily frequency data
- No exogenous, macroeconomic, or sentiment variables included
- Risk regimes are descriptive, not predictive
- Results apply to index-level behavior and may not generalize to individual assets

---

## Key Takeaways

- Strong baselines are difficult to outperform in financial markets
- Directional prediction offers limited advantage at short horizons
- Risk regime identification provides valuable decision context
- Effective market analysis does not require precise price forecasts

---

## Tools & Technologies

- Python  
- pandas, numpy  
- matplotlib  
- scikit-learn (logistic regression, evaluation metrics)  

---
