---
title: "Using QUARTILE and PERCENTRANK to Rank and Segment Performance Data in Excel"
date: "2026-12-30"
tags: ["excel", "formulas", "statistics", "data-analysis"]
excerpt: "QUARTILE and PERCENTRANK turn a flat list of scores into tiers and rankings, which is a faster and more defensible way to segment performance than eyeballing a sorted column."
---

Averages hide the spread, and a plain sort tells you order but not how far apart anyone actually is. When you need to split salespeople, stores, or SKUs into tiers — or tell someone exactly how their number compares to everyone else's — `QUARTILE` and `PERCENTRANK` do that without a single manual cutoff.

**1. `QUARTILE.INC` finds the cutoff points that split your data into four groups.** Feed it a range and a quartile number (0–4), and it returns the value at that boundary.

```excel
=QUARTILE.INC(Sales[Revenue], 3)
```

That returns the 75th-percentile revenue figure — anyone above it is in your top quarter. Run it for 1, 2, and 3 to get all three internal cutoffs, then use `IFS` to assign a label:

```excel
=IFS(
  B2>=QUARTILE.INC($B$2:$B$200,3), "Top 25%",
  B2>=QUARTILE.INC($B$2:$B$200,2), "Upper Mid",
  B2>=QUARTILE.INC($B$2:$B$200,1), "Lower Mid",
  TRUE, "Bottom 25%"
)
```

**2. `QUARTILE.EXC` is the stricter sibling, and it matters more than the name suggests.** `QUARTILE.INC` includes the endpoints of your data in the calculation; `QUARTILE.EXC` excludes them, which changes the cutoff slightly — more noticeably on small datasets. If a report you inherited shows quartile boundaries that don't match what you calculate, check which variant was used before assuming someone made an error.

**3. `PERCENTRANK.INC` tells you exactly where one value sits, as a percentage, instead of a bucket.** This is the better choice when a stakeholder asks "how does my region compare" and a quartile label feels too coarse.

```excel
=PERCENTRANK.INC(Sales[Revenue], B2, 2)
```

The third argument controls decimal precision — `2` gives you a result like `0.87`, meaning that store outsold 87% of the others in the range. It reads better in a one-on-one conversation than "you're in the top quartile," because it doesn't lump the top 5% and the top 24% together.

**4. Use `QUARTILE` for grouping, `PERCENTRANK` for individual standing — not both for the same question.** They answer different things: quartiles are for building a tier column you'll filter or color-code across a whole table; `PERCENTRANK` is for a single cell that answers "where does this one number rank." Mixing them (labeling everyone by quartile, then also quoting each person's exact percentile) usually just adds noise to a slide.

**5. Watch what ties do to both functions.** If several rows share the exact same value, `PERCENTRANK` gives them the same score, which is correct — but it can make a tier boundary feel arbitrary when two reps with identical revenue land on opposite sides of a quartile cutoff purely because of row order in a tiebreaker. Add a secondary sort key (like units sold) before you finalize tier assignments if ties are common in your data.

**6. Build the tier labels once, in a helper column, and have everything else reference them.** A PivotTable grouped by a `QUARTILE`-derived tier column is far easier to maintain than a PivotTable with four manually typed numeric ranges — when new rows get added, the tier recalculates automatically instead of needing someone to remember to update a filter.

Neither function is exotic, but together they replace a surprising amount of ad hoc "sort it and eyeball the top chunk" analysis with something you can point to and explain in one sentence.
