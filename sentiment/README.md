# Layer 1 — Financial News Sentiment & NIFTY 50 Market Uncertainty

This layer analyzes how clusters of financial news sentiment relate to short-term
NIFTY 50 market behavior, with a focus on **information flow, uncertainty, and market
adjustment**, rather than price prediction or causal claims.

The objective is to understand **how markets behave under mixed or neutral sentiment
regimes**, a common but underexplored condition in financial analytics.

---

## Problem Statement

Financial markets continuously process large volumes of news, much of which is
informational rather than emotionally extreme.

This analysis addresses the question:

> *How does the NIFTY 50 index behave when financial news sentiment is largely neutral,
but news volume is high?*

Rather than predicting returns, the study examines **sentiment structure**, **news
intensity**, and **short-term market adjustment**.

---

## Data Sources

### Financial News
- **Source**: NewsAPI  
- **Scope**: Indian financial and macroeconomic headlines  
- **Size**: 94 headlines  
- **Time Frame**: Single high-volume news day  
- **Snapshot Date**: 5 February 2026  

### Market Data
- **Source**: Yahoo Finance  
- **Instrument**: NIFTY 50 Index (`^NSEI`)  
- **Frequency**: Daily closing prices  

All results are based on a **fixed data snapshot** to ensure reproducibility.

---

## Methodology

### 1. Data Collection
- Retrieved real-time Indian financial news using NewsAPI
- Managed API rate limits responsibly
- Stored raw data for reproducibility

### 2. Data Cleaning & Text Preparation
- Removed duplicates and missing values
- Normalized headline text while preserving financial context
- Generated an analytics-ready dataset

### 3. Sentiment Analysis
- Applied **VADER sentiment analysis** (NLTK)
- Classified headlines into:
  - Positive
  - Neutral
  - Negative
- Analyzed sentiment distribution and dispersion
- Aggregated daily sentiment metrics

### 4. Market Reaction Analysis
- Retrieved NIFTY 50 index data around the sentiment date
- Examined short-term price movement following the news day
- Interpreted results conservatively under real-world data constraints

---

## Key Results

### Sentiment Characteristics

Out of **94 analyzed headlines**:

- **Positive**: 33  
- **Neutral**: 50  
- **Negative**: 11  

Sentiment scores are **strongly centered around 0.00**, indicating a
**low-polarization, informational news environment**. This pattern is typical of
financial journalism, which prioritizes factual reporting over emotional framing.

The limited presence of negative sentiment suggests the absence of a major adverse
news shock during the analyzed period.

---

### Market Behavior

- The NIFTY 50 index exhibited **moderate fluctuations** around the news day
- Post-news movement reflected a **measured adjustment**, not an abrupt reaction
- No evidence of sentiment-driven panic or optimism was observed

Market behavior appears consistent with **information absorption and uncertainty
management**, rather than dominance of headline sentiment polarity.

---

## Interpretation

When financial news sentiment is largely neutral and balanced, short-term market
behavior appears to be influenced more by:

1. News volume  
2. Information density  
3. Interpretive uncertainty  

rather than by clearly positive or negative sentiment shocks.

This aligns with established financial market behavior under **mixed or neutral
sentiment regimes**.

---

## Assumptions

- Headlines provide a reasonable proxy for the information available to market
  participants on the analyzed day
- Headline-level sentiment captures the dominant tone of news dissemination
- Markets require at least one trading session to absorb new information
- Absolute daily price movement is used as a proxy for short-term uncertainty
- The news cluster is treated as a single informational event

---

## Limitations

- Analysis is restricted to a **single high-volume news day**, constrained by
  NewsAPI free-tier historical access
- Results reflect **short-term market behavior only**
- Headline-based sentiment may not capture intraday dynamics or deeper investor
  expectations
- External macroeconomic or global factors are not explicitly controlled for

---

## Key Takeaways

- Financial news sentiment was **predominantly neutral**
- No evidence of sentiment-driven market shocks
- Market adjustment reflects **information processing**, not emotional reaction
- Demonstrates disciplined analytics and finance-aware interpretation

---

## Tools & Technologies

- Python  
- pandas, numpy  
- matplotlib, seaborn  
- NLTK (VADER sentiment analysis)  
- yfinance  
- NewsAPI  

---

