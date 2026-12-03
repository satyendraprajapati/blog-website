---
title: "Connecting to Power BI's XMLA Endpoint: Managing a Dataset From SSMS or Tabular Editor"
date: "2026-12-03"
tags: ["power-bi", "data-modeling", "advanced"]
excerpt: "Premium, PPU, and Fabric workspaces expose a read/write XMLA endpoint, which lets you manage a dataset's model with the same external tools SQL Server Analysis Services admins have used for years."
---

Every Power BI dataset already speaks the same protocol a SQL Server Analysis Services tabular model does, because that's what it's built on underneath. Workspaces on Premium capacity, Premium Per User, or Fabric expose that connection directly — the XMLA endpoint — so tools built for on-premises Analysis Services work against a published Power BI dataset too.

**1. Find the endpoint in the workspace's Premium settings.** Open the workspace, go to **Settings → Premium** (or the Fabric capacity settings), and copy the **Workspace Connection** string — it looks like `powerbi://api.powerbi.com/v1.0/myorg/YourWorkspaceName`. That string is what you hand to any client that speaks the Analysis Services protocol.

**2. Decide between read-only and read/write before you connect.** The same settings page has a toggle for this. Read-only is the safer default and still useful — it lets external tools query the model. Read/write is what you need if the goal is deploying model changes, like pushing an edited measure from an external tool straight into the published dataset.

**3. Connect from SQL Server Management Studio like it's any other Analysis Services server.** In the Connect dialog, choose **Analysis Services**, paste the workspace connection string as the server name, and authenticate with your Microsoft Entra (Azure AD) account. Once connected, the dataset shows up in the object browser exactly like a tabular model would on-premises, and you can run DAX queries against it directly:
```dax
EVALUATE
SUMMARIZECOLUMNS(
    'Date'[Year],
    "Total Sales", [Total Sales]
)
```

**4. Tabular Editor is where this becomes genuinely useful for day-to-day work.** Connecting Tabular Editor to the XMLA endpoint (read/write enabled) lets you open the live dataset's model directly — renaming a dozen measures, fixing display folders in bulk, or scripting a change across every table takes seconds there instead of clicking through Power BI Desktop's UI one object at a time, and you can deploy the change straight to the service without republishing the whole .pbix file.

**5. Treat it as a power tool, not a replacement for your normal publish flow.** Changes pushed through the XMLA endpoint land directly on the live dataset, bypassing whatever version control or deployment pipeline you'd normally go through when publishing from Desktop. That's exactly why it's valuable for a quick fix, and exactly why it's risky for routine changes — pair it with a .pbip project under source control when you can, and reserve direct XMLA edits for the one-off bulk operations that would otherwise mean dozens of repetitive clicks.

**6. A failed connection almost always means the endpoint isn't enabled for that workspace's capacity tier.** XMLA read/write and even read-only access require Premium capacity, PPU, or a Fabric capacity assigned to the workspace — a workspace on a plain Pro license won't expose the endpoint at all, no matter how correctly the connection string is typed.

Once it's connected, external tools stop being limited to "open the file in Desktop and republish" — you're managing the live model the same way an Analysis Services admin would, with all the speed and all the responsibility that comes with it.
