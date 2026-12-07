---
title: "DAX Basics: COUNTROWS, DISTINCTCOUNT, and SAMEPERIODLASTYEAR Explained"
date: "2026-12-07"
tags: ["power-bi", "dax", "data-analysis"]
excerpt: "The three DAX functions behind most basic counting and year-over-year measures in Power BI."
---

Before reaching for CALCULATE gymnastics or time-intelligence patterns, most Power BI reports lean on three fairly plain functions. Knowing exactly what each one counts — and what it doesn't — saves a lot of "why is this number wrong" debugging later.

**1. `COUNTROWS` counts rows in a table, full stop.** It doesn't care what's in any particular column, and it doesn't ignore blanks the way a column-based count might. Point it at a fact table and it tells you how many transactions, orders, or events exist in the current filter context.
```dax
Order Count = COUNTROWS(Orders)
```

**2. `COUNT` and `COUNTA` count non-blank values in a *column*, which is a different question.** If a column has blanks — a missing discount code, an unfilled shipped-date — those rows don't get counted by `COUNT`/`COUNTA` even though the row itself exists. This is the single most common source of a count that "doesn't match the table visual": the table visual is implicitly doing `COUNTROWS`, and your measure was written as `COUNT` on a column that happens to have gaps.

**3. `DISTINCTCOUNT` counts unique values, which answers a completely different business question.** "How many orders" and "how many distinct customers placed an order" are not the same metric, and mixing them up is an easy way to under- or over-report something like customer reach.
```dax
Unique Customers = DISTINCTCOUNT(Orders[CustomerID])
```

**4. `SAMEPERIODLASTYEAR` shifts your existing date filter back exactly one year, so you can compare a measure against itself.** It needs a proper date table marked as a date table, and it works by handing `CALCULATE` a new filter on the Dates column rather than recomputing anything from scratch — which is why it has to be wrapped around a date column reference, not a measure.
```dax
Revenue LY = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Dates[Date]))
```

**5. Combine the three into a year-over-year measure that's actually readable.** Once `Revenue LY` exists as its own measure, a YoY growth measure is just arithmetic on top of it, and each piece can be debugged in isolation if the final number looks off.
```dax
YoY Growth % = DIVIDE([Total Revenue] - [Revenue LY], [Revenue LY])
```

**6. Sanity-check a new measure against a plain table visual before trusting it in a card.** Drop the raw columns and your new measure into a simple table, add the date filter you expect it to respect, and eyeball a couple of rows by hand. `COUNTROWS` vs `COUNT`, and "distinct" vs "total," are the two mix-ups that slip past a quick glance at a KPI card but jump out immediately in a row-level table.

None of these functions are complicated on their own — the DAX engine's complexity shows up in *filter context*, not in the functions themselves. Getting comfortable with what COUNTROWS, DISTINCTCOUNT, and SAMEPERIODLASTYEAR each actually count is what makes the more advanced time-intelligence and CALCULATE patterns make sense later, instead of feeling like memorized incantations.
