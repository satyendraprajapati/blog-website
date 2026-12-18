---
title: "Power BI's Power Automate Visual: Triggering a Flow From Inside a Report"
date: "2026-12-18"
tags: ["power-bi", "power-automate", "automation"]
excerpt: "How to add a button to a Power BI report that kicks off a Power Automate flow using whatever row or value a viewer has selected."
---

Most Power BI reports only flow one way: data comes in, people look at it. The **Power Automate visual** breaks that — it's a button you drop on the canvas that hands the current filter context to a flow and lets it do something outside the report, like post to Teams, create a task, or log a request. Here's how it actually works, and where it's the wrong tool.

**1. Know what problem it solves before reaching for it.** It's not Data Alerts (which fire automatically when a number crosses a threshold) and it's not Translytical Task Flows (which write values back into the semantic model itself). The Power Automate visual is viewer-initiated and model-external — someone looks at a row, decides to act, and clicks a button that pushes those field values somewhere outside Power BI entirely. Think "flag this invoice for review" or "notify the regional manager about this account," not "edit this number in place."

**2. Add it from the visual gallery and build the flow in the pane that opens.** Search for "Power Automate" in the visual gallery, drag it onto the canvas, then drag whatever fields you want available to the flow (Customer ID, Order Status, Region, whatever identifies the record) into the visual's *Data* well. The visual opens an embedded Power Automate editor right there — no need to leave Power BI Desktop. Pick the "Power BI button clicked" trigger, and every field you added shows up automatically as an input the flow can use.

**3. Scope the button to a single record, not a filtered set.** The visual passes whatever is in the current filter context, which means it behaves predictably only when exactly one row is selected — usually by putting the button inside a table or matrix as its own column, so each row gets its own button tied to that row's values. A button sitting on an unfiltered page just passes whatever the slicers currently allow through, which is rarely what you want to act on.

**4. Show viewers what they're about to submit before they click.** A button with no context invites mis-clicks. Build a measure that renders the record's key details as text, and put it next to the button so the action is self-explanatory:
```dax
Flow Confirmation Label =
VAR CustomerName = SELECTEDVALUE(Customers[Customer Name], "multiple customers")
VAR OrderStatus = SELECTEDVALUE(Orders[Status], "mixed status")
RETURN
    "Flag " & CustomerName & " (" & OrderStatus & ") for review"
```
If `SELECTEDVALUE` falls back to the second argument, that's your signal the context isn't narrowed to one record — which is also a good trigger to hide the button itself with a conditional formatting rule.

**5. Remember the flow runs as the viewer, not as you.** The first time someone clicks the button, Power Automate asks them to sign in and authorize any connectors the flow uses (Teams, SharePoint, Outlook, Dataverse). If a viewer doesn't have permission on the destination system — say, write access to a SharePoint list the flow updates — the flow fails silently from their side even though it works fine when you test it. Check that the audience for the report actually has the underlying permissions the flow needs, not just report access.

**6. Don't use it for anything that needs to happen in bulk or on a schedule.** It's a one-click, one-record, human-triggered action. For "run this for every row that matches a condition," use Power Automate's own scheduled or batch triggers against the data source directly, or the Power BI REST API — the visual has no concept of "select all" and will only ever act on what's in context at the moment of the click.

The visual is a small piece of plumbing, but it's the cleanest way to let a report do more than display numbers — turning "someone should really email about this" into an actual button, without building a separate app to hold the logic.
