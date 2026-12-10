---
title: "Office Scripts: Automating Excel for the Web Without VBA"
date: "2026-12-10"
tags: ["excel", "automation", "office-scripts", "beginner"]
excerpt: "A TypeScript-based automation tool built into Excel for the web that runs the same repetitive cleanup steps VBA does, without a macro-enabled file or desktop Excel."
---

VBA macros have one big catch: they live inside a `.xlsm` file, and they only run in desktop Excel. If your workbook lives in SharePoint and gets opened in a browser, or you're on a locked-down machine where macros are blocked by IT policy, VBA is off the table. Office Scripts is Microsoft's answer — a TypeScript-based automation feature built into Excel for the web that records and runs the same kind of repetitive steps, without ever touching the Visual Basic editor.

**1. Record one, read the code.** Open a workbook in Excel for the web, go to the **Automate** tab, and choose **New Script**. Click Record, do something repetitive — delete a helper column, reformat a header row, sort a table — then stop recording. Office Scripts writes it out as readable TypeScript, not the cryptic macro-recorder output VBA produces:

```typescript
function main(workbook: ExcelScript.Workbook) {
  let sheet = workbook.getActiveWorksheet();
  let table = sheet.getTables()[0];
  table.getColumnByName("Helper").delete();
  sheet.getRange("A1:F1").getFormat().getFont().setBold(true);
}
```

**2. Edit the script directly instead of re-recording.** Because it's just TypeScript, you can open the Code Editor pane and change a hardcoded value, add a loop, or combine three recorded snippets into one script — something that's far more painful to do by hand-editing recorded VBA.

**3. Run it against any table, not just the one you recorded on.** A recorded script typically hardcodes a sheet or table name. Swap `getTables()[0]` for `getTable("SalesData")`, or loop over `workbook.getTables()` to apply the same cleanup to every table in a workbook in one run — handy when a monthly export lands with a dozen near-identical sheets.

```typescript
function main(workbook: ExcelScript.Workbook) {
  for (let table of workbook.getTables()) {
    table.getRange().getFormat().autofitColumns();
  }
}
```

**4. Add a button instead of hunting for the Automate tab.** Once a script works, pin it to the Quick Access Toolbar or add it as a button directly on the sheet, so a less technical teammate can run your cleanup step without opening the script editor.

**5. Chain it into Power Automate for a scheduled run.** Office Scripts has a "Run script" action in Power Automate, so a script that cleans and formats a weekly export can fire automatically whenever a new file lands in a OneDrive folder — no VBA, no desktop Excel open, no `Application.OnTime` workaround.

The trade-offs worth knowing before you commit: Office Scripts only works on files stored in OneDrive or SharePoint, it can't talk to other applications the way VBA can with `CreateObject`, and the object model, while similar in spirit to VBA's, isn't identical — a few operations that are one line in VBA take a couple more in TypeScript. For a workbook that's always opened on your own desktop machine, VBA is still the faster path. But for a shared report that multiple people touch in the browser, Office Scripts does the same job without asking anyone to enable macros.
