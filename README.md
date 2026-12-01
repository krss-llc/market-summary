
# Market Risk Monitor

![Market Regime](https://img.shields.io/badge/Market%20Regime-Mixed-yellow)

**🟡 Mixed Signals**  
**Score:** Downturn 1/3 | Recovery 0/3  
**Last Updated:** 2026-12-01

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

**Factual Breakdown of Signal Interactions**

- SPY price (732.92) sits 0.09% below its 200-day moving average (733.6). QQQ price (658.15) sits 7.0% below its 100-day moving average (707.21). The QQQ deviation from its 100-day MA is substantially larger in magnitude than the SPY deviation from its 200-day MA.
- ARKK recorded a three-month price change of -13.97%.
- VIX level is 21.96; OVX level is 43.45 with regime coded "low."
- TNX (10-year Treasury yield) is 5.05.
- Mortgage rate is 7.21 with condition coded "Unfavorable." The mortgage rate exceeds the TNX yield by 2.16 percentage points; the "Unfavorable" condition is a discrete assessment of that rate level.
- Income spread: SP dividend yield is 1.03; 10-year yield is 4.93; spread is -3.9 percentage points; regime is coded "Bond Yield Advantage."

**Interaction Notes**

- The income spread of -3.9 percentage points means the equity dividend yield is below the 10-year Treasury yield; the absolute difference assigns a bond yield advantage.
- The negative income spread implies equity cash yield is 3.9 points below the annualized Treasury yield, altering cross-asset income comparisons.
- TNX at 5.05 and mortgage rate at 7.21 place borrowing costs above the risk-free rate; the mortgage condition "Unfavorable" reflects the rate outcome.
- Elevated VIX (21.96) coexists with an OVX regime coded "low," producing a cross-index volatility discrepancy.
- QQQ's 7.0% deviation below its 100-day MA versus SPY's 0.09% deviation below its 200-day MA indicates differing price-trend technical readings across equity indices.

**Objective Synthesis**

The current math indicates a negative equity income spread against Treasuries, a bond yield advantage, high TNX, an unfavorable mortgage condition, and mixed-equity price positioning relative to moving averages. The VIX reading is elevated while OVX is coded low; ARKK shows a three-month decline. The raw data is available in /data.

**Explicit Determination**

The income spread favors bonds. The equity dividend yield (1.03%) minus the 10-year yield (4.93%) equals -3.9 percentage points, and the regime is coded "Bond Yield Advantage."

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
