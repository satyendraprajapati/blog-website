---
title: "Building a Marimekko (Variable-Width Column) Chart Natively in PowerPoint to Show Two Dimensions of Data at Once"
date: "2026-12-16"
tags: ["powerpoint", "data-visualization", "charts"]
excerpt: "A Marimekko chart encodes both share-of-total and segment size in one view, and you can fake one convincingly in PowerPoint with nothing but stacked bars and careful column widths."
---

Most charts show one dimension well — a bar chart shows size, a 100% stacked bar shows composition. A Marimekko (or "Mekko") chart shows both at once: column *width* represents one variable (say, market size per region) and the stacked segments inside each column represent a second variable (say, each product's share within that region). It's a favorite in market-sizing and portfolio decks because it packs two stories into one slide without forcing the audience to flip between charts. PowerPoint has no Mekko chart type built in, but you can construct one convincingly with plain stacked bars.

**1. Do the width math in your data source first, not in PowerPoint.** A Marimekko's column widths need to be proportional to each category's total (region revenue, segment headcount, whatever your "size" variable is). Calculate each category's percent of the grand total in Excel, then convert that into a cumulative starting position — this is the layout math PowerPoint can't do for you, so get it right before you touch a slide.

**2. Build it as one 100% stacked bar chart, not separate columns.** Insert a single stacked bar chart where each "category" on the axis is actually a product/segment, and use the cumulative offsets from step 1, placed as invisible "spacer" series, to push each column to its correct horizontal position. It's a trick — you're using a stacked *column* chart's series to fake variable-width columns — but it keeps everything as one editable chart object instead of dozens of loose rectangles.

**3. Alternatively, skip the chart engine entirely and use shapes.** For a one-off deck, it's often faster to draw each column as a set of stacked rectangles directly, using the Format Shape pane to set exact widths (in inches, calculated from your percentages) and heights (matching each segment's share). This loses chart-data-linking, but it's far easier to get pixel-perfect and to label cleanly — a reasonable tradeoff for a single executive slide that won't be rebuilt often.

**4. Label width and height separately, not just the segment value.** The whole point of a Mekko is that a reader can see *two* numbers per segment: how big the column is (hover or label it along the top) and how big the segment is within it (label inside the segment as before). If you only label segment values, you've built an ordinary stacked bar chart that happens to have uneven widths — and most viewers will miss the width dimension entirely unless you call it out.

**5. Add axis labels under each column showing the total.** Because column width maps to a number people can't easily read off a ruler, put the underlying total (e.g., "$4.2M") in a text box beneath each column. This single addition does more to make the chart legible than any amount of color or shading — without it, most audiences will just see "some columns are wider" and not know by how much.

**6. Keep it to 4–6 columns.** A Marimekko's whole value is comparing relative sizes and compositions side by side; past six or seven columns, the width differences get too subtle to read and the chart collapses into visual noise. If you have more categories than that, group the smallest into an "Other" column first.

A Marimekko chart is more setup work than almost anything else in this series, but for the one slide in a deck where both "how big" and "what's inside it" genuinely matter together, it earns that effort back by replacing two separate charts — and two separate slides — with one.
