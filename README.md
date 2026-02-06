# Multi-Layer Analysis of Market Information, Predictability, and Decision-Making  
## A Study on the NIFTY 50 Index

This project presents a **three-layer analytical framework** to study financial markets
from complementary perspectives: **information flow**, **price predictability**, and
**decision-making under uncertainty**.

Rather than focusing on trading strategies or return maximization, the project emphasizes
**methodological rigor**, **strong baselines**, and **realistic interpretation of market
behavior**, particularly for a broad, liquid index such as the NIFTY 50.

---

## Project Motivation

Financial market analysis often overstates predictive power by relying on complex models
without adequate baselines or validation. This project adopts a more disciplined approach,
asking progressively deeper questions:

1. How does the market behave under different **information and sentiment conditions**?
2. How predictable are short-term **price movements** using historical data alone?
3. If predictability is limited, how can **decision-making** still be informed?

Each layer builds on the conclusions of the previous one, forming a cohesive analytical
pipeline.

---

## Project Structure
```text
NIFTY-NEWS-SENTIMENT-ANALYSIS/
│
├── decision_modeling/
│   ├── data/
│   │   └── nifty_returns.csv
│   │
│   ├── notebooks/
│   │   ├── 01_fetch_data.ipynb
│   │   ├── 02_direction_signal.ipynb
│   │   └── 03_risk_regime_signal.ipynb
│   │
│   ├── visuals/
│   │   ├── direction_baseline_comparison.png
│   │   └── risk_regime_overlay.png
│   │
│   └── README.md
│
├── forecasting/
│   ├── data/
│   │   ├── arima_predictions.csv
│   │   ├── ma5_predictions.csv
│   │   ├── naive_predictions.csv
│   │   ├── nifty_daily_clean.csv
│   │   └── nifty_daily.csv
│   │
│   ├── notebooks/
│   │   ├── 01_fetch_nifty_data.ipynb
│   │   ├── 02_validate_nifty_data.ipynb
│   │   ├── 03_define_forecasting_target.ipynb
│   │   ├── 04_baseline_models.ipynb
│   │   ├── 05_classical_time_series_models.ipynb
│   │   └── 06_evaluation_and_comparison.ipynb
│   │
│   ├── visuals/
│   │   ├── acf_plot.png
│   │   ├── differenced_series.png
│   │   ├── forecast_vs_actual.png
│   │   ├── model_error_mae.png
│   │   ├── model_error_rmse.png
│   │   └── pacf_plot.png
│   │
│   └── README.md
│
├── sentiment/
│   ├── data/
│   │   ├── clean_news.csv
│   │   ├── market_reaction_summary.csv
│   │   ├── news_sentiment_daily.csv
│   │   └── raw_news.csv
│   │
│   ├── notebooks/
│   │   ├── 01_fetch_news_data.ipynb
│   │   ├── 02_data_cleaning_and_text_prep.ipynb
│   │   ├── 03_sentiment_analysis.ipynb
│   │   └── 04_market_reaction_analysis.ipynb
│   │
│   ├── visuals/
│   │   ├── nifty_market_reaction.png
│   │   ├── sentiment_breakdown.png
│   │   └── sentiment_distribution.png
│   │
│   └── README.md
│
├── .env
├── .gitignore
└── README.md

Each layer is **self-contained**, reproducible, and interpretable on its own.
```
---

## Layer 1 — Financial News Sentiment & Market Uncertainty

### Focus
Understanding how **financial news sentiment and information density** relate to short-term
market behavior.

### Key Ideas
- News sentiment is often neutral rather than extreme
- Market reactions frequently reflect **information absorption**, not emotional shocks
- High news volume with neutral tone can still correspond to uncertainty

### Outcome
Layer 1 establishes that market behavior cannot be understood solely through sentiment
polarity and motivates deeper analysis into price dynamics.

➡ See `sentiment/README.md` for details.

---

## Layer 2 — Time Series Forecasting & Predictability Limits

### Focus
Evaluating whether **historical price data alone** can support short-term forecasting of
the NIFTY 50 index.

### Key Ideas
- Strong baselines (naive persistence) are difficult to outperform
- Classical models such as ARIMA often confirm, rather than beat, persistence
- Proper time-aware evaluation is critical to avoid misleading results

### Outcome
Layer 2 demonstrates that short-horizon index-level price predictability is inherently
limited, reinforcing efficient-market behavior.

➡ See `forecasting/README.md` for details.

---

## Layer 3 — Decision Modeling Under Market Uncertainty

### Focus
Shifting from prediction to **decision-oriented signals** when predictability is weak.

### Key Ideas
- Directional prediction performs near chance levels
- Persistence remains a strong heuristic
- Risk regimes based on volatility provide interpretable context for decisions

### Outcome
Layer 3 shows that even when forecasting power is limited, **risk-aware frameworks**
can still support informed decision-making.

➡ See `decision_modeling/README.md` for details.

---

## Cross-Layer Insights

Across all three layers, consistent themes emerge:

- Financial markets absorb information efficiently
- Strong baselines are essential for honest evaluation
- Complexity does not guarantee insight
- Decision-support signals can be valuable even without prediction

The project demonstrates that **realistic market analysis prioritizes understanding and
context over accuracy claims**.

---

## Methodological Principles

- Time-aware data splits (no shuffling)
- Explicit baseline comparisons
- Avoidance of data leakage
- Conservative interpretation of results
- Reproducibility through fixed datasets

These principles guide every layer of the project.

---

## Tools & Technologies

- Python  
- pandas, numpy  
- matplotlib  
- scikit-learn  
- statsmodels  
- NLTK (VADER sentiment analysis)  
- NewsAPI  
- Yahoo Finance (historical market data)  

---

## Intended Audience

This project is designed for:
- Data science and analytics practitioners
- Finance and quantitative research learners
- Interview and portfolio review contexts
- Anyone interested in **honest market modeling**

No prior trading knowledge is assumed.

---

## Final Note

This project does not claim to predict markets or generate trading profits.  
Instead, it demonstrates how **disciplined analytical thinking** can uncover meaningful
structure, limitations, and decision-relevant insights in financial data.

---
