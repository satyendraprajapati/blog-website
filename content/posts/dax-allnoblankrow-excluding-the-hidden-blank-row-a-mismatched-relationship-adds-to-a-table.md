---
title: "DAX ALLNOBLANKROW: Excluding the Hidden Blank Row a Mismatched Relationship Adds to a Table"
date: "2026-12-20"
tags: ["power-bi", "dax", "data-modeling"]
excerpt: "Why a dimension table in Power BI can show a phantom '(Blank)' category even when no row in your data is actually blank, and the DAX function that filters it out without touching real blanks."
---

A model's numbers reconcile, the fact table's total matches the source system, and then a dimension table shows a category called `(Blank)` with real revenue attached to it — even though nobody can find a blank row anywhere in the source data. It isn't a bug in your report. It's Power BI quietly protecting your totals from a referential integrity problem in the relationship itself.

**1. Where the blank row actually comes from.** When a fact table has a foreign key value — a product ID, a region code — that doesn't exist anywhere in the related dimension table, Power BI can't drop those fact rows without changing your totals, so it generates one invisible extra row in the dimension table to absorb them. That row has no real attributes, which is why it displays as `(Blank)` in any visual sliced by that dimension.

**2. This is different from a genuine blank value.** If your source data actually contains rows with an empty or null category — a real, legitimate blank that exists in the data you imported — that's not the same thing. `ALL` and `ALLEXCEPT` can't tell the two apart; both get swept up together whenever you clear filters on that column.

**3. ALLNOBLANKROW removes only the relationship-generated row.** It behaves like `ALL` for every other purpose — clearing filters, returning the full set of values — but it specifically excludes that one automatic blank row while still including any blanks that are genuinely part of your data:
```dax
Total Sales (Excluding Orphaned Rows) =
CALCULATE(
    SUM(Sales[Amount]),
    ALLNOBLANKROW(Product[Category])
)
```

**4. A common use case: clean counts for a KPI card.** A distinct count of categories that's meant to describe "how many real product categories do we sell" gets inflated by one if the blank row is included:
```dax
Real Category Count =
CALCULATE(
    DISTINCTCOUNT(Product[Category]),
    ALLNOBLANKROW(Product[Category])
)
```
Without it, a stakeholder asking "why does this say 13 categories when we only have 12" has a legitimate question, and the honest answer is a data quality issue, not a measure bug.

**5. Don't reach for it as the first fix.** `ALLNOBLANKROW` papers over the symptom in a specific measure — it doesn't fix the underlying mismatch, and every other visual and measure in the model is still affected by the same orphaned rows. The better long-term move is tracing which fact rows carry a key that doesn't exist in the dimension (Power Query's anti-join pattern, or a quick `EXCEPT` in DAX Query View, will find them) and fixing the source extract or the key mapping. Treat `ALLNOBLANKROW` as the right tool for one or two reporting-layer measures where you need a clean number now, not as a substitute for cleaning up the relationship.

**6. It only matters on single-column relationships.** If your model already marks the column as part of a composite key or the relationship is many-to-many, the blank-row behavior and this function's effect on it can differ — check the actual output in DAX Query View rather than assuming the same fix applies everywhere in a more complex model.
