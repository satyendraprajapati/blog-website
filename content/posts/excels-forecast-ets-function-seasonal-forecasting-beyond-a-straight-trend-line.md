---
title: "Excel's FORECAST.ETS Function: Seasonal Forecasting Beyond a Straight Trend Line"
date: "2026-12-03"
tags: ["excel", "formulas", "forecasting"]
excerpt: "FORECAST.LINEAR draws a straight line through your data, but FORECAST.ETS detects and repeats a seasonal pattern instead -- here's when to reach for it."
---

A straight-line forecast works fine for data that's roughly trending in one direction, but retail sales, website traffic, and anything else with a repeating seasonal shape will make `FORECAST.LINEAR` look badly wrong — it has no concept of "December is always higher." `FORECAST.ETS` does, and it's worth knowing on its own rather than treating it as a fallback.

**1. ETS stands for Exponential Smoothing, and it looks for a repeating cycle automatically.** You don't tell it the season length yourself — the function scans your history, finds the pattern that repeats most consistently, and builds the forecast around it. That's the core difference from a linear trend: it expects the future to wiggle the same way the past did, not just keep climbing.

**2. The syntax asks for a target date, your history, and the matching timeline.**
```excel
=FORECAST.ETS(A20, B2:B19, A2:A19)
```
`A20` is the future date you want a forecast for, `B2:B19` is your known values, and `A2:A19` is the known dates those values line up with. The dates need to be evenly spaced — monthly, weekly, daily — or the function will complain.

**3. `FORECAST.ETS.CONFINT` gives you an error margin, not just a single number.** A forecast without a sense of its own uncertainty is easy to over-trust in a meeting.
```excel
=FORECAST.ETS.CONFINT(A20, B2:B19, A2:A19, 0.95)
```
That returns the width of a 95% confidence interval around the point forecast — report the range, not just the dot, and stakeholders stop treating a projection as a promise.

**4. `FORECAST.ETS.SEASONALITY` tells you the cycle length the function actually detected.**
```excel
=FORECAST.ETS.SEASONALITY(B2:B19, A2:A19)
```
If your data is monthly and this returns `12`, the model found an annual cycle. A result of `0` means it couldn't detect any reliable seasonality in the range you gave it — at that point a plain `FORECAST.LINEAR` is doing just as much work with less complexity, so there's no benefit to the ETS version.

**5. The Forecast Sheet button on the Data tab builds the same model with a chart attached.** Select your history and click **Forecast Sheet** and Excel runs this same exponential smoothing logic, plots it, and drops the confidence interval in as shaded bands — handy for a quick look, but it writes the output as static values on a new sheet. Using the formulas directly keeps the forecast live, so it recalculates automatically as new actuals come in each month instead of needing to be rebuilt.

**6. Give it at least two full cycles of history before trusting the output.** With only eight months of data, there's no way for the function to confirm a 12-month cycle is real rather than coincidence — `FORECAST.ETS.SEASONALITY` will often just return `0` in that situation, which is the function correctly telling you it doesn't have enough to go on yet.

The payoff is a forecast that bends the way your actual business does instead of a ruler laid across a scatter of points — worth the extra setup the moment your data has a shape that repeats.
