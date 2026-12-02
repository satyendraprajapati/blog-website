---
title: "Power BI Slicers 101: Single-Select, Multi-Select, Dropdown, and List"
date: "2026-12-02"
tags: ["power-bi", "beginner", "dashboard"]
excerpt: "The slicer visual has more configuration than it looks like at first — here's what each mode actually does and when to reach for it."
---

A slicer is usually the first interactive element anyone adds to a Power BI report, and it's also one of the most under-configured. Dropped onto the canvas with default settings, it works — but a few minutes in the formatting pane turns it from "a filter that's there" into one that matches how people actually want to use the report.

**1. Pick the right field type before you pick the layout.** A slicer can filter by a category (Region, Product), a date (with a built-in relative or between range), or a number (as a range slider). Power BI infers the slicer type from the field you drag in, so the first decision is which field — the visual style follows from that.

**2. List vs. dropdown is about space, not functionality.** List mode shows every option at once, which is faster to scan and click through but takes up real vertical space. Dropdown mode collapses to one line until clicked, which is better for a slicer row at the top of a page with several filters side by side. Switch between them under Format visual → Slicer settings → Options.

**3. Single-select vs. multi-select changes what "clicking away" does.** By default, slicers allow multiple selections (Ctrl+click, or just clicking several items). Turning on **Single select** under Slicer settings means clicking a new value automatically deselects the old one — no held key required. This matters for a report meant to answer "show me one region at a time" rather than "let me compare a few."

**4. "Select All" needs to be turned on deliberately.** Without it, a user who wants to see every category again has to manually click each one. Enabling **Show "Select All" option** adds a one-click reset, which is worth turning on for almost any slicer with more than a handful of values.

**5. A slicer only filters what it's connected to — check the scope.** By default, a slicer filters every visual on its page (and, with sync slicers, other pages too). If you only want it to affect one chart, use **Edit interactions** on that visual to turn filtering off from the slicer for everything else. This is the thing that most often confuses people building their first multi-visual page: the slicer isn't broken, it's just filtering more than intended.

**6. Searchable slicers save a scroll for long lists.** For a field with dozens or hundreds of distinct values (customer names, SKUs), enable the search box under Slicer settings so users can type instead of hunting through a list.

**7. A slicer with no default selection can confuse a first-time viewer.** Set a sensible default (e.g. the current year, or "All") by filtering the slicer's source field or using a bookmark that applies a starting selection, so the report opens on something meaningful rather than an unfiltered wall of data.

None of these settings are hidden, exactly — they're just easy to skip past when a slicer "already works" with its defaults. Spending five minutes configuring select mode, layout, and scope on each slicer is usually the fastest readability improvement you can make to a report.
