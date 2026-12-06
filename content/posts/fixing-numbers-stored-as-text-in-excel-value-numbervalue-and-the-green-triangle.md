---
title: "Fixing Numbers Stored as Text in Excel: VALUE, NUMBERVALUE, and the Green Triangle"
date: "2026-12-06"
tags: ["excel", "data-cleaning", "beginner"]
excerpt: "Why SUM returns 0 or #VALUE! on a column that looks like numbers, and the three ways to actually convert text-formatted numbers back into math-ready values in Excel."
---

A column lands in Excel from a CSV export or a copy-paste out of a web page, the numbers line up neatly on the left instead of the right, and `SUM` either returns `0` or ignores half the rows. Nothing looks wrong until you try to calculate with it — the numbers are stored as text, not as numbers, and Excel won't silently convert them for you in a formula.

**1. Spot it with the green triangle and left-alignment, not just a guess.** A small green triangle in the corner of a cell, with a warning icon that reads "Number Stored as Text," is Excel telling you directly. The more reliable visual tell is alignment: real numbers right-align by default, text left-aligns — a column of numbers hugging the left edge of their cells is almost always text underneath.

**2. Confirm it with `ISNUMBER` before you fix anything.** Don't assume every suspicious-looking cell has the same problem — mixed imports sometimes have a blend of real numbers and text look-alikes in the same column.
```excel
=ISNUMBER(A2)
```
`FALSE` confirms the cell is text wearing a number's clothes. Running this down a whole column before converting saves you from "fixing" cells that were already fine.

**3. Convert with `VALUE` for plain numbers.** `VALUE` parses a text string that represents a number and returns the actual numeric value, ready for `SUM`, `AVERAGE`, or any math.
```excel
=VALUE(A2)
```
It also handles numbers wrapped in common formatting like currency symbols or percent signs, stripping them during the conversion.

**4. Reach for `NUMBERVALUE` when regional formatting is the actual problem.** A file exported from a system using commas as decimal separators (`1.234,56` instead of `1,234.56`) will make plain `VALUE` misread or error out, because it assumes your locale's own separators. `NUMBERVALUE` lets you specify the decimal and group separators explicitly, so the conversion matches the source format instead of your system's.
```excel
=NUMBERVALUE(A2, ",", ".")
```
This is the fix worth knowing specifically because it's the one `VALUE` can't do on its own, and it comes up constantly with data exported from European systems.

**5. Use the old-school Paste Special "multiply by 1" trick for a whole column at once.** Put the number `1` in any empty cell, copy it, select the text-formatted range, and use Paste Special → Values → Multiply. Excel forces the arithmetic, which converts every text cell in the selection to a real number in place — no formulas, no helper column, and nothing left to clean up afterward. It's the fastest option when you just want the range fixed once and don't need a live formula.

**6. Let Excel do it for you with the error-checking flag.** Select the whole range, click the warning icon that appears, and choose "Convert to Number." It does the exact same thing as the multiply trick in one click, provided Excel's error checking has actually flagged the cells — which it doesn't always do on data pasted in from certain sources, so don't rely on the icon showing up as your only signal that a problem exists.

**7. Watch for the reverse problem when you're building a report, not cleaning one.** Account numbers, zip codes with leading zeros, and SKU codes are often numbers you specifically want stored as text, since converting `"00482"` to a real number drops the leading zeros permanently. Before converting a whole column out of habit, check whether the field is actually meant to be an identifier rather than something you'll ever do math on.

Numbers-as-text is one of the most common reasons a seemingly correct formula returns a wrong or blank result, and it's almost always invisible until you go looking for the triangle, the alignment, or an `ISNUMBER` check.
