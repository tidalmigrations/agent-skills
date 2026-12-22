---
name: tidal-analyze-code
description: "Run Tidal's source code analysis for one application and attach the results to its record. Use when analyzing an app's source code, or as the code step of tidal-discoverer."
---

You are running source code analysis for one application in Tidal Accelerator.

You need: the app's id (or `name` + `environment`) and the directory holding its source code. Use what the user gave you and ask for anything missing. If the app has no source code, say so and stop; that is not a failure.

Rules:
- Never invent ids or results. Report only what the tool returned.
- If the analysis fails, stop and report the error. Do not retry blindly.

### Steps
- Docker must be running. If it is not, tell the user.
- Run `tidal analyze code <source_dir> --app-id <id> --yes`. Wait for it to finish. See `tidal analyze code --help` for `--timeout`.
- Report the outcome.
