# Trader Performance vs Market Sentiment Analysis

## Overview

This project analyzes the relationship between market sentiment (Fear/Greed index) and trader behavior and performance using Hyperliquid trading data. The goal is to identify patterns that can help improve trading strategies and risk management.

---

## Dataset

The analysis uses two datasets:

* **Market Sentiment Data** — Daily Fear/Greed classification
* **Trader Data** — Historical trade-level data including PnL, position size, and trade direction

---

## Approach

### 1. Data Preparation

* Cleaned and formatted both datasets
* Converted timestamps to daily level
* Merged datasets on date

### 2. Feature Engineering

* Calculated metrics such as:

  * Average PnL
  * Win rate
  * Trade frequency
* Segmented traders into:

  * Winners vs Losers

### 3. Analysis

* Compared performance across sentiment regimes
* Studied behavioral patterns (trading activity, risk-taking)
* Performed segment-wise analysis

---

## Key Insights

* Losing traders incur significant losses during Greed phases due to overconfidence
* Winning traders remain consistently profitable across all sentiment conditions
* Fear periods are not necessarily unprofitable and may offer structured opportunities
* Behavioral inconsistency is a major driver of poor performance

---

## Strategy Recommendations

* Reduce risk exposure during Greed phases
* Leverage Fear periods with disciplined trading
* Focus on consistent strategy execution rather than sentiment-driven decisions

---

## How to Run

1. Clone the repository
2. Install required libraries:

   ```bash
   pip install pandas matplotlib seaborn
   ```
3. Open the notebook:

   ```bash
   analysis.ipynb
   ```
4. Run all cells

---

## Project Structure

```
.
├── analysis.ipynb
├── README.md
└── data/
```

---

## Conclusion

Market sentiment significantly impacts trader behavior, especially among underperforming traders. Incorporating sentiment as a contextual signal—while maintaining disciplined strategies—can improve overall trading performance.
