---
title: "Building a Bar Chart Race Animation in PowerPoint with the Morph Transition"
date: "2026-12-27"
tags: ["powerpoint", "data-visualization", "beginner"]
excerpt: "How to turn a series of ranked bar charts into a smooth animated bar chart race in PowerPoint, using Morph instead of a web tool or a video export."
---

A bar chart race — bars that grow, shrink, and swap order as a metric changes over time — usually gets built with a web tool or a Python library and then dropped into a deck as a video file. PowerPoint can build the same animation natively with the Morph transition, which means it's editable, matches your deck's theme automatically, and doesn't need a separate export step.

**1. Build one slide per time period, each with the same chart.** Duplicate a slide with a bar chart once per period you want to show — one slide for each month or year — and on each one, edit the chart's underlying data (right-click the chart → **Edit Data in Excel**) so the values reflect that period. Keep the chart in the exact same position and size on every slide; Morph needs to recognize it as "the same object" across slides to animate it.

**2. Sort every slide's data so the bars are already in ranked order.** The ranking swap is what makes a bar chart race read as a race rather than just a changing chart. Sort each period's data from highest to lowest value before pasting it in, so bar 1 is always the current leader on that slide, bar 2 the runner-up, and so on.

**3. Apply the Morph transition between every pair of slides.** Select all the slides after the first, go to **Transitions**, and choose **Morph**. PowerPoint compares each slide to the one before it and automatically animates matching elements — in this case, each bar's height, color, and position — smoothly from one state to the next instead of cutting.

**4. Let the category labels move with their bars, not past them.** Morph tracks objects by their content and formatting, so a labeled bar for "Region: West" on slide 3 will morph into the "Region: West" bar on slide 4 even if it's now in a different rank position — the label slides and resizes along with it. This is what produces the signature "bars swapping lanes" look instead of bars just changing height in place.

**5. Control the pace with each slide's transition duration, not animation timings.** Under **Transitions** → **Timing**, the **Duration** field controls how long each morph takes, and **Advance Slide** → **After** controls how long a given period holds before the next morph starts. Slow both down while you're testing (2–3 seconds) so you can actually see what's happening, then tighten them once the race reads correctly.

**6. Use Slide Show or Rehearse Timings to check the pacing end-to-end, not the editing view.** Morph only renders in Slide Show mode or an exported video — the normal editing view just shows the static end state of each slide. Press **F5** and watch the full sequence before presenting it live.

**7. Export as a video if the race needs to play unattended.** Once the timing looks right, **File → Export → Create a Video** bakes the whole Morph sequence into an MP4, which is useful for an email readout or a kiosk display where no one is there to click through slides manually.

The result looks like it came out of a dedicated animation tool, but it's just a chart's data table changing slide to slide — anyone who can edit a chart in PowerPoint can update the race the next time the underlying numbers change, without touching a line of code.
