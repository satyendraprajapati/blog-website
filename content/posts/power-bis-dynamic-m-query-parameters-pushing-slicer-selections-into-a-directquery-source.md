---
title: "Power BI's Dynamic M Query Parameters: Pushing Slicer Selections Into a DirectQuery Source"
date: "2026-12-26"
tags: ["power-bi", "data-modeling", "performance"]
excerpt: "Dynamic M query parameters let a report-level filter get passed straight into the native query a DirectQuery source runs, instead of filtering after the full result comes back."
---

A normal DirectQuery filter works by Power BI sending a query to the source, getting back whatever that query returns, and then applying the report's filters and slicers on top. For most tables that's fine. For a source with a huge underlying dataset — a data warehouse table with billions of rows, or an API with expensive per-call costs — that "fetch everything relevant, then filter" pattern can mean the source does far more work than it needs to. Dynamic M query parameters fix this by letting a slicer selection become part of the query itself.

**1. Start with a regular M query parameter.** In Power Query, create a parameter — say `SelectedRegion`, type Text, with a default value — the same way you'd create any other parameter for a reusable query.

**2. Bind that parameter to a column in a DirectQuery table.** In Model view, select the column the parameter should map to, and under its properties there's a "Bind to Parameter" option (in the field list, right-click the column or use the parameter binding setting). This is the step that turns a static parameter into a *dynamic* one — now the parameter's value can change at report-view time, driven by what's on the report.

**3. Reference the parameter inside your native query or query steps so it folds.** The parameter needs to end up inside a step that the source can fold into its own query language — a `Table.SelectRows` filter comparing a column to the parameter value is the common case.
```powerquery-m
let
    Source = Sql.Database("server", "database"),
    Filtered = Table.SelectRows(Source{[Schema="dbo",Item="Sales"]}[Data],
        each [Region] = SelectedRegion)
in
    Filtered
```
If this step folds correctly, the generated SQL carries a `WHERE Region = @SelectedRegion`-style clause, pushed all the way to the database rather than evaluated after the fact in Power BI.

**4. Put a slicer on that bound column, and selections drive the native query directly.** Once the binding is set, changing the slicer value doesn't just re-filter a visual locally — it re-issues the DirectQuery request with the new parameter value baked into the query the source executes. On a well-indexed warehouse table, that's the difference between a query that scans a filtered partition and one that scans everything and discards most of it.

**5. Check it's actually folding before you trust the performance gain.** Dynamic parameters only help if the step using them folds — if an earlier transformation breaks folding (a custom column referencing other rows, a type conversion the source can't push down), the parameter binding exists but does nothing for query cost. Use Power Query's "View Native Query" option (right-click the last applied step) to confirm the parameter value shows up inside the generated SQL text, not just in Power BI's own filter logic.

**6. Know the limits before reaching for it everywhere.** Dynamic M parameters only bind to a single value per parameter — they're built for "one selected item filters the source query," not for passing in a multi-select list or an arbitrary DAX expression. For multi-select pushdown you're generally better served by making sure the underlying query folds well on its own; dynamic parameters are the right tool specifically for single-value filters on very large DirectQuery sources, not a general substitute for good query design.

It's a narrow feature aimed at a specific problem — a DirectQuery table too large to filter after the fact — but when that's the bottleneck, it's often the only setting that actually moves the needle.
