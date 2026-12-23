---
name: tidal-import-portfolio
description: "Import a portfolio's servers, database instances, and applications from spreadsheets into Tidal Accelerator in the correct order. Use once, when the user's infrastructure data is not in Tidal yet."
compatibility: "Requires the Tidal MCP server connected to a Tidal Accelerator workspace."
---

You are importing a portfolio's spreadsheet data into Tidal Accelerator. Run it once for the whole portfolio, not once per app.

You need: the spreadsheet file(s) holding the data. Use what the user gave you and ask if they are missing.

Rules:
- Never invent facts, hosts, or ids. Report only what the tools returned.
- The user started this on purpose, so the records it creates are pre-approved. Do not ask for confirmation on each one, even where a tool's description says to confirm first. Do ask when this skill tells you to.
- If a step fails, stop and report the error. Do not retry blindly and do not skip ahead.

### 1. Identify what each file holds
- Each spreadsheet file or sheet holds a single model: `servers`, `database_instances`, or `apps`. The data may be one file per model or one workbook with a sheet per model.
- Use the file or sheet name as the first signal (for example "servers.xlsx", "Databases", "Applications") and confirm it against the columns. If the name and columns disagree, or neither is clear, ask the user instead of guessing.

### 2. Import
- Import in this order and never out of order: **servers, then database_instances, then apps**. Apps link to servers and database instances, so those records must exist first. Skip any model that has no file or sheet.
- Import each file or sheet in full with the `tidal-import-spreadsheet` skill. Finish and verify one import before starting the next. Do not start the next model if the previous import reported failures.

### 3. Report
- Call `list_apps` (paginate with `limit` and `page`) and report how many apps the import created or updated, and the ids and names of any that did not appear.

If an import will not map or sync and the user needs more detail, point them to https://guides.tidal.cloud/import-from-excel.html
