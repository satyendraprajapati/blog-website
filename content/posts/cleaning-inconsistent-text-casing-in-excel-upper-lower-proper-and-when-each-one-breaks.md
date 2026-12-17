---
title: "Cleaning Inconsistent Text Casing in Excel: UPPER, LOWER, PROPER, and When Each One Breaks"
date: "2026-12-17"
tags: ["excel", "data-cleaning", "beginner"]
excerpt: "UPPER, LOWER, and PROPER fix most casing inconsistencies in imported data, but PROPER's naive word-by-word logic mangles names and codes in predictable ways worth knowing before you trust it."
---

A list of customer names typed by three different people, or exported from three different systems, rarely shares one casing convention. Some rows are ALL CAPS, some are lowercase, some are a mix — and that inconsistency breaks exact-match lookups and makes `COUNTIF`-based duplicate checks miss rows that are really the same value. Excel's three casing functions fix most of it in one formula, as long as you know where they fall short.

**1. `UPPER` forces everything to capitals.** It's the right choice for codes, SKUs, and IDs you want to standardize before comparing — "ab-102" and "AB-102" should match, and `UPPER` makes sure they do.
```excel
=UPPER(A2)
```

**2. `LOWER` forces everything to lowercase.** Email addresses and URLs are the classic case: they're not case-sensitive in practice, but a text match in Excel is, so normalizing both sides to lowercase before comparing avoids silent mismatches.
```excel
=LOWER(A2)
```

**3. `PROPER` capitalizes the first letter of every word.** It's the one analysts reach for on customer or employee names, turning "JANE smith" into "Jane Smith" in one step.
```excel
=PROPER(A2)
```

**4. `PROPER` doesn't know a name from a sentence — it capitalizes after every space and apostrophe, no exceptions.** "o'brien" becomes "O'Brien," which looks right, but "mcdonald's" becomes "Mcdonald'S" and "3m company" becomes "3M Company" only by coincidence. There's no built-in fix for this; the practical move is spot-checking the result on a sample of real names before you commit it, and manually correcting the handful of surnames — O'Brien-style apostrophes, Mc/Mac prefixes, suffixes like "Jr" — that a word-by-word rule can't guess correctly.

**5. Wrap the result to stop it from drifting back.** `PROPER(A2)` as a formula recalculates correctly every time, but if you paste the output as a new value, make sure it's **Paste Special → Values** over the original column (or a new one) — otherwise you end up with two columns that look identical today and quietly diverge the next time someone edits the source.
```excel
=PROPER(TRIM(A2))
```
Wrapping with `TRIM` first also removes stray leading or trailing spaces that often ride along with casing problems in imported data, so the cleanup happens in one pass instead of two.

**6. None of the three touches numbers, dates, or punctuation, which matters when a column mixes text and codes.** `UPPER("Region-3")` returns `"REGION-3"` — the digit is untouched — so these functions are safe to apply broadly across a column without worrying about corrupting anything that isn't a letter.

Casing problems are easy to miss in a quick glance at a spreadsheet and easy to feel in a `VLOOKUP` or `COUNTIF` that should match and doesn't. Running the relevant function once during cleanup, and converting it to values afterward, is cheaper than debugging a dozen failed lookups later.
