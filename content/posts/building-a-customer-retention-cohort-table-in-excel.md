---
title: "Building a Customer Retention Cohort Table in Excel"
date: "2026-12-13"
tags: ["excel", "data-analysis", "intermediate"]
excerpt: "A step-by-step way to build a month-by-month retention cohort table in Excel using COUNTIFS and a Table of transaction dates, without any add-ins."
---

A cohort retention table answers one question analysts get asked constantly: "of the customers who signed up in a given month, how many are still active N months later?" It looks intimidating as a finished grid, but it's built from two derived columns and one formula repeated across a small range.

**Start with two columns you can derive, not look up.** From your raw transaction or login table, you need a `Cohort Month` (the month each customer first appeared) and an `Activity Month` (the month of each row's activity). Both come from the same date column:
```excel
=TEXT(MINIFS(Transactions[Date], Transactions[CustomerID], [@CustomerID]), "yyyy-mm")
```
That `MINIFS` finds each customer's earliest transaction date and formats it to a month — their cohort.

**Lay the grid out with cohorts down the rows and months-since-signup across the columns.** Row headers are each `Cohort Month` (Jan 2026, Feb 2026, ...), column headers are 0, 1, 2, 3... representing months after signup. Every cell answers "how many customers from this cohort were still active this many months later."

**Fill the grid with COUNTIFS, not a PivotTable.** A PivotTable can group by cohort, but it can't easily shift each row's columns relative to that row's own start month — that's the whole trick of a cohort table. A formula handles it directly:
```excel
=SUMPRODUCT((Transactions[CohortMonth]=$B5)*(Transactions[ActivityMonth]=EDATE($B5,C$4))/COUNTIFS(Transactions[CustomerID],Transactions[CustomerID],Transactions[CohortMonth],$B5,Transactions[ActivityMonth],EDATE($B5,C$4)))
```
Dividing by each customer's own row count keeps someone with three logins in the same month from being counted three times — you're counting distinct customers, not rows.

**Convert the raw counts to percentages against each cohort's starting size.** Divide every cell by the cohort's month-0 count (its total signups) so row 0 reads 100% straight across, and later columns show the retention curve dropping off. This percentage version is the one worth charting — raw counts compare cohort sizes, percentages compare retention behavior.

**Color the grid so the pattern reads without staring at numbers.** A three-color-scale conditional format (green at 100%, red near 0%) on just the percentage grid turns the table into a heatmap instantly. Diagonal bands of darker green usually mean a particular signup cohort is unusually sticky — something a column of numbers alone won't show you at a glance.

**Keep the cohort and activity-month formulas in helper columns, not inline.** Recomputing `MINIFS` and `EDATE` logic inside every grid cell makes the sheet slow and unreadable. Calculate `CohortMonth` and `ActivityMonth` once per transaction row in the source table, then reference those two columns everywhere else — the grid formulas stay short and the whole thing still recalculates fast on a few hundred thousand rows.

Once it's built, this is one of the few Excel deliverables that genuinely surprises stakeholders — a one-screen answer to "are we actually keeping the customers we're acquiring," built entirely from formulas you already know.
