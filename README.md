
# Market Risk Monitor

![Market Regime](https://img.shields.io/badge/Market%20Regime-Recovery-green)

**🟢 Recovery**  
**Score:** Downturn 0/3 | Recovery 2/3  
**Last Updated:** 2026-12-04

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

- SPY price: 739.18; MA200: 734.43. Price deviates +4.72 points (+0.64%) above the 200-day moving average.
- QQQ price: 672.16; MA100: 705.72. Price deviates -33.56 points (-4.75%) below the 100-day moving average.
- ARKK: three-month change = -13.47%. Medium-term performance deviation relative to the start of the observed horizon.
- VIX: level 18.46. Volatility index baseline reading.
- TNX: yield 5.02%. Annualized reference rate for the 10-year note.
- OVX: level 41.76; regime classified as "low". Volatility futures index level.
- Mortgage: rate 7.21%; condition explicitly labeled "Unfavorable". Rate level exceeds the TNX yield by 2.19pp.
- Income spread: sp_div_yield 1.04%; ten_year_yield 5.08%. Spread calculated as 1.04 - 5.08 = -4.04 percentage points. The negative spread mechanically indicates the 10-year treasury yield exceeds the S&P 500 dividend yield by 4.04pp. Regime labeled "Bond Yield Advantage" reflects this differential configuration.

Cross-asset mathematical synthesis:
- Price deviations from moving averages are computed independently; QQQ's deviation from its MA is substantially larger in percent terms than SPY's from its MA, indicating divergent short-term trend alignment.
- The mortgage rate of 7.21% operates on a different contractual horizon than the TNX annualized yield of 5.02%, with the mortgage rate positioned above the treasury baseline.
- The income spread of -4.04pp is a static differential between the annualized equity dividend yield and the 10-year treasury yield. The spread value and its "Bond Yield Advantage" regime label are descriptive of the provided data points' mathematical relationship, not an advisory outcome.
- Time horizon distinction: Moving average deviations and ARKK's three-month change reflect short-to-medium-term price dynamics. Yields (TNX, mortgage rate, income spread components) are annualized baselines. VIX and OVX levels represent distinct volatility expectation metrics separate from price level trends.

Raw data is available in /data.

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
