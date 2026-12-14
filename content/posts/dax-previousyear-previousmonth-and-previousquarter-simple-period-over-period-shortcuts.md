---
title: "DAX PREVIOUSYEAR, PREVIOUSMONTH, and PREVIOUSQUARTER: Simple Period-Over-Period Shortcuts"
date: "2026-12-14"
tags: ["power-bi", "dax", "time-intelligence"]
excerpt: "When a comparison is just 'this period vs. the one right before it,' these three one-argument DAX functions are faster to write and read than DATEADD or PARALLELPERIOD."
---

Most of the DAX time-intelligence toolkit is built for flexible comparisons — shifting by any number of periods, picking an arbitrary window. But a huge share of real report requests are simpler than that: "compare this month to last month," full stop, with no sliding window involved. `PREVIOUSYEAR`, `PREVIOUSMONTH`, and `PREVIOUSQUARTER` are purpose-built for exactly that, and they read far more clearly in a model someone else has to maintain.

**1. `PREVIOUSMONTH` shifts the filter context back one calendar month.** It takes a single date column argument and returns every date in the month immediately before whatever's currently selected — no offset number to get wrong.
```dax
Revenue Last Month =
CALCULATE(
    [Total Revenue],
    PREVIOUSMONTH('Date'[Date])
)
```

**2. `PREVIOUSQUARTER` does the same thing one quarter back.** It's the function to reach for the moment a stakeholder asks for a quarter-over-quarter view instead of month-over-month, without changing anything else about the measure's structure.
```dax
Revenue Last Quarter =
CALCULATE(
    [Total Revenue],
    PREVIOUSQUARTER('Date'[Date])
)
```

**3. `PREVIOUSYEAR` shifts back one full calendar year.** Where `SAMEPERIODLASTYEAR` matches whatever period length is currently filtered, `PREVIOUSYEAR` always returns the entire prior year — useful when the comparison genuinely needs to be "all of last year," not "the same slice of last year."
```dax
Revenue Last Year =
CALCULATE(
    [Total Revenue],
    PREVIOUSYEAR('Date'[Date])
)
```

**4. Wrap the comparison in a variance measure, since the raw prior-period number is rarely the point.** Stakeholders usually want the delta, not two side-by-side totals:
```dax
Revenue MoM Variance % =
VAR CurrentRevenue = [Total Revenue]
VAR PriorRevenue = [Revenue Last Month]
RETURN
    DIVIDE(CurrentRevenue - PriorRevenue, PriorRevenue)
```
`DIVIDE` here avoids a `#DIV/0!`-style error if a prior month happens to have no sales at all.

**5. All three still need a proper, marked date table.** Like every time-intelligence function in DAX, they depend on a contiguous date column from a table marked as a date table (*Model view → Mark as Date Table*) that has no gaps. Point one of these at a date column straight off a fact table and the results will look plausible while being quietly wrong around month and year boundaries.

**6. Reach for these before DATEADD or PARALLELPERIOD, not after.** `DATEADD('Date'[Date], -1, MONTH)` can do the same thing `PREVIOUSMONTH` does, and more besides — but the extra flexibility costs readability for a fixed, one-step-back comparison. Save the generic functions for windows that don't line up with a plain calendar boundary, and let the named ones say exactly what they do for everything else.

The pattern underneath all three is identical — shift the filter context back one unit, then subtract — which is exactly why picking the function that names the unit out loud is worth the minor trade-off in flexibility.
