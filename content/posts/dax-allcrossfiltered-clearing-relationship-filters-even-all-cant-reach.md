---
title: "DAX ALLCROSSFILTERED: Clearing Relationship Filters Even ALL() Can't Reach"
date: "2026-12-28"
tags: ["power-bi", "dax", "beginner"]
excerpt: "ALL() clears filters on the table you name, but a bi-directional relationship can keep pulling filters back in from somewhere else — ALLCROSSFILTERED removes those too."
---

`ALL()` is the function most analysts reach for first when they want a measure to ignore filters — a "% of total" calculation being the classic example. It works great until the number still won't budge the way you expect, usually because a relationship is quietly re-filtering the table from the other side.

**1. The problem ALL() doesn't solve.** `ALL(Sales)` removes filters placed directly on the `Sales` table. But if `Sales` has a bi-directional (or cross-filtering) relationship to another table — say a `Region` table that filters `Sales` even when nothing filters `Region` directly — a slicer on `Region` still narrows your `ALL(Sales)` total, because the filter is arriving through the relationship, not as a direct filter on `Sales` itself.

**2. What ALLCROSSFILTERED actually removes.** `ALLCROSSFILTERED(Sales)` clears every filter that reaches the `Sales` table through any of its relationships, in both directions, in addition to any direct filters on the table. It's the function for when you've confirmed the stray filter is coming from a related table, not from `Sales` itself.

```dax
Total Sales (All Regions) =
CALCULATE (
    SUM ( Sales[Revenue] ),
    ALLCROSSFILTERED ( Sales )
)
```

**3. A concrete case: a "% of Grand Total" that's wrong by region.** A matrix with Region on rows and a `% of Total` measure should show each region's share of everything — but if the denominator uses `CALCULATE(SUM(Sales[Revenue]), ALL(Sales))` and a bi-directional relationship to a filtered `Region` table is still narrowing it, every row shows 100%, not its actual share.

```dax
% of Grand Total =
DIVIDE (
    SUM ( Sales[Revenue] ),
    CALCULATE ( SUM ( Sales[Revenue] ), ALLCROSSFILTERED ( Sales ) )
)
```

**4. It's a last resort, not a default.** Reach for `ALLCROSSFILTERED` after you've confirmed a relationship, not a direct filter, is the source — swapping it in everywhere `ALL()` lives is a good way to accidentally ignore filters you actually wanted to keep. `ALLEXCEPT()` or `REMOVEFILTERS()` on the specific column are usually the better fix if the issue is a single direct filter, not a cross-filtering relationship.

**5. Diagnose it with DAX Query View before reaching for a fix.** Power BI Desktop's DAX Query View (or DAX Studio) lets you run `EVALUATE SUMMARIZECOLUMNS(...)` against your model and watch how a filter context changes as you add or remove table references — it's the fastest way to confirm whether a stray number is coming from a relationship before you decide `ALLCROSSFILTERED` is actually the fix.

The underlying lesson holds for most "my total won't clear" bugs in DAX: `ALL()` only clears what you point it at directly, and a bi-directional relationship is a second, invisible path a filter can travel down.
