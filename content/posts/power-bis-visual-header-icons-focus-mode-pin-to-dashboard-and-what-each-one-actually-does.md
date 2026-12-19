---
title: "Power BI's Visual Header Icons: Focus Mode, Pin to Dashboard, and What Each One Actually Does"
date: "2026-12-19"
tags: ["power-bi", "productivity", "beginner"]
excerpt: "A tour of the small icon row that appears when you hover over a Power BI visual, and when each one is actually worth clicking."
---

Hover over any visual in a Power BI report and a thin row of icons appears along its top edge. Most analysts click past them for months without knowing what half of them do. They're small, but a couple of them solve real problems you'd otherwise work around clumsily.

**1. Focus mode expands a visual to fill the whole page.** Click the icon that looks like a diagonal arrow (or right-click the visual and choose "Focus mode") and a cramped chart in the corner of a crowded dashboard suddenly gets the full canvas. This is the fastest way to actually read a dense visual — a matrix with twenty rows, or a scatter plot where points are overlapping — without rebuilding your whole report layout around one chart. Click the same icon again, or the back arrow, to return to the normal page.

**2. Pin to dashboard sends a snapshot of that one visual to a dashboard tile.** This only shows up in the Power BI service, not Desktop, and only on reports that live in a workspace with dashboards. It's easy to confuse with simply viewing the report — pinning creates a separate, standalone tile that keeps showing that visual's last-refreshed state, cross-filter selections and all, even if someone later edits or deletes the report page it came from. Useful for building a one-page "at a glance" dashboard out of the best visual from several different reports.

**3. The "See data" and "See records" icons open the numbers behind the chart as a table, without leaving the page.** This is distinct from Export Data (a separate feature, covered elsewhere) — "See data" just drops a table panel below the visual so you can sanity-check the values driving a bar or line before you trust what you're looking at. It's the fastest gut-check when a chart result looks suspicious and you want the raw rows without exporting anything.

**4. The "More options" (the three dots) menu is where the less common actions hide.** Depending on the visual type, this is where you'll find Sort by, Remove from report, Add comment, and format-specific extras like "Show as a table." It's worth a glance on an unfamiliar visual type the first time you use it, since not every visual exposes the same set of header icons.

**5. Not every icon shows up on every visual, and that's determined by the visual type and your access role, not a setting you control per-visual.** A card visual showing a single number won't have a "sort" option because there's nothing to sort; a visual on a dashboard tile (rather than a report page) drops Focus mode entirely. If an icon you expect is missing, the visual type or context is usually why — it's rarely a bug.

**6. Report authors can turn these icons off entirely for a cleaner, click-proof view.** In the Format pane, under the visual's general settings, "Header icons" toggles the whole row off for that visual — worth doing on polished executive dashboards where you don't want viewers accidentally triggering Focus mode or poking at the data table mid-presentation.

None of this is exotic Power BI — it's the toolbar you've been hovering past. Knowing what each icon does, and which ones you can safely turn off, saves you from either missing a useful shortcut or leaving an accidental distraction live on a report someone else is going to click around in.
