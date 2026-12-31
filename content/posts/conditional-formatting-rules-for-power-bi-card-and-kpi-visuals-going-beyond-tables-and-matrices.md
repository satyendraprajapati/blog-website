---
title: "Conditional Formatting Rules for Power BI Card and KPI Visuals: Going Beyond Tables and Matrices"
date: "2026-12-31"
tags: ["power-bi", "dax", "data-visualization"]
excerpt: "How to apply color and icon conditional formatting rules to single-value Card and KPI visuals in Power BI, not just tables."
---

Conditional formatting in Power BI usually gets introduced on tables and matrices, where it's genuinely useful for scanning rows. But a single Card visual showing "Revenue: $1.2M" benefits from the same logic — and the setup is different enough that it trips people up the first time they try it.

**1. Card visuals take formatting on the value, not a separate rule-per-row.** With a table, each row gets evaluated independently against your measure. A Card only has one value, so the rule evaluates once, against whatever filter context the page is currently in. That means a Card's conditional formatting color can change as a user clicks a slicer — it's dynamic, not fixed at design time.

**2. Set it up through Format visual → Callout value → fx next to Color.** This opens the familiar rules editor: format by Field value (direct conditional formatting based on your measure) or by Rules (thresholds you define — green above target, red below). For a KPI tracking a percentage against a goal, Rules is usually the better fit since you can hardcode the breakpoints (e.g., below 90% = red, 90–100% = amber, above 100% = green).

**3. Build the threshold into a measure instead of hardcoding it in the UI when the target can change.** If "on target" means something different per product line or region, don't bake fixed numbers into the formatting rule — write a measure that returns a status value, and format by that field instead:
```dax
KPI Status = 
VAR CurrentValue = [Revenue YTD]
VAR CurrentTarget = [Revenue Target]
RETURN
    SWITCH(
        TRUE(),
        CurrentValue >= CurrentTarget, "On Track",
        CurrentValue >= CurrentTarget * 0.9, "At Risk",
        "Off Track"
    )
```
Then map "On Track" / "At Risk" / "Off Track" to colors in the formatting rule. This survives filter changes and target updates without anyone touching the visual again.

**4. The KPI visual has its own baked-in color logic — don't fight it.** The dedicated KPI visual (trend line plus a goal) already colors its indicator based on whether you're trending toward or away from the target, using the Trend Axis and Target fields directly. If you need more control than that gives you, a formatted Card (or a Card plus a separate trend sparkline) is usually easier to reason about than trying to override the KPI visual's built-in rules.

**5. Icons work the same way as color, through the same fx dialog**, under a separate "Icons" toggle in newer Power BI versions — useful when a report will be printed in black and white, since an arrow or a checkmark survives grayscale in a way a red/green color rule doesn't.

The underlying rule engine is identical to tables — the difference is just that a Card has nowhere to show per-row detail, so all the logic has to live in the single value and its color.
