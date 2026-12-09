---
title: "DAX FIRSTNONBLANK and LASTNONBLANK: Finding the First or Last Value Without Sorting"
date: "2026-12-09"
tags: ["power-bi", "dax", "data-analysis"]
excerpt: "A measure for 'this customer's first order date' or 'the latest meter reading' that works correctly even when rows aren't stored in order."
---

A common request in Power BI is some version of "show the first X" or "show the most recent X" per group -- a customer's first order date, a sensor's latest reading, a product's original list price. `MIN` and `MAX` work when the column being picked is also the one you're sorting by, but they break down the moment you need the *other* column's value from that first or last row. `FIRSTNONBLANK` and `LASTNONBLANK` solve exactly that case, and they do it based on the current sort order of the column you give them -- not insertion order, and not a date you have to specify separately.

**1. Understand what they actually return.** `FIRSTNONBLANK(<column>, <expression>)` scans the column in its current sort order and returns the first value for which `<expression>` doesn't evaluate to blank. `LASTNONBLANK` does the same scanning from the end. The expression argument is usually just `1`, which means "doesn't matter, give me the value as long as a row exists there":

```dax
First Order Date =
FIRSTNONBLANK ( Orders[OrderDate], 1 )
```

Because this respects sort order rather than calendar order, make sure the column you pass in is actually sorted the way you think it is -- a text column sorted alphabetically will not give you a chronological "first."

**2. Use them to pull a non-date column tied to the earliest or latest row.** This is where `MIN`/`MAX` fall short. To get the *price* from a customer's very first order, wrap the date logic in `CALCULATE`:

```dax
First Order Price =
CALCULATE (
    SUM ( Orders[Price] ),
    FIRSTNONBLANK ( Orders[OrderDate], 1 )
)
```

`FIRSTNONBLANK` here filters the table down to rows matching the earliest order date for the current filter context, and the `SUM` then just adds up the (normally single) matching row.

**3. Build "latest reading per sensor" without a separate max-date lookup table.** A classic IoT/operations pattern is a long, unsorted log table. One measure handles it:

```dax
Latest Reading =
CALCULATE (
    SUM ( Readings[Value] ),
    LASTNONBLANK ( Readings[Timestamp], 1 )
)
```

Drop this measure into a matrix with Sensor ID on rows, and each row shows that sensor's most recent value -- recalculated automatically as new readings land, with no manual date filter to maintain.

**4. Know when to prefer `MIN`/`MAX` instead.** If you only need the date or number itself -- not a different column riding along with it -- `MIN` and `MAX` are simpler, faster, and don't depend on sort order. Reach for `FIRSTNONBLANK`/`LASTNONBLANK` specifically when the value you want to return lives in a *different* column than the one determining "first" or "last."

**5. Watch for ties.** If two rows share the exact same date or timestamp, both functions return a table-like result that `CALCULATE` resolves using its own tie-breaking, which can silently pick either row. For data where exact ties are likely -- same-day orders, for instance -- add a secondary sort key (an ID or a more precise timestamp) so the result is deterministic.

These two functions are easy to skip past in the function list because they sound like edge cases, but "the value next to the earliest or latest row" shows up constantly in real reporting, and this is the cleanest way to express it in a single measure.
