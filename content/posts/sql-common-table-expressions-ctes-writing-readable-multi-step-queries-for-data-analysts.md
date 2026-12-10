---
title: "SQL Common Table Expressions (CTEs): Writing Readable Multi-Step Queries for Data Analysts"
date: "2026-12-10"
tags: ["sql", "web-development", "data-analysis", "beginner"]
excerpt: "How WITH-clause CTEs break a tangled multi-step SQL query into named, readable stages instead of a wall of nested subqueries."
---

Once a query needs more than one transformation step — filter, then aggregate, then join the result to something else — nested subqueries get hard to read fast, because you end up reading from the inside out. A Common Table Expression, written with a `WITH` clause, lets you name each step and read the query top to bottom instead.

**1. The basic shape.** A CTE is a temporary, named result set that exists only for the duration of one query. You define it with `WITH name AS (...)`, then reference `name` in the query that follows as if it were a real table.

```sql
WITH monthly_sales AS (
  SELECT
    region,
    DATE_TRUNC('month', order_date) AS month,
    SUM(revenue) AS total_revenue
  FROM orders
  GROUP BY region, DATE_TRUNC('month', order_date)
)
SELECT region, month, total_revenue
FROM monthly_sales
WHERE total_revenue > 50000;
```

Compare that to the equivalent nested subquery, where the aggregation gets buried inside a `FROM (...)` clause and you have to scroll to the middle of the query to see what's actually being grouped.

**2. Chain multiple CTEs to build a pipeline.** This is where CTEs earn their keep over subqueries — you can define several, each building on the last, separated by commas:

```sql
WITH monthly_sales AS (
  SELECT region, DATE_TRUNC('month', order_date) AS month, SUM(revenue) AS total_revenue
  FROM orders
  GROUP BY region, DATE_TRUNC('month', order_date)
),
region_avg AS (
  SELECT region, AVG(total_revenue) AS avg_monthly_revenue
  FROM monthly_sales
  GROUP BY region
)
SELECT m.region, m.month, m.total_revenue, r.avg_monthly_revenue
FROM monthly_sales m
JOIN region_avg r ON m.region = r.region
WHERE m.total_revenue > r.avg_monthly_revenue;
```

Each named block reads like a sentence describing what it does, and you can test `monthly_sales` on its own by running just that block with a plain `SELECT * FROM monthly_sales` swapped in temporarily — something you can't do with a subquery without copy-pasting it out.

**3. Use a recursive CTE for hierarchical data.** Adding `RECURSIVE` (or just `WITH` in SQL Server, which doesn't require the keyword) lets a CTE reference itself, which is exactly what you need for an org chart, a category tree, or a bill-of-materials structure where rows point to their own parent:

```sql
WITH RECURSIVE org_chart AS (
  SELECT employee_id, manager_id, name, 1 AS level
  FROM employees
  WHERE manager_id IS NULL
  UNION ALL
  SELECT e.employee_id, e.manager_id, e.name, oc.level + 1
  FROM employees e
  JOIN org_chart oc ON e.manager_id = oc.employee_id
)
SELECT * FROM org_chart ORDER BY level;
```

**4. Know what a CTE isn't.** It's not a materialized temp table and, in most databases, it's not automatically cached — reference the same CTE three times in one query and some engines (Postgres before version 12, for one) will recompute it each time. If a CTE's result is large and reused heavily, a real temp table or indexed view is the better tool; CTEs are for readability, not performance.

**5. Reach for a CTE whenever a subquery needs a name to make sense.** If you catch yourself writing a comment like `-- this subquery gets monthly totals` above a nested `FROM (...)`, that's the signal to pull it out into a CTE and let `monthly_sales` say it for you instead.

Once you're comfortable with window functions and joins, CTEs are the next tool that changes how your queries read — not by doing anything a subquery can't, but by letting you name every intermediate step so the final `SELECT` describes the answer, not the plumbing.
