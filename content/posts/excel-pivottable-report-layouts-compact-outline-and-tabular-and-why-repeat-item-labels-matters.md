---
title: "Excel PivotTable Report Layouts: Compact, Outline, and Tabular (and Why Repeat Item Labels Matters)"
date: "2026-12-21"
tags: ["excel", "pivot-tables", "beginner"]
excerpt: "The three report layout options under a PivotTable's Design tab change how row fields are arranged and labeled -- and only one of them produces a flat table another formula or chart can actually use."
---

Every PivotTable you build starts in **Compact** layout, and most analysts never change it because it looks fine and nothing seems broken. But the moment you try to reference that PivotTable's output with a formula, paste it somewhere else as a flat table, or feed it into a chart that expects one category per row, Compact layout starts fighting you. The fix is a setting most people have never clicked: **Report Layout**, on the Design tab.

**1. Compact layout nests every row field into one indented column.** This is the default. If you're grouping by Region and then Product, both end up stacked in column A, with Product indented under its Region. It's the most space-efficient option and reads fine on screen, but there's no separate column you can point a `VLOOKUP` or `XLOOKUP` at for "Region" alone — it's baked into one mixed column.

**2. Outline layout gives each field its own column, but only labels the first row of each group.** Switch to it from **Design → Report Layout → Show in Outline Form**, and Region and Product each get a real column. That sounds like the fix, until you notice Region only prints next to the *first* Product row in each group — every row below it shows blank in that column, because Excel assumes you can infer the group visually.

```excel
Region      Product     Sales
West        Widget A    1200
            Widget B    800
East        Widget A    950
            Widget B    1100
```

**3. Tabular layout is the one that actually produces a usable flat table.** Choose **Show in Tabular Form**, and you get the same separate columns as Outline, but it's the combination with the setting below that finishes the job.

**4. Turn on Repeat All Item Labels to fill in every blank cell.** This is the step people skip. Right-click the PivotTable (or go to **Design → Report Layout → Repeat All Item Labels**), and Excel fills "West" into every row that belongs to it instead of leaving it blank after the first:

```excel
Region      Product     Sales
West        Widget A    1200
West        Widget B    800
East        Widget A    950
East        Widget B    1100
```

That's a real flat table now — every row stands on its own, which is exactly what you need if you're going to copy the values out, build a lookup against them, or hand the data to a chart that expects one labeled category per row rather than an indented hierarchy.

**5. Turn off subtotals when you're building for export, not for viewing.** Tabular layout still inserts a subtotal row under each group by default, which breaks a clean row-per-record table just as badly as the blank labels did. **Design → Subtotals → Do Not Show Subtotals** removes them, leaving a pure data grid.

**6. Set this as your default once, instead of per report.** If every PivotTable you build is destined to become a data source rather than a dashboard tile, change it globally: **File → Options → Data → Edit Default Layout for PivotTables**, and set Tabular with Repeat Item Labels there so new PivotTables start in the shape you actually need.

Compact layout isn't wrong — it's the right choice for a PivotTable someone's going to read on screen. The mistake is assuming it's also the right shape for a PivotTable you're about to reuse somewhere else. Tabular plus Repeat Item Labels is the setting that turns a pivot summary back into ordinary rows and columns.
