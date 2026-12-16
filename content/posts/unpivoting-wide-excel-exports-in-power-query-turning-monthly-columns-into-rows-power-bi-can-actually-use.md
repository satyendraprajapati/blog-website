---
title: "Unpivoting Wide Excel Exports in Power Query: Turning Monthly Columns Into Rows Power BI Can Actually Use"
date: "2026-12-16"
tags: ["power-bi", "power-query", "data-cleaning", "beginner"]
excerpt: "Most finance and ops exports land in Power BI as one column per month — Unpivot Columns in Power Query turns that wide layout into the tall, relational shape DAX needs."
---

A lot of the data analysts inherit never came from a database — it came from a finance team's Excel export, with a column for Jan, a column for Feb, a column for Mar, and so on across the sheet. That layout is easy to read in Excel and nearly useless in Power BI: you can't build a single measure that sums "revenue" when revenue is scattered across twelve different column names. The fix is a few clicks in Power Query, and it's worth understanding well because this exact pattern shows up constantly.

**1. Recognize the shape problem before you touch DAX.** If you find yourself wanting twelve near-identical measures (`Jan Revenue`, `Feb Revenue`, `Mar Revenue`...) or a chart axis that lists months as separate fields instead of one category, that's the tell. Power BI's model wants one row per fact — one row per product, per month, per revenue value — not one column per month.

**2. Select the columns that should become rows, not the ones that should stay.** In the Power Query Editor, click the first identifier column (like `Product`) and hold Shift or Ctrl to also select it, then right-click one of the month columns and choose **Unpivot Columns** — but only after selecting the *other* columns correctly. The faster, safer approach for wide exports: select the columns that should stay fixed (`Product`, `Region`), right-click, and choose **Unpivot Other Columns** instead. That way, if next month's export adds a `Jul` column, your query still picks it up automatically instead of breaking.

**3. Rename the two generated columns immediately.** Unpivoting always produces `Attribute` and `Value` — rename these to something meaningful like `Month` and `Revenue` right away, in the same step if possible, so the query stays readable six months from now when you've forgotten what you were doing.

```powerquery
// After unpivoting, the generated step looks like this:
= Table.UnpivotOtherColumns(
    PreviousStep,
    {"Product", "Region"},
    "Attribute",
    "Value"
)
// Rename the result for clarity:
= Table.RenameColumns(
    #"Unpivoted Other Columns",
    {{"Attribute", "Month"}, {"Value", "Revenue"}}
)
```

**4. Fix the data type on the new value column.** Unpivoted text months like "Jan" often need converting to a real date before they're useful for time intelligence — either map them to a proper date in a later step, or merge them with a `Year` column if one exists in the source. Skipping this is the most common reason a freshly unpivoted table still won't sort chronologically.

**5. Know when to go the other direction with Pivot Columns.** Occasionally a source table is too tall — a single `Metric` column mixing revenue, cost, and units into one field — and you need the opposite transform to spread values back into separate columns for a specific calculation. Power Query's **Pivot Column** button does this, using another column's values as the new headers and an aggregation (sum, count, etc.) to combine duplicates.

**6. Do this once, upstream, not in every report.** If the same wide export feeds multiple Power BI files, unpivot it inside a dataflow rather than repeating the transformation in each report's Power Query. That way a change to the source layout only needs fixing in one place.

Unpivoting feels like a cosmetic cleanup step, but it's really a modeling decision — it's what turns a spreadsheet-shaped export into a table your relationships and measures can actually use.
