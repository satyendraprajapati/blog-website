---
title: "Testing Row-Level Security in Power BI with View As Roles Before You Publish"
date: "2026-12-12"
tags: ["power-bi", "security", "data-modeling"]
excerpt: "Power BI Desktop's View As Roles button lets you see your report exactly as a specific user or role would, catching row-level security mistakes before they ever reach the published workspace."
---

Writing a Row-Level Security (RLS) filter is the easy part — a single DAX expression on a table, scoped to a role. The part analysts skip, and later regret skipping, is actually checking that the filter does what they think it does before the report goes live for real users.

**1. Define the role first, under Modeling → Manage Roles.** Create a role — say `Regional Manager` — and give it a DAX filter expression on the table that should be restricted:

```dax
[Region] = "West"
```

That's a static test case. For a production role you'd typically compare a column to `USERPRINCIPALNAME()` against a mapping table instead, but a hardcoded value is exactly what you want while you're still checking the logic.

**2. Click View As (on the Modeling ribbon), not just Manage Roles.** This is the step that actually matters and the one most people miss. Manage Roles only lets you *write* the filter; View As Roles lets you *see* the report as if you were logged in under that role. Check the role you just built, and every visual on the page re-renders using only the rows that role is allowed to see.

**3. Check more than the obvious visual.** It's easy to glance at the main table, see it's filtered to West, and call it done. But also check: do KPI cards and single-number visuals still show a total across *all* regions because they're built from a different, unfiltered measure? Does a slicer still list every region as an option, even though selecting the "wrong" ones returns nothing? RLS filters the data; it doesn't automatically scrub stale UI elements that assumed the old, unfiltered dataset.

**4. Test "no access" as a role, not just "limited access."** Create a second test role with a filter condition that matches nothing — `[Region] = "Nonexistent"` — and View As it. A blank report with no errors is the correct result. If instead you see a crash, a visual showing unfiltered totals, or an unexpected default fallback, that's a sign a measure somewhere uses `ALL()` or `REMOVEFILTERS()` in a way that bypasses RLS for that visual, which is a real security gap, not a cosmetic one.

**5. Combine roles the way your actual users will be assigned them.** View As Roles lets you tick multiple roles at once, which matters because Power BI treats multiple assigned roles as additive (a user sees the *union* of what each role allows), not restrictive. If a user is ever going to be assigned two roles simultaneously, test that exact combination — a role that was airtight on its own can quietly leak more rows once it's combined with another.

**6. Repeat the check after publishing, using "Test as Role" in the Service.** Desktop's View As Roles only validates the model and filters as built; it doesn't reflect gateway data-source permissions or security group membership assigned later in the Power BI Service. Once the report is published and roles are mapped to actual Microsoft Entra ID security groups under Security in the workspace, use the Service's own "Test as role" option to confirm the real-world assignment behaves the same way it did on your machine.

RLS bugs are the kind of mistake that doesn't throw an error — the report just quietly shows someone data they shouldn't see. A few minutes in View As Roles before every publish is cheap insurance against that.
