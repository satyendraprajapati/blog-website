---
title: "Excel's SKEW, KURT, and STANDARDIZE: Measuring Distribution Shape Beyond Average and Spread"
date: "2026-12-25"
tags: ["excel", "statistics", "data-analysis"]
excerpt: "AVERAGE and STDEV tell you the center and spread of a dataset, but SKEW, KURT, and STANDARDIZE tell you its shape — and shape is what breaks naive assumptions."
---

Most analysts stop at AVERAGE and STDEV when summarizing a column of numbers. That's enough to know where the data is centered and how spread out it is, but it says nothing about the *shape* of the distribution — and shape is exactly what trips up forecasts, outlier flags, and "is this normal?" assumptions. Excel has three underused functions for exactly this.

**1. `SKEW`** — measures whether a distribution leans left or right of its average. A positive result means a long tail of high values (think household income, or deal sizes in a sales pipeline); a negative result means a long tail of low values. Zero is perfectly symmetric.
```excel
=SKEW(SalesData[DealSize])
```
This matters in practice because a skewed distribution makes AVERAGE a misleading "typical" value. If `SKEW` comes back above roughly 1 (or below -1), consider reporting the median alongside — or instead of — the mean.

**2. `SKEW.P`** — the population version of SKEW, used when your range *is* the entire population rather than a sample. The distinction rarely changes the conclusion, but using the sample version (`SKEW`) on a full population — or vice versa — is a common small error that shows up in audits of "why don't these two reports match."
```excel
=SKEW.P(SalesData[DealSize])
```

**3. `KURT`** — measures how heavy a distribution's tails are compared to a normal distribution. A high positive value means more extreme outliers than you'd expect (fat tails) — common in things like transaction amounts or response times. A negative value means the data is more tightly clustered than normal, with fewer and smaller outliers.
```excel
=KURT(SupportTickets[ResolutionHours])
```
High kurtosis is a practical warning sign before you build anything that assumes a bell curve — a control chart, a z-score cutoff, or a "flag anything beyond 3 standard deviations" rule will fire far too often on fat-tailed data.

**4. `STANDARDIZE`** — converts a raw value into a z-score: how many standard deviations it sits from the mean. This is the building block behind most "how unusual is this number" checks, and it's easier to read across columns with different units than the raw values themselves.
```excel
=STANDARDIZE(B2, AVERAGE(B:B), STDEV.S(B:B))
```
A z-score beyond about ±2 is worth a second look; beyond ±3 is worth an explanation. Running this down a column with a fixed mean/stdev reference (use absolute references, `$B$1` style, so it doesn't recalculate per row) turns outlier-spotting into a single formula instead of a manual scan.

**5. Putting them together** — a quick "distribution health check" before you build anything downstream:
```excel
=TEXTJOIN(" | ", TRUE,
  "Skew: " & ROUND(SKEW(B:B), 2),
  "Kurtosis: " & ROUND(KURT(B:B), 2))
```
A sanity-check pattern worth internalizing: skew tells you whether the mean is a fair summary, kurtosis tells you whether a fixed cutoff for outliers is safe, and `STANDARDIZE` turns both insights into a per-row flag. Run this before you build a dashboard KPI, a Monte Carlo input, or a conditional-formatting rule on raw data — it takes thirty seconds and can save you from presenting a misleading "average" to a stakeholder.

None of these replace a proper statistical test, but for a working analyst deciding "can I trust AVERAGE here, or should I dig deeper," they're the fastest way to get an honest answer straight from the sheet.
