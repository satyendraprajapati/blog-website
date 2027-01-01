---
title: "Excel's Inquire Add-In: Mapping Workbook Relationships Before You Hand Off a Report"
date: "2027-01-01"
tags: ["excel", "auditing", "beginner"]
excerpt: "A free add-in buried in Excel's COM add-ins list draws a visual map of how every sheet, named range, and external link in a workbook actually connects, instead of leaving you to trace it cell by cell."
---

Inheriting someone else's multi-tab workbook usually means the same slow ritual: clicking into formulas one at a time, hitting Trace Precedents, and slowly building a mental map of what feeds what. **Inquire** does that mapping for you, in seconds, as an actual diagram — but it's a COM add-in Microsoft ships with Excel and doesn't turn on by default, so most analysts never discover it.

**1. Turn it on from COM Add-ins, not the regular Add-ins list.** Go to *File → Options → Add-ins*, then at the bottom change the "Manage" dropdown to **COM Add-ins** and click **Go**. Check **Inquire** and click OK. A new Inquire tab appears on the ribbon — this is a one-time setup per machine, not per workbook.

**2. Start with Workbook Analysis for the full inventory.** *Inquire → Workbook Analysis* generates a report covering every sheet, named range, external reference, and hidden or very-hidden object in the file, plus counts of formulas, constants, and error cells. Before touching anything in an unfamiliar workbook, this report tells you what you're actually dealing with — including tabs someone hid and forgot about.

**3. Use Workbook Relationship Diagram to see links between files.** If the workbook you're auditing pulls from or feeds into other `.xlsx` files, *Workbook Relationship* draws boxes for each file and arrows showing the direction of the link. This catches the classic handoff failure: a "finished" report that quietly still references a teammate's workbook sitting on their local drive.

**4. Use Worksheet Relationship Diagram for links inside one file.** This version maps how tabs within the same workbook depend on each other — which sheet a PivotTable's source range lives on, which tab a lookup formula actually pulls from, and which sheets are dead ends with nothing referencing them.

**5. Drill into one cell with Cell Relationship Diagram.** Click a specific cell and run *Cell Relationship* to get a diagram of everything that feeds it and everything it feeds, across sheets — a Trace Precedents/Dependents view that doesn't disappear after one hop and doesn't require you to remember where you clicked last:

```excel
=SUMIFS(Summary!B:B, Summary!A:A, Inputs!$B$2)
```

A formula like that one, sitting on a "Final Output" tab, is exactly the kind of single cell worth running Cell Relationship on before you change anything upstream of it.

**6. Let Clean Excess Cell Formatting fix what Workbook Analysis flags.** It's common for Workbook Analysis to report a worksheet's "used range" extending to row 800,000 because of formatting applied once and forgotten. *Inquire → Clean Excess Cell Formatting* trims the used range back down, which shrinks file size and speeds up calculation without changing a single value.

**7. Don't confuse this with Spreadsheet Compare.** Inquire's tools map the *current* state of a workbook's structure; the separate *Compare Files* command (same add-in family, different job) diffs two *versions* of a workbook against each other. Reach for Inquire's diagrams when the question is "how does this thing actually work," and for Compare Files when the question is "what changed since last week."

None of this replaces reading the formulas yourself, but for a workbook with a dozen tabs and a history of being edited by three different people, a diagram that shows the dependency structure up front saves the hour you'd otherwise spend reconstructing it by clicking around.
