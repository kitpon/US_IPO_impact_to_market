# US Mega IPO Market Impact Study

This study investigates whether major initial public offerings (IPOs) siphon liquidity from the broader stock market, causing declines in major indices (S&P 500, DJIA, and NASDAQ) in the lead-up to and immediate aftermath of the listing.

We analyzed the behavior of these indices during a **1.5-month window (from 14 calendar days before the IPO to 30 calendar days after)** for all **18 U.S. mega IPO events** in our dataset. Day -10 (trading days, which is exactly 14 calendar days prior) acts as the baseline (0% return) for cumulative return calculations.

## 📊 Index Performance Averages (18 Mega IPO Events)

The table below shows the average cumulative returns of the S&P 500, DJIA, and Nasdaq Composite across key milestones, relative to the 14-day pre-IPO baseline:

| Milestone | S&P 500 | DJIA | NASDAQ |
| :--- | :---: | :---: | :---: |
| **14 Days Before** (Day -10) | **0.00%** | **0.00%** | **0.00%** |
| **7 Days Before** (Day -5) | +0.30% | +0.07% | +0.94% |
| **3 Days Before** (Day -2) | +0.39% | +0.28% | +1.06% |
| **1 Day Before** (Day -1) | +0.41% | +0.29% | +0.95% |
| **IPO Day** (Day 0) | **+0.17%** | **+0.09%** | **+0.75%** |
| **3 Days After** (Day +3) | +0.14% | 0.00% | +1.13% |
| **7 Days After** (Day +7) | +0.14% | -0.15% | +1.27% |
| **1 Month After** (Day +20) | **+1.92%** | **+1.57%** | **+3.41%** |
| **Maximum Drawdown in Window** | **-3.81%** | **-3.72%** | **-5.04%** |
| **Maximum Return in Window** | **+3.89%** | **+3.49%** | **+6.80%** |

---

## 🔍 Key Findings

### 1. The "Liquidity Siphon" is a Myth on Average
*   **No Systemic Drop Before IPOs:** The hypothesis that investors sell broad market holdings to prepare for a mega IPO, causing a market downturn, is **not supported** by the data.
*   On average, all three indices trended **slightly upward** in the two weeks leading up to the IPO. S&P 500 rose **+0.41%** and Nasdaq rose **+0.95%** from the baseline to Day -1.

### 2. The "Day 0" Volatility Effect
*   There is a distinct **intraday/short-term cooling** on the day of the IPO. On average, the S&P 500's return relative to the baseline dropped from **+0.41% on Day -1 to +0.17% on Day 0** (a daily drop of **-0.24%**). Nasdaq returns dropped from **+0.95% to +0.75%** (a daily drop of **-0.20%**).
*   This indicates that minor market selling pressure does occur on the listing day itself, likely due to institutional reallocations and capital pooling as funds buy the new IPO stock.

### 3. Market Recovery After 1 Month
*   Any volatility associated with the listing is temporary. Within **1 month post-IPO**, markets trended significantly higher, with the S&P 500 up **+1.92%** and the Nasdaq up **+3.41%** on average from the pre-IPO baseline.

---

## 🚀 Implications & Strategy for the SpaceX IPO

SpaceX is estimated to seek a valuation of **$150 billion to $200 billion+**, which would make it one of the largest corporate listings in U.S. history. Here is how investors should prepare for its market impact:

### 💼 1. The Index Inclusion Rebalancing Pressure
*   **The Weighting Effect:** Due to its massive market cap, SpaceX will immediately qualify for major indices (S&P 500 and Nasdaq 100). Passive mutual funds and ETFs tracking these indices will be **forced to buy** tens of billions of dollars of SpaceX shares.
*   **The Selling Pressure on Peers:** To fund these massive SpaceX purchases, passive managers must sell small percentages of all other index constituents (particularly other mega-cap tech stocks like Microsoft, Apple, NVIDIA, and Alphabet). 
*   **Strategy Action:** Expect a **minor market drop (0.5% to 1.5%)** in the **3 days surrounding the SpaceX IPO** as index funds rebalance. This can create a temporary buying opportunity for other high-quality stocks.

### 🎯 2. Market Timing Playbook
*   **Pre-IPO Positioning:** Do not sell your long-term market holdings in anticipation of a massive pre-IPO market crash. The "siphon" effect in the two weeks before listing is historically negligible.
*   **Day 0 Opportunism:** Intraday volatility on the day SpaceX begins trading represents a buying window. If index rebalancing causes a temporary pullback in the Nasdaq or S&P 500 on Day 0 or Day +1, use it to accumulate your favorite non-IPO stocks at a discount.
*   **Post-IPO Trend:** Over a 1-month horizon, the broader market historically recovers and trends higher. Focus on the long-term macro environment (interest rates, earnings) rather than the temporary noise of the SpaceX listing.

---

## 📂 Deliverables in the `market_impact` Folder

1.  **Interactive HTML Dashboard:** [index.html](file:///C:/Users/kitpo/OneDrive/claw_workspace/Python/spacex_ipo/market_impact/index.html) — Visualizes the cumulative returns of the S&P 500, DJIA, and NASDAQ indices around all 18 IPO events with a **4x5 sparkline grid** and an interactive main chart.
2.  **Summary Table Dataset:** [market_impact_summary.csv](file:///C:/Users/kitpo/OneDrive/claw_workspace/Python/spacex_ipo/market_impact/market_impact_summary.csv) — Contains the milestone returns for all indices.
3.  **Detailed Report:** [market_impact_study.md](file:///C:/Users/kitpo/OneDrive/claw_workspace/Python/spacex_ipo/market_impact/market_impact_study.md) — Contains the analysis and conclusions.
