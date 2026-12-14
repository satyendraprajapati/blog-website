---
title: "Adding a DRAFT or CONFIDENTIAL Watermark to Every Slide of a PowerPoint Data Deck with the Slide Master"
date: "2026-12-14"
tags: ["powerpoint", "design", "beginner"]
excerpt: "Stamping a DRAFT or CONFIDENTIAL watermark across every slide of a data deck in one place, instead of pasting a text box onto each slide by hand."
---

A numbers-heavy deck that's still being reviewed — figures not yet final, a forecast that could change before the actual readout — benefits from an obvious visual flag that it isn't the finished version. The tempting shortcut is pasting "DRAFT" onto the title slide and calling it done, but that leaves every other slide looking exactly as final as the real thing once it gets forwarded out of context. A watermark that lives on the Slide Master instead fixes that everywhere at once.

**1. Open the Slide Master, not an individual slide.** Go to **View > Slide Master**. The topmost thumbnail in the pane is the master itself — anything added here appears on every layout built on top of it, which is exactly what you want for something that has to show up on every slide without exception.

**2. Insert a text box and type your watermark text.** `Insert > Text Box`, then type `DRAFT` or `CONFIDENTIAL — DO NOT DISTRIBUTE`. Size the font large (72pt or bigger works well), bold, and in a muted gray so it reads as a stamp rather than competing with the actual chart titles and numbers on top of it.

**3. Rotate and position it diagonally across the slide.** Select the text box, drag the rotation handle to roughly 45 degrees, and center it over the slide body. A diagonal placement is the convention people recognize instantly as "watermark" rather than mistaking it for an actual slide heading.

**4. Lower its transparency so it doesn't fight with your charts.** Right-click the text box → **Format Text Effects** → **Text Fill** → drag **Transparency** up to somewhere around 80–85%. The goal is a mark that's unmistakably there when you look for it, but doesn't reduce the readability of a chart or table sitting on top of it.

**5. Send it to the very back of the stacking order.** Right-click the watermark text box → **Send to Back**. On the Slide Master, this keeps it behind whatever gets added to individual slides later, so a chart or table never gets visually obstructed by the stamp sitting on top of it.

**6. Exit Slide Master view and check it against a real data slide.** Back in Normal view, drop in a sample chart and table to confirm the watermark reads clearly in the background without a muddy overlap on dense areas. If it's still too visible over a packed table, nudge the transparency a few points higher rather than shrinking the text.

**7. Remove it with one edit when the deck goes final.** Because the watermark lives on the master, deleting that single text box in Slide Master view removes it from every slide in the deck at once — there's no need to hunt through forty individual slides checking whether you missed one.

This is a purely visual flag, not a security control — it won't stop someone from editing the text out or stripping it before forwarding the file. For that, pair it with actual sensitivity labels or editing restrictions; the watermark's job is just making sure nobody in the room mistakes a working draft for the finished numbers.
