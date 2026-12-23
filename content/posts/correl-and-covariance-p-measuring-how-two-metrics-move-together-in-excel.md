---
title: "CORREL and COVARIANCE.P: Measuring How Two Metrics Move Together in Excel"
date: "2026-12-23"
tags: ["excel", "statistics", "data-analysis"]
excerpt: "How to use Excel's CORREL and COVARIANCE.P formulas to quantify the relationship between two variables, and why correlation is usually the one to report."
---

A scatter chart can show you that ad spend and sales seem to move together, but "seem to" isn't a number you can put in a report. Excel has two built-in functions that turn that visual impression into an actual figure: `CORREL` and `COVARIANCE.P`. They measure the same underlying relationship, but only one of them is usually worth showing to anyone else.

**1. `COVARIANCE.P` tells you the direction, not the strength.** It returns a positive number when two variables tend to rise and fall together, and a negative number when one tends to rise as the other falls.

```excel
=COVARIANCE.P(B2:B50, C2:C50)
```

The problem is scale: covariance between two columns measured in dollars will dwarf covariance between two columns measured in percentages, even if the underlying relationship is weaker. That makes raw covariance almost useless for comparing one pair of variables against another.

**2. `CORREL` is covariance, standardized.** It divides the covariance by both variables' standard deviations, which forces the result into a fixed range from -1 to 1 no matter what units you started with.

```excel
=CORREL(B2:B50, C2:C50)
```

A result near 1 means a strong positive relationship, near -1 means a strong negative one, and near 0 means barely any linear relationship at all. Because it's unitless, you can compare a 0.82 correlation between marketing spend and sign-ups directly against a 0.31 correlation between site traffic and sign-ups and know which relationship is actually stronger.

**3. Default to `CORREL` for anything you're going to report.** Covariance's sign (positive or negative) is useful, but its magnitude tells a reader nothing on its own — "the covariance is 4,382" means nothing without context. Correlation's -1-to-1 scale is immediately interpretable, so it's almost always the better number to put in a summary table or alongside a chart.

**4. Watch for the same pitfalls that trip up correlation everywhere.** `CORREL` only detects *linear* relationships — two variables can have a strong curved relationship and still return a correlation near 0. It's also sensitive to outliers: one extreme data point can drag a correlation up or down enough to misrepresent the rest of the dataset. Plot the scatter chart alongside the formula, don't just trust the number.

**5. Build a quick correlation matrix for more than two variables.** If you need to compare several metrics against each other, Excel can generate the whole grid at once via `Data → Data Analysis → Correlation` (requires the Analysis ToolPak), but you can also just lay out a small grid of `CORREL` formulas referencing each pair of columns if you only have three or four variables — it stays live and updates automatically when the source data changes, which the ToolPak's output doesn't.

**6. Remember correlation is not causation, and say so.** A high `CORREL` result between ice cream sales and drowning incidents doesn't mean one causes the other — both just rise with summer heat. Report the number, but don't let it imply a causal story the data hasn't earned.

Both functions are one-liners, but `CORREL` is the one worth reaching for first: it answers "how strong, and in which direction" in a single unitless number that's easy to compare across an entire report.
