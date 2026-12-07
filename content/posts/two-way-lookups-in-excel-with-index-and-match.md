---
title: "Two-Way Lookups in Excel with INDEX and MATCH"
date: "2026-12-07"
tags: ["excel", "data-analysis", "beginner"]
excerpt: "How to pull a value out of a grid by matching both a row and a column, using INDEX and MATCH together."
---

`XLOOKUP` and `VLOOKUP` are great when you're looking up a value along a single column, but a lot of real spreadsheets aren't shaped that way. Think of a pricing matrix with products down the side and regions across the top — the value you want sits at the intersection of a row label and a column label. That's a two-way lookup, and `INDEX` + `MATCH` is still the cleanest way to do it.

**1. `MATCH` finds a position, not a value.** Given a lookup value and a range, `MATCH` returns *where* that value sits — as a plain row or column number — not the value itself. That's the whole trick to understanding the combo.
```excel
=MATCH("Widget B", A2:A10, 0)
```

**2. `INDEX` returns whatever sits at a given row/column number inside a range.** Fed a table and two numbers, it hands back the cell at that intersection.
```excel
=INDEX(B2:F10, 3, 4)
```

**3. Nest two `MATCH` calls inside `INDEX` to do the real two-way lookup.** The first `MATCH` finds the row for your product; the second finds the column for your region; `INDEX` reads off the value where they meet.
```excel
=INDEX(PriceGrid, MATCH("Widget B", ProductList, 0), MATCH("West", RegionHeaders, 0))
```

**4. Lock the lookup ranges with `$` before you copy the formula sideways or down.** `INDEX`/`MATCH` formulas usually get dragged across a whole sheet, and a relative reference that was fine in cell B2 will quietly point at the wrong row by the time it reaches B20. Anchor `PriceGrid`, `ProductList`, and `RegionHeaders` as absolute (or named) ranges so only the lookup values change as you copy.

**5. Wrap it in `IFERROR` once you trust the logic.** A typo in either lookup value — a product that was renamed, a region spelled slightly differently — produces `#N/A` from the inner `MATCH`, which `INDEX` then propagates. A fallback keeps a single bad row from breaking a chart or a downstream SUM.
```excel
=IFERROR(INDEX(PriceGrid, MATCH("Widget B", ProductList, 0), MATCH("West", RegionHeaders, 0)), "Check inputs")
```

**6. Know why you'd still reach for this over `XLOOKUP`.** Modern Excel can do a two-way lookup by nesting `XLOOKUP` inside `XLOOKUP` in almost the same shape, so it's not that `INDEX`/`MATCH` is strictly more powerful anymore. But it's the version that works in every Excel version still in use, it's what you'll see in workbooks built years ago, and it's still the combination most interview questions and older templates expect you to recognize on sight.

The mental model that makes this stick: `MATCH` is a coordinate finder, `INDEX` is a coordinate reader, and a two-way lookup is just running the coordinate finder twice — once for the row, once for the column — before handing both numbers to the reader.
