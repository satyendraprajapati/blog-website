---
title: "Power BI Desktop vs. Power BI Service: What Each One Actually Does"
date: "2026-11-29"
tags: ["power-bi", "beginner", "data-analysis"]
excerpt: "Power BI Desktop and the Power BI Service aren't two names for the same thing — they split the work of building a report from the work of sharing it."
---

New Power BI users often assume "Power BI" is one application. It's actually two, and mixing up what each is for is where a lot of early confusion comes from.

**1. Power BI Desktop is the authoring tool, and it lives on your machine.** It's a free Windows application you install to connect to data, build the model (tables, relationships, DAX measures), and design report pages. Nothing you build in Desktop is visible to anyone else until you explicitly publish it — it's a local `.pbix` file sitting on your computer, same as an Excel workbook sitting on your desktop.

**2. The Power BI Service is the cloud side, and it's where sharing happens.** It's the website (app.powerbi.com) where published reports live, where scheduled refresh runs, where you organize reports into workspaces, and where colleagues without Desktop installed can open and interact with a report in a browser. You don't build measures or redesign visuals here in any deep way — it's built for consuming and lightly interacting with a report, not authoring one from scratch.

**3. Publishing is the one-way bridge between them.** From Desktop, File → Publish pushes your `.pbix` up to a workspace in the Service. That upload is one-directional by default — if you edit the report in the Service (adding a bookmark, adjusting a filter) and then republish an updated `.pbix` from Desktop without being careful, Service-side changes to the report layout can get overwritten. The dataset/model and the report are treated as separate objects once published, which is part of why experienced users keep model changes in Desktop and treat the Service as the display layer.

**4. Only the Service can run a scheduled refresh.** Desktop refreshes data on demand, while it's open, on your machine. For a report to stay current without you manually opening it every morning, it has to be published to the Service, connected to a data source the Service can reach (directly, or through an on-premises gateway), and given a refresh schedule — none of which Desktop does on its own.

**5. Licensing lives in the Service, not Desktop.** Desktop itself is free for anyone to install and build in. What costs money — Pro or Premium per-user licenses — governs who can *view and collaborate* on reports shared through the Service, not who can open the authoring tool. A common beginner surprise: you can build and test everything for free in Desktop, then hit a licensing wall only when you try to share it with a colleague.

**6. Mobile and embedded reports are Service features, not Desktop ones.** The Power BI mobile app, embedding a report in a Teams tab or a web page, and row-level security enforcement for external viewers all depend on the report existing in the Service — Desktop has no equivalent for any of them.

The short version: build and model in Desktop, publish when it's ready, and treat the Service as where the report actually lives for everyone else. Confusing the two is usually what's behind "I made a change but nobody else sees it" or "why can't I just share the file."
