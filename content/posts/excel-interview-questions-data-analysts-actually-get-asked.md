---
title: "Excel Interview Questions Data Analysts Actually Get Asked (and How to Answer Them)"
date: "2026-12-24"
tags: ["excel", "career", "beginner"]
excerpt: "The conceptual Excel questions that come up in data analyst interviews more often than any specific formula syntax."
---

Most Excel interview prep focuses on memorizing formula syntax, but interviewers usually care more about whether you understand *why* you'd reach for one tool over another. Here are the questions that come up again and again, and what a strong answer actually sounds like.

**1. "Walk me through how you'd find duplicate records in a dataset."** The weak answer is "I'd use Conditional Formatting." The strong answer explains the tradeoff: Conditional Formatting is fast for a visual scan on one column, but `COUNTIF` gives you a number you can filter on, and if duplicates span multiple columns you need a concatenated key or the Remove Duplicates tool — and you'd mention that Remove Duplicates is destructive, so you'd work on a copy first.

**2. "What's the difference between a formula and a function?"** A surprising number of candidates blank on this. A function is a built-in operation like `SUM` or `XLOOKUP`; a formula is the full expression in the cell, which can combine multiple functions, operators, and references. It's a basic distinction, but it signals whether you actually understand the building blocks or just pattern-match syntax.

**3. "When would you use a PivotTable instead of formulas, and vice versa?"** PivotTables win for fast, flexible aggregation when the question might change — you can drag fields around instead of rewriting formulas. Formulas win when you need the result to live inline with other data, feed into a chart that updates automatically, or when the output needs a fixed, predictable shape that won't shift if someone changes the pivot's layout.

**4. "How do you make sure a report doesn't break when someone adds a new row?"** This is really a question about structured references. Using an Excel Table (`Ctrl+T`) instead of a raw range means formulas like `=SUM(Sales[Revenue])` automatically expand as rows are added — nothing to drag down, nothing to forget.

```excel
=SUMIFS(Sales[Revenue], Sales[Region], "West")
```

**5. "What's a time you had to clean messy data before you could analyze it?"** Interviewers want a specific story, not a general claim. Mention a real problem — inconsistent text casing, numbers stored as text, trailing spaces from a copy-paste export — and the specific fix, even briefly. It proves you've actually hit the unglamorous part of the job, which is most of it.

**6. "What's wrong with VLOOKUP, and would you still use it?"** The expected answer is that `VLOOKUP` only looks rightward from the key column and breaks silently if someone inserts a column. `XLOOKUP` or `INDEX`/`MATCH` fix both problems. But a thoughtful candidate adds: in a workbook that has to run on an older Excel version without `XLOOKUP`, `VLOOKUP` is still the practical choice — knowing the constraint matters as much as knowing the better function.

**7. "How would you explain a pivot table to someone who's never used Excel?"** This tests communication, not Excel knowledge — a skill that matters more in the actual job than any formula. A clean answer: "It's a tool that takes a long list of records and lets you summarize it by any category, without writing a single formula."

None of these questions have one memorized "correct" answer. What they're really testing is whether you understand the tradeoffs well enough to explain your reasoning out loud — which is exactly what you'll be asked to do in the job itself.
