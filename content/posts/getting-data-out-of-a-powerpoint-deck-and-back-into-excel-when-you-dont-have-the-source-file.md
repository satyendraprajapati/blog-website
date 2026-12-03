---
title: "Getting Data Out of a PowerPoint Deck and Back Into Excel When You Don't Have the Source File"
date: "2026-12-03"
tags: ["powerpoint", "excel", "beginner"]
excerpt: "When you inherit a deck without its source workbook, PowerPoint still gives you a few reliable ways to recover the numbers behind a table or chart."
---

A deck lands in your inbox, the numbers in it are exactly what you need, and the workbook it came from is nowhere to be found. Before you resign yourself to retyping everything by hand, it's worth checking what PowerPoint can actually hand back — the answer depends on how that data got onto the slide in the first place.

**1. Check File > Info > Edit Links to Files before you extract anything.** If the table or chart was ever linked rather than pasted as a static image, this panel lists the original workbook's file path, even if the link is now broken because the file moved or the deck changed computers. That path is often the fastest way to actually find the real source file instead of reconstructing it from scratch — worth ten seconds of checking before you commit to any of the methods below.

**2. A native PowerPoint table copies straight into Excel as real values.** Select the table, copy it, and paste into a worksheet — PowerPoint tables are built from the same grid structure Excel and Word tables use, so the paste lands as an actual range of cells, not an image. Use **Paste Special > Keep Text Only** if the table's fonts and colors fight with your workbook's formatting on the way in.

**3. A native chart has its underlying data sitting inside the file, even without the original workbook.** Right-click the chart and choose **Edit Data**. PowerPoint opens a small embedded worksheet — not the original source, but a snapshot of the exact numbers the chart was built from — and you can select and copy straight out of that window into your own workbook. This works because every native PowerPoint chart carries a copy of its data with it; it's only charts pasted in as pictures that don't have this option.

**4. A picture of a table or dashboard has no live data to extract — but it isn't a dead end.** If someone pasted a screenshot instead of a real table or chart, right-clicking it won't offer Edit Data because there's nothing structured underneath. Excel's own **Insert Data from Picture** feature (under the Data tab or the Excel mobile app) can read a screenshot like that and convert it back into real cells, which beats retyping a long table by hand even though you'll want to double-check a few rows for OCR mistakes, especially with decimals and dates.

**5. Numbers sitting inside a text box or SmartArt diagram usually just need retyping.** There's no structured data behind either one — a text box is a string of characters, and SmartArt stores its labels as shape text, not as a table. For a handful of values this is faster than hunting for any kind of export option; it only becomes worth automating if you're pulling the same handful of numbers out of dozens of similar slides.

**6. Once the numbers are back in Excel, treat them as a fresh source, not a restored one.** A value copied out of a chart's embedded worksheet or OCR'd from a picture carries no formulas, no formatting rules, and no connection back to wherever the original analysis lived — rebuild totals and checks against the new range rather than assuming anything beyond the raw numbers survived the trip.

None of these get you back to the original, fully-formulated workbook — but between the embedded chart data, a straight table copy, and Data from Picture as the fallback, you can usually recover the actual numbers without retyping a full report by hand.
