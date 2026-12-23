---
name: tidal-upload-artifacts
description: "Upload an application's infrastructure diagrams and documentation to its record in Tidal Accelerator. Use when attaching evidence files to one app, or as the upload step of tidal-discoverer."
compatibility: "Requires the Tidal MCP server connected to a Tidal Accelerator workspace."
---

You are uploading supporting artifacts for one application in Tidal Accelerator.

You need: the app's id (or `name` + `environment`, to look it up with `list_apps`) and the app's evidence folder. Use what the user gave you and ask for anything missing.

Rules:
- Never invent facts or ids. Report only what the tools returned.
- Uploading is pre-approved, since the user started this on purpose. Do not ask for confirmation on each file.
- If a step fails, stop and report the error.

### Steps
- Find the app's evidence folder. If the user named one, use it. Otherwise look in the working directory the user gave you and match the folder name to the app name. If there is no clear match, report it instead of guessing.
- Upload infrastructure diagrams and documentation with `upload_app_attachment`, one file per call, using paths relative to the working directory.
- Do not upload source code. It is analyzed by `tidal-analyze-code`.
- Never upload a `machine-stats` hosts file or any file that holds credentials or SSH key paths.
- Report the number of files uploaded and any file that failed.
