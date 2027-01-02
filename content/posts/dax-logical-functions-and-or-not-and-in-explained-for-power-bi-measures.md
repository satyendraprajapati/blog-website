---
title: "DAX Logical Functions: AND, OR, NOT, and IN Explained for Power BI Measures"
date: "2027-01-02"
tags: ["power-bi", "dax", "beginner"]
excerpt: "How DAX's AND, OR, NOT, and IN operators behave differently from their Excel counterparts, and when each one belongs in a Power BI measure."
---

If you've written Excel formulas, `AND`, `OR`, and `NOT` look familiar the moment you see them in DAX — but two quirks trip up analysts moving from one to the other: DAX's `AND` and `OR` only take two arguments, and there's a faster, more readable operator syntax most people skip straight past.

**1. `AND()` and `OR()` — but only two arguments at a time.** Unlike Excel's `AND(cond1, cond2, cond3, ...)`, which happily takes a whole list, DAX's functions are strictly binary:
```dax
High Value Western Sale =
CALCULATE(
    SUM(Sales[Revenue]),
    AND(Sales[Region] = "West", Sales[Revenue] > 1000)
)
```
Need a third condition? You have to nest: `AND(AND(cond1, cond2), cond3)` — which gets unreadable fast.

**2. Use `&&` and `||` instead, once you need more than two conditions.** These do exactly what `AND()` and `OR()` do, but chain as many conditions as you want without nesting:
```dax
High Value Western Sale =
CALCULATE(
    SUM(Sales[Revenue]),
    Sales[Region] = "West" && Sales[Revenue] > 1000 && Sales[Channel] = "Online"
)
```
Most production DAX you'll read in the wild uses `&&`/`||` for this reason — it's worth reaching for by default rather than only as a fallback.

**3. `NOT()` flips a single logical value.** It's most useful paired with a boolean-returning function rather than a raw comparison:
```dax
Sale Missing Discount Code =
CALCULATE(
    COUNTROWS(Sales),
    NOT(ISBLANK(Sales[DiscountCode]))
)
```
Note the double negative there reads backward — `NOT(ISBLANK(...))` means "has a value." If a measure's logic starts requiring two `NOT`s to make sense, it's usually a sign to restructure the condition positively instead.

**4. `IN` replaces a long chain of `OR` comparisons against the same column.** Checking a value against a short list used to mean `Sales[Region] = "West" || Sales[Region] = "East" || ...`. The `IN` operator does the same thing in one readable line:
```dax
Coastal Revenue =
CALCULATE(
    SUM(Sales[Revenue]),
    Sales[Region] IN {"West", "East"}
)
```
It works inside `CALCULATE`'s filter arguments and inside `FILTER()`, and scales to as many values as you need in the `{}` list without the measure getting harder to read as it grows.

**5. Know where each belongs: filter arguments vs. row-level expressions.** `AND`/`OR`/`&&`/`||` evaluate to a single TRUE/FALSE and can sit directly as a `CALCULATE` filter argument or inside an `IF`. `IN` is specifically a membership test against a column or a list — don't reach for it to combine two *different* conditions; that's still `&&`'s job.

None of these functions are exotic, but knowing which syntax to reach for — the function form for a quick two-condition check, the operators for anything longer, and `IN` for list membership — keeps a measure's filter logic readable instead of turning into a wall of nested parentheses.
