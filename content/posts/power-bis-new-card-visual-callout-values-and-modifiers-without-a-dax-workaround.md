---
title: "Power BI's New Card Visual: Callout Values and Modifiers Without a DAX Workaround"
date: "2026-12-21"
tags: ["power-bi", "data-visualization", "beginner"]
excerpt: "The redesigned Card visual replaces the old single-number tile with a layout of callout value, label, and up to four smaller modifier fields -- covering a lot of what analysts used to fake with multiple cards or a KPI visual."
---

The original Card visual in Power BI did one thing: show a number, big, with a label underneath. If you wanted a comparison figure, a percentage change, or a unit label next to it, you either stacked several Card visuals and lined them up by hand, or reached for the KPI visual and accepted its trend sparkline whether you wanted one or not. The **new Card visual** — the redesigned version Power BI now adds by default — covers that gap directly, with a structured layout instead of a single lonely number.

**1. Add it like the old one, but notice the formatting pane looks different.** Drag a measure into a new Card visual from the Visualizations pane, and the field well is the same single "Data values" bucket you remember. The difference shows up once you open **Format visual** — there's now a dedicated "Callout value" section, plus separate sections for a label and for up to four "modifiers."

**2. The callout value is the headline number, styled independently of everything else.** Font size, color, and even a prefix or suffix (like `$` or `%`) are set here without touching the rest of the card's text — previously you'd fake this by overlapping a text box on top of the old Card visual, which broke the moment the card resized.

**3. Modifiers are small secondary values placed around the main number.** Add a second measure as a modifier — say, a prior-period figure or a variance — and it renders as a smaller value with its own optional icon, positioned above, below, or beside the callout value depending on the layout option you pick. This is the piece that used to require three separate cards lined up with manual alignment guides.

```dax
Revenue vs LY % =
DIVIDE([Total Revenue], [Total Revenue LY]) - 1
```

A measure like this is a natural fit for a modifier slot — the callout shows `Total Revenue`, and the modifier shows this percentage change right next to it, with conditional color handled by the modifier's own formatting options rather than a separate rule.

**4. Modifier icons can respond to the value automatically.** In the modifier's formatting options, there's a built-in "directional" icon style — an up or down arrow that flips based on whether the modifier value is positive or negative, the same automatic behavior the KPI visual applies to its trend, but available here without needing a trend axis field at all.

**5. Use it instead of the KPI visual when you don't have — or don't want — a trend axis.** The KPI visual requires a date field to draw its sparkline; skip that field and the visual looks incomplete. The new Card visual has no such requirement, so for a single current-period number with a comparison figure and nothing to chart over time, it's the simpler native option.

**6. It still isn't a replacement for a multi-metric scorecard.** Like its predecessor, one Card visual is built around one primary number. For a row of KPIs with individual targets and trends, the KPI visual or a small multiples layout of several visuals side by side is still the better fit — the new Card visual's win is specifically for the "one number plus a little context" case that used to need workarounds.

It's a quiet upgrade compared to flashier features, but it removes one of the more common reasons analysts built custom layouts just to show a number with a comparison next to it — a job the Card visual can now do on its own.
