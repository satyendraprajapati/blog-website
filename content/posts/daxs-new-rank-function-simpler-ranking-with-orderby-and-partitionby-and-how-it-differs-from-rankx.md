---
title: "DAX's New RANK Function: Simpler Ranking With ORDERBY and PARTITIONBY (and How It Differs From RANKX)"
date: "2026-12-15"
tags: ["power-bi", "dax", "ranking"]
excerpt: "Power BI's newer RANK function ranks rows with ORDERBY and PARTITIONBY instead of a table expression, and it changes how ties are handled by default."
---

If you learned ranking in DAX through `RANKX`, you had to wrap a table expression and an ordering expression around the thing you were actually trying to rank. Power BI's newer `RANK` function — part of the same family of window functions as `OFFSET`, `INDEX`, and `WINDOW` — skips that, taking an `ORDERBY` and an optional `PARTITIONBY` directly. It's not a replacement for `RANKX` in every case, but for a lot of everyday ranking it reads far more clearly.

**1. Start with the basic syntax.** `RANK` ranks the current row within the current context, based on an ordering you give it:

```dax
Sales Rank =
RANK(
    ORDERBY([Total Sales], DESC)
)
```

That measure, dropped into a table visual with Product on the rows, ranks each product by its own sales — no `ALL()`, no table argument, no second measure reference. `RANKX` would need something closer to `RANKX(ALL(Products[Product]), [Total Sales])` to achieve the same result.

**2. Reach for `PARTITIONBY` instead of a filtered table argument.** The place `RANKX` gets genuinely awkward is ranking within groups — ranking each product within its own category, for example. With `RANKX` you build that by combining `ALLEXCEPT` or a filtered table expression with the ranking table argument. `RANK` takes a `PARTITIONBY` clause directly:

```dax
Rank Within Category =
RANK(
    ORDERBY([Total Sales], DESC),
    PARTITIONBY(Products[Category])
)
```

Each product now ranks against only the other products sharing its category, restarting at 1 for every category, without a second function wrapped around the ranking logic.

**3. Know that `RANK`'s default tie-handling isn't the same as `RANKX`'s.** `RANKX` defaults to giving tied values the same rank and then skipping the next rank number (so two rows tied for 2nd push the next row to 4th — standard competition ranking). `RANK` defaults the same way, but it exposes the choice explicitly through an optional ties-handling argument, where you can ask for dense ranking (tied rows share a rank and the next row simply continues at the following number, with no gap) instead of skipping. If a report's "rank 3 of 12" labels need to stay gap-free even when there are ties, this is the setting that controls it — `RANKX` can't do dense ranking at all without a separate workaround measure.

**4. Use `ORDERBY` with multiple columns for tiebreaks.** A single sort column leaves ties exactly tied; adding a second `ORDERBY` argument breaks them deterministically instead of leaving rank order to depend on whatever order the storage engine happens to return rows in:

```dax
Rep Rank =
RANK(
    ORDERBY([Total Sales], DESC, [Deal Count], DESC)
)
```

Reps tied on sales now rank by deal count as the tiebreaker, which is more work to express correctly with `RANKX`.

**5. Don't drop `RANKX` entirely — it still wins for measure-based ranking logic that isn't a straight column sort.** `RANK` evaluates its `ORDERBY` expression directly in the current filter context, which covers most visual-level ranking cleanly. But if you need to rank by a complex, multi-step DAX calculation that itself depends on variables or nested `CALCULATE` logic layered several measures deep, `RANKX`'s explicit table-and-expression arguments still give you more room to construct that logic. Treat `RANK` as the right default for "rank this by that column, optionally within groups" and keep `RANKX` for ranking by a measure whose logic doesn't reduce to a single ordering expression.

For the common case — a leaderboard, a top-performers table, or a rank column inside a matrix — `RANK` cuts out the table-argument ceremony `RANKX` always needed, and `PARTITIONBY` makes "rank within group" a one-line ask instead of a second nested function.
