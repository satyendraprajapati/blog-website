---
title: "Power BI's Scatter Chart Play Axis: Animating How a Metric Changes Over Time"
date: "2026-12-30"
tags: ["power-bi", "data-visualization", "charts"]
excerpt: "The Play Axis turns a static scatter chart into a frame-by-frame animation, so stakeholders can watch categories move across two metrics over time instead of comparing a grid of snapshots."
---

A scatter chart is good at showing the relationship between two numeric measures. Add a third field — time — to the Play Axis, and the same chart becomes a small animation where every category traces its own path across the plot as the period changes. It's one of the few genuinely interactive native visuals in Power BI, and most analysts never turn it on.

**1. Start with a scatter chart that already works as a static snapshot.** Put one measure on X-axis, one on Y-axis, and a category (region, product, rep) on Legend or Details. If the relationship between the two measures isn't meaningful on its own — say, revenue versus headcount for your stores — the animation won't fix that; it just adds a time dimension to a comparison that should already be worth making.

**2. Drag your date field onto the Play Axis well.** It's in the visual's field list alongside X-axis and Y-axis. Once it's there, a play button and a scrubber timeline appear at the bottom-left of the visual. Each date value becomes one animation frame — a category's dot jumps to its X/Y position for that period and leaves a short trail showing where it just came from.

**3. Use a DAX measure for bubble size, not just X and Y, to avoid a flat-looking animation.** A third measure on the Size field — units sold, deal count, customer count — makes the story richer: you see categories that are both moving positions and growing or shrinking in importance.

```dax
Deal Count =
COUNTROWS ( Deals )
```

Without a size measure, every dot is the same, and a cluster of overlapping categories becomes hard to read mid-animation.

**4. Slow the animation down for a live audience; let viewers drive it themselves for a published report.** The play button runs through every frame automatically, which moves too fast to narrate in a meeting. For a live readout, use the scrubber to step through specific periods manually instead of pressing play — you control the pacing and can pause on the frame that makes your point. For a self-serve report, leave the play button available so a curious viewer can watch the whole trend unfold on their own.

**5. Don't rely on the animation to carry a static export.** The moment this visual gets exported to a PDF, a PowerPoint slide, or a screenshot for Slack, the Play Axis disappears and you're left with whatever single frame happened to be showing. If the chart needs to live outside Power BI Service, either export a short screen recording of the animation in motion, or fall back to small multiples of key frames — the same scatter chart repeated for two or three meaningful dates side by side.

**6. Check for overplotting before you trust the story.** With more than a handful of categories, trails overlap and dots stack on top of each other mid-animation, and the "movement" becomes visual noise rather than insight. This visual works best with a short, curated list of categories — top 5 regions, not all fifty stores — so each one's path is still traceable by eye.

The Play Axis won't replace a line chart for a simple trend, but when the question is genuinely two-dimensional — how categories trade places on two metrics at once — it's one of the few chart interactions that makes "watch this change over time" literal instead of something you describe in a bullet point.
