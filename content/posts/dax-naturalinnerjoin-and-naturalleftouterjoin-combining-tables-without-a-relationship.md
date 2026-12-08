---
title: "DAX's NATURALINNERJOIN and NATURALLEFTOUTERJOIN: Combining Tables Without a Relationship"
date: "2026-12-08"
tags: ["power-bi", "dax", "data-modeling"]
excerpt: "Two lesser-known table functions join two tables on their matching column names inside a single measure or calculated table, without touching the model's relationships."
---

Most table-combining in Power BI happens one of two ways: a relationship joins tables permanently in the model, or Power Query merges them before the data ever loads. Both are the right tool most of the time. But occasionally you need a join that exists only inside one calculation — a quick lookup against a disconnected table, or a comparison that shouldn't become a permanent relationship cluttering the model diagram. `NATURALINNERJOIN` and `NATURALLEFTOUTERJOIN` do exactly that, joining two tables by matching column names rather than a defined relationship.

**1. They join on column name, not column position.** Unlike `UNION` or `INTERSECT`, which match columns by position and ignore their names, these two functions find columns with identical names in both tables and join on those. That means the two tables need at least one column sharing an exact name — including case — or the function throws an error instead of guessing.

**2. `NATURALINNERJOIN` keeps only matching rows from both sides.** It behaves like a SQL inner join: rows from the first table that have no match in the second are dropped entirely.

```dax
Orders With Region =
NATURALINNERJOIN(
    'Orders',
    SELECTCOLUMNS('Store Lookup', "StoreID", 'Store Lookup'[StoreID], "Region", 'Store Lookup'[Region])
)
```

**3. `NATURALLEFTOUTERJOIN` keeps every row from the first table, matched or not.** Rows from `Orders` with no corresponding `StoreID` in the lookup table still appear, just with blank values in the columns that would have come from the second table — the DAX equivalent of a left join.

```dax
Orders With Region (All Rows) =
NATURALLEFTOUTERJOIN(
    'Orders',
    SELECTCOLUMNS('Store Lookup', "StoreID", 'Store Lookup'[StoreID], "Region", 'Store Lookup'[Region])
)
```

**4. The matching columns have to be an exact structural match, not just related.** Both functions require every shared column name between the two tables to represent the same join key — if `Orders` and `Store Lookup` happened to both contain an unrelated column called `Notes`, the function would try to match on that too, which usually breaks the join. In practice this means reaching for `SELECTCOLUMNS` first to trim the second table down to just the key column plus whatever you actually want pulled across, exactly as in the examples above.

**5. Use these for a disconnected table, not a replacement for a real relationship.** If `Store Lookup` is sitting in your model with an active relationship to `Orders` already, `RELATED` is simpler and faster for pulling a field across. These join functions earn their place when the second table is intentionally disconnected — a what-if parameter table, a manually entered mapping table, or a table pulled in just for one calculated table that shouldn't affect filtering anywhere else in the report.

**6. They return a table, so wrap the result for a scalar measure.** On their own, both functions produce a calculated table — useful for a drill-through page or a dedicated query, but not something you can drop on a card visual. Wrap the call in `COUNTROWS`, or feed it into `SUMX`, to turn the joined result into a single number.

**7. Know when a merge in Power Query is still the better call.** For anything that should be a permanent, reusable part of the model — a lookup every report page needs — doing it once in Power Query or via a proper relationship is faster to maintain than rebuilding the same `NATURALLEFTOUTERJOIN` inside every measure that needs it. These functions are for the one-off case: a comparison or enrichment that belongs to a single calculation, not the whole model.

They're not functions you'll reach for often, but when a lookup genuinely needs to stay scoped to one measure instead of reshaping the data model, they do the job without leaving a new relationship behind that someone else has to explain later.
