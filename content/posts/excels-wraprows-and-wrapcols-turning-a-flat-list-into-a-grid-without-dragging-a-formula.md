---
title: "Excel's WRAPROWS and WRAPCOLS: Turning a Flat List Into a Grid Without Dragging a Formula"
date: "2026-12-26"
tags: ["excel", "formulas", "data-cleaning"]
excerpt: "WRAPROWS and WRAPCOLS reshape a single flat list into a fixed-width grid, which is exactly what a lot of messy exported data actually needs."
---

A surprising amount of exported data comes out as one long column that was clearly meant to be a grid — a week's worth of hourly readings, a year of monthly values, a product catalog dumped one attribute per row. Reshaping that by hand means dragging formulas and hoping the row count divides evenly. `WRAPROWS` and `WRAPCOLS` do the reshaping for you.

**1. `WRAPROWS` wraps a flat list into rows of a fixed width.** Give it the list, how many values you want per row, and it spills a grid where each row holds that many items before wrapping to the next.
```excel
=WRAPROWS(A2:A24, 4)
```
A 24-item list of single column values becomes 6 rows of 4 — useful for turning a column of hourly sensor readings into a day-by-hour grid, or a flat list of 12 monthly totals into a 3x4 table for a compact report.

**2. `WRAPCOLS` does the same thing, but fills down a column first before wrapping to the next.** Same inputs, different fill order.
```excel
=WRAPCOLS(A2:A24, 4)
```
Where `WRAPROWS` reads left-to-right like a calendar grid, `WRAPCOLS` reads top-to-bottom like a newspaper layout — pick whichever matches how the reshaped data should actually be read.

**3. The optional third argument pads uneven lists instead of erroring.** If your list doesn't divide evenly into the row/column width you asked for, `WRAPROWS` and `WRAPCOLS` would otherwise leave trailing blanks as `0` or `#N/A`-shaped gaps depending on context; pass a pad value explicitly so the leftover cells are clearly empty rather than ambiguous.
```excel
=WRAPROWS(A2:A25, 4, "")
```
A 24-value list wrapped at width 4 fills perfectly, but if someone adds a 25th value next month, this keeps the extra cell as a clean blank instead of a stray number sitting in an otherwise-meaningful grid.

**4. Pair it with `SEQUENCE` to rebuild a dropped header row.** Reshaping strips any sense of "which day is this," so stack a generated label row above the result with `VSTACK`.
```excel
=VSTACK(SEQUENCE(1, 4, 1), WRAPROWS(A2:A24, 4))
```
This gives you a labeled grid in one formula instead of two separate steps — the sequence becomes column headers (1 through 4, or edited to real labels), and the wrapped data sits underneath.

**5. It's the mirror image of `TOCOL` and `TOROW`, not a replacement for them.** If you've used `TOCOL` to flatten a grid into one column for cleaning, `WRAPROWS` or `WRAPCOLS` is how you put it back into a grid afterward — flatten, clean with formulas that work best on a single column (sorting, filtering, deduplicating), then re-wrap into the shape a chart or printed report expects.
```excel
=WRAPROWS(SORT(TOCOL(A2:D7)), 4)
```
Flatten a 6x4 range, sort the values, then reshape back to the original 4-wide grid — something that used to require Power Query or a helper column just to stage the intermediate flat list.

Neither function is something you'll reach for every day, but when raw data lands in the wrong shape, they turn a "copy, paste-special, drag, pray the count lines up" chore into a single formula.
