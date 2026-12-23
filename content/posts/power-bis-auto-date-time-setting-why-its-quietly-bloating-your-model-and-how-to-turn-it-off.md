---
title: "Power BI's Auto Date/Time Setting: Why It's Quietly Bloating Your Model (and How to Turn It Off)"
date: "2026-12-23"
tags: ["power-bi", "data-modeling", "performance"]
excerpt: "Power BI secretly builds a hidden date table for every date column you import, and on a model with more than a couple of date fields that adds up fast — here's how to switch it off and what breaks if you do it carelessly."
---

Open the Model view on a Power BI file that's never had its defaults touched, and you'll often find hidden tables you never created. Every time you import a column with a Date or Date/Time data type, Power BI Desktop quietly builds an entire calendar table behind it — one per column, not one per model. A dataset with five date columns can end up with five invisible calendar tables, each adding rows and relationships your report never needed.

**1. Know what Auto Date/Time actually builds.** For every date column, Power BI generates a hidden table with a full set of year, quarter, month, and day hierarchy fields, plus a relationship wired back to your original column. This is what powers the little calendar drill-down arrow you see when you drag a date field straight onto a visual — it's convenient, but it's generated per column, silently, at file-open time.

**2. Check how many hidden tables you're already carrying.** In Model view, look for small calendar-icon tables you didn't create — they're usually named something like `DateTableTemplate_...` or `LocalDateTable_...`. Each one is a real table taking up memory and adding to refresh time, even though it never shows up in your table list by default.

**3. Turn it off globally so new files don't inherit the problem.** Go to `File → Options and Settings → Options → Current File → Data Load` (and separately under `Global` for every new file going forward) and uncheck "Auto date/time for new files." This stops Power BI from generating these tables for any date column you import from that point on — it does not retroactively remove ones already built into the current file.

**4. Clean up an existing file by unchecking it per file, then reloading.** Switching the per-file setting under the same Data Load tab and re-opening the file forces Power BI to drop the previously auto-generated tables. Do this before you build your own date table, not after — a stray relationship to a now-deleted hidden table is a confusing error to debug later.

**5. Replace it with one real, marked date table.** Build (or import) a single proper date table that covers every date field in your model, then use `Mark as Date Table` on it. Every date column should relate back to this one table instead of each getting its own hidden hierarchy — this is also what lets time-intelligence measures work correctly across all your date fields consistently, instead of each one quietly pulling from a different auto-generated calendar.

```dax
Measure = CALCULATE(SUM(Sales[Amount]), 'Date'[Year] = 2026)
```

That measure only behaves predictably if `'Date'` is the one real table every fact table's date column is related to — not a mix of your own table for some columns and auto-generated ones for others.

**6. Expect this to matter most on larger or DirectQuery models.** On a small import-mode file with one date column, the overhead is barely noticeable. On a model with several fact tables, each bringing their own date column, or on anything running DirectQuery where every extra table adds query complexity, the hidden calendars add up into real, measurable refresh and memory cost.

Auto Date/Time is a reasonable convenience for a five-minute exploratory file, but any model headed for production deserves one explicit date table instead of a silent one per column.
