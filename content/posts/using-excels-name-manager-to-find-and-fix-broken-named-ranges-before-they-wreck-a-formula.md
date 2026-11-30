---
title: "Using Excel's Name Manager to Find and Fix Broken Named Ranges Before They Wreck a Formula"
date: "2026-11-30"
tags: ["excel", "formulas", "troubleshooting"]
excerpt: "Name Manager is the control panel for every defined name in a workbook — most people only open it once to create a name and never come back to audit it."
---

Named ranges make formulas readable, but a workbook that's been edited for months tends to accumulate names that point nowhere useful — a sheet got deleted, a range got cut and re-pasted somewhere else, or two people created the same name with different scopes without realizing it. Name Manager (`Formulas → Name Manager`, or the shortcut `Ctrl+F3`) is where you go to see and clean up all of that at once, instead of chasing `#REF!` errors formula by formula.

**1. Open it with `Ctrl+F3`, not just the one time you created a name.** Most people meet Name Manager once, when they're naming a range for the first time, and never open it again. Treat it as a maintenance tool: anytime a workbook starts throwing unexplained errors, Name Manager is the first place to check what names actually exist and what they resolve to.

**2. Scan the "Refers To" column for anything showing `#REF!`.** That's a named range whose underlying cells were deleted — usually because a sheet got removed or a row/column range got cut rather than just cleared. The name still exists and formulas can still reference it, but it will always return an error until you fix or delete it.

**3. Check the Scope column before assuming a name is workbook-wide.** A name can be scoped to a single worksheet, which means the exact same name can exist multiple times in one workbook pointing at completely different ranges. If a formula is pulling the wrong data after you copied a sheet, a scope collision is a common cause — Name Manager is the only place that shows you both copies side by side.

**4. Use the Filter dropdown to jump straight to "Names with Errors."** Instead of scrolling through every name in a large workbook, Name Manager's built-in filter narrows the list to just the broken ones, which is faster than eyeballing the Refers To column on a long list.

**5. Deleting a broken name doesn't fix the formulas that used it — it just stops things from getting worse.** A formula like `=SUM(RegionTotals)` that's already showing `#REF!` will keep showing `#REF!` whether or not you delete the name `RegionTotals`. What deleting it prevents is someone else re-using that same dead name later and assuming it still works.

**6. Before deleting a name, find out which formulas actually reference it.** `FORMULATEXT` lets you check a specific cell's formula text as a string, which you can then search for the name:

```excel
=ISNUMBER(SEARCH("RegionTotals", FORMULATEXT(A1)))
```

Running that across a range (or dragging it down a helper column next to your data) flags every cell whose formula mentions the name, so you know exactly what breaks before you remove anything.

**7. Renaming in Name Manager updates every formula that uses it, automatically.** This is the one place a rename is actually safe — change a name here and Excel rewrites every formula reference to match, which makes Name Manager a decent lightweight refactoring tool when a name has outgrown its original label (`Q1Sales` that now covers the whole year, for instance).

A workbook with a handful of named ranges rarely needs this. One that's been passed between several people for a year, with sheets added and removed along the way, almost always has at least one dead name sitting in it — and Name Manager is the only view that shows you all of them in one place instead of one `#REF!` at a time.
