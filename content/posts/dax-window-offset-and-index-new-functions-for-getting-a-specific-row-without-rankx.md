---
title: "DAX WINDOW, OFFSET, and INDEX: New Functions for Getting a Specific Row Without RANKX"
date: "2026-12-25"
tags: ["power-bi", "dax", "intermediate"]
excerpt: "DAX's newer window functions pull a specific row — the previous one, the third one, a whole slice — directly, without building a ranking measure first."
---

For years, "give me the previous row's value" or "show me rows 2 through 5 of this ranked table" meant reaching for `RANKX` and then filtering down to a rank number — two steps and a measure that's easy to get subtly wrong. DAX's window functions (`OFFSET`, `INDEX`, and `WINDOW`) do this directly, inside a table expression, without a ranking helper measure at all.

**1. `OFFSET`** — returns the row a fixed number of positions before or after the current one, within whatever order you specify. It's the DAX equivalent of a spreadsheet's "look one row up."
```dax
Previous Month Revenue =
VAR CurrentRow = OFFSET(
    -1,
    ALLSELECTED('Date'[Month]),
    ORDERBY('Date'[Month], ASC)
)
RETURN
SUMX(CurrentRow, [Total Revenue])
```
This replaces the common pattern of writing a separate `PREVIOUSMONTH`-style time-intelligence measure when what you actually want is "whatever came before this, in whatever order the visual is using" — including non-date sequences like a ranked list of products.

**2. `INDEX`** — returns the row at a specific position in an ordered table: 1st, 3rd, last. Unlike `OFFSET`, it's not relative to the current row — it's an absolute position within the partition.
```dax
Top Performing Rep =
VAR RankedReps = INDEX(
    1,
    ALLSELECTED(Reps[RepName]),
    ORDERBY([Total Sales], DESC)
)
RETURN
SUMX(RankedReps, Reps[RepName])
```
This is the cleanest way to answer "who's #1 right now" without `RANKX` plus a `FILTER( ... , [Rank] = 1 )` combination — one function, one clear intent.

**3. `WINDOW`** — the general-purpose version: returns a *range* of rows by position, like "rows 2 through 4" or "the last 3 rows," again within an ordering you define. Think of it as `OFFSET` and `INDEX`'s parent function.
```dax
Middle Three Products =
VAR MidRange = WINDOW(
    1, ABS,
    3, ABS,
    ALLSELECTED(Products[ProductName]),
    ORDERBY([Total Sales], DESC)
)
RETURN
SUMX(MidRange, [Total Sales])
```
The `ABS` keyword means "absolute position from the start of the partition" (as opposed to `REL`, relative to the current row) — useful for building a visual that always shows, say, positions 4 through 6 on a leaderboard, regardless of how many total rows exist.

**4. Why this beats the RANKX pattern for simple cases** — `RANKX` is still the right tool when you need the *rank number itself* displayed or compared (like "show deals ranked top to bottom with their rank column"). But when the actual goal is "fetch this one row" or "fetch this slice of rows" and you were only using `RANKX` as a stepping stone to filter down to it, the window functions skip the intermediate rank column entirely and tend to evaluate faster, since they don't need to compute a rank for every row just to discard most of them.

**5. A practical gotcha** — all three functions depend entirely on the `ORDERBY` you provide; there's no implicit sort based on visual order. If a measure using `OFFSET` or `INDEX` returns unexpected values, check the ordering expression first — a tie in the sort column (two products with identical sales) makes the "which row is #1" result ambiguous, and DAX will pick one arbitrarily unless you add a tiebreaker column to `ORDERBY`.

These functions were added specifically to make row-relative logic — previous value, top N by position, a fixed window of ranked rows — something you write directly instead of reverse-engineering from a ranking measure. If you're still writing `RANKX` purely to filter down to one or two rows afterward, that's usually the signal to switch.
