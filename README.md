
# Market Risk Monitor

![Market Regime](https://img.shields.io/badge/Market%20Regime-Downturn-red)

**🔴 Downturn Risk**  
**Score:** Downturn 2/3 | Recovery 0/3  
**Last Updated:** 2026-11-30

---

⚠️ **Disclaimer**

This is an automated market signal summary for informational purposes only.
It is not financial advice.

A note from the author:
There are hundreds of resources on the Internet in addition to learning resources available through your investment platform.
For example, [this one by Ramit Sethi](https://youtu.be/FF5-FbhaAyc?si=52cXbGUBFqxifu7Q), or [this one by Jaspreet Singh](https://youtu.be/qdqLIjszqy4?si=-R0Sa7C_Q0bCHY08), or [this one by Erin Moriarity](https://youtu.be/FYMfX3Aljow?si=MPQ7nICG0nA1U6vh), or articles like [this one by Fidelity](https://www.fidelity.com/learning-center/smart-money/roth-ira-taxes).
Seek out the information you need for your future self!

---

## AI Risk Commentary

- **SPY vs MA200:** 728.32 − 733.34 = −5.02 points; SPY is 0.68% below its 200-day moving average.
- **QQQ vs MA100:** 650.99 − 707.86 = −56.87 points; QQQ is 8.03% below its 100-day moving average.
- **ARKK 3-month change:** −18.78%; this is a price-change measure, distinct from annualized yield baselines.
- **VIX / OVX:** VIX = 23.81; OVX = 45.86; OVX − VIX = 22.05 points. OVX is labeled “low” in the provided regime field.
- **TNX / 10Y yield:** TNX = 4.92%; ten-year yield = 4.94%; difference = 0.02 percentage points.
- **Mortgage rate and condition:** mortgage rate = 7.21%, condition = “Unfavorable.” The mortgage rate is 2.27 percentage points above the 10Y yield and 2.29 points above TNX.
- **Income spread (SP dividend yield vs 10Y):** SP dividend yield = 1.03%; 10Y yield = 4.94%; spread = 1.03 − 4.94 = −3.91 percentage points. Regime = “Bond Yield Advantage.” The income spread favors bonds on a yield basis: the 10Y yield exceeds the SP dividend yield by 3.91 percentage points.
- **Price/volatility vs yield baselines:** SPY, QQQ, ARKK, VIX, and OVX are price or volatility measures; TNX, mortgage rate, and the dividend/10Y spread are annualized rate/yield measures.
- **Synthesis:** Equity price measures are below their stated moving averages, while VIX is 23.81 and OVX is 45.86. The 10Y yield at 4.94% exceeds the SP dividend yield at 1.03% by 3.91 percentage points, so the income spread favors bonds. Mortgage rate is 7.21% with condition “Unfavorable.” Raw data is available in /data.

---

## Charts

### SPY Trend
![SPY](charts/spy.png)

### QQQ Trend
![QQQ](charts/qqq.png)

### ARKK Drawdown
![ARKK](charts/arkk.png)

### VIX
![VIX](charts/vix.png)

### MOVE
![MOVE](charts/move.png)

### 10Y Yield
![TNX](charts/tnx.png)

### Oil Volatility
![OVX](charts/ovx.png)

### Mortgage Conditions
![Mortgage](charts/mortgage.png)

### SPY Trailing Dividend Yield (proxy)
![Income Spread](charts/income_spread.png)

---

[View raw data](data/market_snapshot.json)

---

## RSS Feed

https://raw.githubusercontent.com/krss-llc/market-summary/refs/heads/main/docs/feed.xml

---

## Data

- Signals: [data/signals.json](data/signals.json)  
- History: [data/history.json](data/history.json)
