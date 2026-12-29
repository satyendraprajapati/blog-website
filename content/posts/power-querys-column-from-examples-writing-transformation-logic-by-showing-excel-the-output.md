---
title: "Power Query's Column From Examples: Writing Transformation Logic by Showing Excel the Output"
date: "2026-12-29"
tags: ["excel", "power-query", "data-cleaning"]
excerpt: "Power Query's Column From Examples feature writes the M transformation logic for you once you type a few rows of the output you want, which is often faster than building TEXTSPLIT or nested text formulas by hand."
---

Flash Fill does this trick inside a worksheet, but it's a one-time, non-refreshing guess. Power Query has the same "learn from my examples" idea built in as a permanent, refreshable step called Column From Examples — and most analysts who use Power Query daily have never opened it.

**1. It lives in the Add Column tab, not Home.** Open any query, go to `Add Column → Column From Examples → From All Columns` (or `From Selection` if you only want it reading specific columns). A new editable column appears at the right edge of the preview grid, and everything else on the sheet stays untouched until you commit the step.

**2. Type the output you want for two or three rows, and it writes the formula.** Say a query has a `FullAddress` column like `"142 Oak St, Springfield, IL 62704"` and you need just the ZIP code. Type `62704` for the first row and `60601` for a second. Power Query compares your typed values against the source text, infers the pattern, and fills in every remaining row — while showing you the actual M formula it built in a small bar above the column, not just a black-box result.

```excel
=Text.End([FullAddress], 5)
```

That's the kind of expression Column From Examples typically lands on for a fixed-length suffix. For a less regular pattern — pulling the part after the last comma, say — it reaches for something closer to this:

```m
Text.Trim(Text.AfterDelimiter([FullAddress], ",", {0, RelativePosition.FromEnd}))
```

**3. It's a real step, not a snapshot.** Unlike Flash Fill, which pastes static values into a worksheet and goes stale the moment the source changes, the column this generates is a normal Applied Step in the query. Refresh the query after new rows land, and the same logic reruns against them automatically — no re-selecting a range or re-triggering Ctrl+E.

**4. Give it a bad example and it gives you a bad formula — check the inferred logic before trusting it.** If your sample rows happen to share a coincidental pattern (every ZIP code in your two examples ends in a nonzero digit, say), Power Query can infer something narrower than you meant. Always scroll down the preview after committing the step and scan a handful of rows you didn't type yourself. If something's off, undo the step and add one more deliberately different example — a shorter address, an extra comma, a missing field — until the inferred formula handles the edge case too.

**5. Use it to reverse-engineer formulas you wouldn't have thought to write.** Because the tool shows you the actual M expression it generated, it works as a fast way to learn new `Text.*` functions. Typing an example that drops everything before the second underscore in a part number, for instance, is often quicker than recalling whether you need `Text.AfterDelimiter` with an index argument or a `Splitter.SplitTextByEachDelimiter` — Power Query writes the correct one and lets you read it afterward.

**6. It isn't limited to text.** From Examples also handles dates and numbers — type `2026-03` as the output for a date column and it will typically build a `Date.ToText` expression with a custom format, which is a faster way to get a year-month grouping column than writing the format string from memory.

**7. Combine it with a normal Power Query merge or group-by step afterward.** Once From Examples gets a column into a clean, consistent shape, the rest of your query — grouping, merging against a lookup table, pivoting — behaves exactly as it would with any manually written column, because under the hood it is one.

The feature won't replace knowing `Text.AfterDelimiter` or `TEXTSPLIT` outright, but for one-off extractions buried in a larger query, showing Excel two examples is often faster than looking up the right function yourself — and you still get to read the formula it wrote.
