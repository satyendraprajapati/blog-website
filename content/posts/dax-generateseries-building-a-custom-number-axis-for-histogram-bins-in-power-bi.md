---
title: "DAX GENERATESERIES: Building a Custom Number Axis for Histogram Bins in Power BI"
date: "2026-12-01"
tags: ["power-bi", "dax", "data-modeling"]
excerpt: "Power BI's visual gallery has a histogram, but it picks the bin width for you — GENERATESERIES builds the bin table that lets you pick it yourself."
---

Power BI's native histogram visual groups a numeric column into bins automatically, and for a quick look at a distribution that's often enough. The moment a stakeholder wants specific, meaningful bin edges — age brackets of 0–17, 18–24, 25–34, or order sizes in round $50 steps instead of whatever width the visual guessed — the built-in chart stops cooperating. `GENERATESERIES` builds the standalone bin table that gives you that control back.

**`GENERATESERIES` returns a single-column table of numbers, nothing more.** You give it a start, an end, and a step, and it hands back one row per value in that range:
```dax
BinStart =
GENERATESERIES(0, 500, 50)
```
That's a disconnected table — it isn't related to anything in your model yet, which is exactly the point. It's scaffolding, not data.

**Add a second column so each bin has a readable label, not just its starting number.** A calculated table built from `GENERATESERIES` can be wrapped in `ADDCOLUMNS` to compute the bin's upper edge and a label in the same step:
```dax
AgeBins =
ADDCOLUMNS(
    GENERATESERIES(0, 100, 10),
    "BinEnd", [Value] + 10,
    "BinLabel", FORMAT([Value], "0") & "–" & FORMAT([Value] + 10, "0")
)
```

**Write a measure that assigns every row in your fact table to the right bin.** This is the piece that actually connects the disconnected bin table to real data — typically with a measure that compares a selected row's value against the bin's start and end using `CALCULATE` and `FILTER`, counting how many fact rows fall between them. The bin table drives the axis; the measure drives the bar height.

**Use it for dates just as easily, by stepping in days instead of plain integers.** `GENERATESERIES` works on any numeric or date/time range, which makes it a quick way to build a clean day-by-day or week-by-week axis table when your real date table has gaps or doesn't line up with the window you want to chart:
```dax
DateAxis =
GENERATESERIES(DATE(2026, 1, 1), DATE(2026, 1, 31), 1)
```

**Keep the bin table disconnected from the rest of your model on purpose.** It has no business key, no relationship, and no reason to be related to a fact or dimension table — it exists purely to give a visual an axis to plot against, with a measure doing the lookup work at query time instead of a physical join.

**It's the DAX-side counterpart to Excel's `SEQUENCE` function, not a replacement for Power BI's What-If Parameters.** What-If Parameters build a similar kind of generated table through the UI for scenario sliders — `GENERATESERIES` is the version you write by hand when you need full control over the table's shape, like custom bin labels, rather than a single evenly-spaced slider range.

A histogram built this way takes a few more minutes to set up than dragging a field into the default visual. What you get back is a chart with bin edges that actually match how the business talks about the numbers, instead of whatever width Power BI happened to pick.
