---
title: "Using Power BI's Enter Data Feature to Build Quick Lookup and Mapping Tables Without Power Query"
date: "2026-12-24"
tags: ["power-bi", "data-modeling", "beginner"]
excerpt: "A fast way to add small reference tables — region groupings, color codes, status labels — directly inside Power BI Desktop, no source file required."
---

Not every table in a Power BI model needs to come from a source system. Small reference tables — a handful of rows mapping country to region, a status code to a friendly label, a metric name to a target color — are often easier to type by hand than to maintain in a spreadsheet somewhere just so Power Query has something to import. That's exactly what the **Enter Data** button is for.

**1. Find it on the Home ribbon.** In Power BI Desktop, go to **Home → Enter Data**. It opens a small grid editor that looks like a mini spreadsheet, where you type column headers and rows directly, with no file or data source behind it.

**2. Use it for mapping tables, not raw data.** Enter Data isn't meant for your actual fact data — that should come from a real source so it refreshes properly. It's meant for small, static lookup tables you control yourself: a five-row table mapping `RegionCode` to `RegionName`, or a `StatusColor` table pairing `"On Track"` with a hex code for conditional formatting. These rarely change, so typing them once is faster than building a Power Query step to generate them.

**3. Relate it to your model like any other table.** Once the table exists, go to **Model view** and drag a relationship from your fact table's matching column to the new lookup table's key column, just as you would with an imported dimension table. A `DAX LOOKUPVALUE` or a plain relationship both work — the relationship is usually cleaner for repeated use across visuals.

**4. Know what happens when you need to change it.** A table created with Enter Data still shows up in Power Query as a step called "Source" with hardcoded values. To edit it later, open the Power Query Editor, select that query, and click the small grid icon in the top-left of the preview pane — it reopens the same editable grid you started with, so you're not stuck rewriting M code to fix a typo.

**5. Watch the one real limitation.** Enter Data tables are baked into the `.pbix` file itself, not refreshed from anywhere. That's the whole appeal for small static lookups, but it also means they won't pick up changes automatically — if a mapping needs to change often (new regions get added monthly, say), it belongs in a real source table instead, not here.

**6. Use it to prototype before building the real thing.** Enter Data is also handy for mocking up a table's shape before you've connected a real source — type a few sample rows with the right column names and types, build your measures and visuals against it, then swap in the real data source later without changing downstream DAX.

It's a small feature, but it removes a surprisingly common bit of friction: not every reference table deserves a spreadsheet, a OneDrive link, and a scheduled refresh just to exist.
