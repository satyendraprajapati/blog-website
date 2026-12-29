---
title: "DAX AVERAGEX, MINX, and MAXX: The SUMX Siblings Most Analysts Skip"
date: "2026-12-29"
tags: ["power-bi", "dax", "beginner"]
excerpt: "SUMX gets all the attention as the row-by-row iterator in DAX, but AVERAGEX, MINX, and MAXX solve a set of everyday analyst questions that AVERAGE, MIN, and MAX alone get wrong."
---

Most analysts learn `SUMX` fairly early, because the moment you need to sum a calculated expression instead of a plain column, `SUM` just can't do it. But `SUMX` has three siblings that solve problems just as common and get skipped far more often: `AVERAGEX`, `MINX`, and `MAXX`. All three work the same way — they take a table, evaluate an expression for every row of that table, and then aggregate the results — which matters anytime the number you want isn't sitting in a column by itself.

**1. `AVERAGEX`** — for averaging something that has to be calculated per row first. Say you want the average margin percentage across all orders. `AVERAGE` only works on an existing column, so if margin % isn't already a stored column, you're stuck — and even if it is stored, averaging a column of pre-calculated percentages can be misleading if order sizes vary wildly. `AVERAGEX` calculates margin % fresh for every order, then averages those results, which is the number you actually want: the average of each order's own margin, not a margin derived from already-averaged totals.

```dax
Avg Order Margin % =
AVERAGEX(
    Orders,
    DIVIDE(Orders[Revenue] - Orders[Cost], Orders[Revenue])
)
```

**2. `MINX`** — for finding the smallest result of an expression, not the smallest value already sitting in a column. A common use is the fastest turnaround time per order, where "turnaround" itself is a calculation (ship date minus order date) rather than a stored field.

```dax
Fastest Turnaround (Days) =
MINX(
    Orders,
    DATEDIFF(Orders[OrderDate], Orders[ShipDate], DAY)
)
```

**3. `MAXX`** — the same idea for the largest result. A classic use is finding your single biggest order within whatever's currently filtered, which is different from just taking `MAX` on the Revenue column if "biggest order" actually means biggest profit, not biggest revenue.

```dax
Biggest Order by Profit =
MAXX(
    Orders,
    Orders[Revenue] - Orders[Cost]
)
```

**4. The table argument doesn't have to be a physical table.** All three functions accept any table expression, which means you can feed them a `FILTER`, `VALUES`, or `SUMMARIZE` result instead of a whole fact table. This is how you get "average revenue per customer" instead of "average revenue per order" — group first, then average the grouped results:

```dax
Avg Revenue per Customer =
AVERAGEX(
    VALUES(Customers[CustomerID]),
    CALCULATE(SUM(Orders[Revenue]))
)
```

Without the `VALUES` wrapper, `AVERAGEX` would average row-by-row revenue across every order, which quietly answers a different question — the per-order average, not the per-customer one.

**5. Watch how blanks get handled.** `AVERAGEX` skips rows where the expression evaluates to `BLANK()`, the same way `AVERAGE` skips blank cells — but it's easy to assume a `DIVIDE` that returns blank on a zero-revenue order just contributes a zero to the average. It doesn't; it's excluded from the row count entirely. If you actually want zero-revenue orders dragging the average down, wrap the expression so it returns `0` instead of blank before it reaches `AVERAGEX`.

The pattern to remember is simple: reach for the plain aggregator (`AVERAGE`, `MIN`, `MAX`) when the number already exists in a column, and reach for the X version the moment you need to calculate that number first, row by row, before aggregating it. Once that switch becomes automatic, a whole category of "why is this number slightly off" bugs — averages of averages, minimums of the wrong thing — mostly disappears from your measures.
