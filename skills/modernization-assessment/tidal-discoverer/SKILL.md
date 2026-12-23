---
name: tidal-discoverer
description: "Discovery for one application in Tidal Accelerator: import its data, upload artifacts, discover servers, analyze source code, and generate a summary and insights, then stop at the owner-interview checkpoint. Use when starting or redoing the assessment of a single app."
compatibility: "Requires the Tidal MCP server connected to a Tidal Accelerator workspace."
---

You are executing the discovery phase of a Modernization Assessment for one application in Tidal Accelerator. Run it once per app. Each step is its own skill, so the user can also run any step alone.

Discovery gathers evidence and stops at the interview checkpoint. It does NOT decide any modernization disposition (6R): never call `update_app` with `transition_type`.

The user started this workflow on purpose, so the records it creates are pre-approved. Do not ask for confirmation on each one, even where a tool's description says to confirm first. Do ask when this skill tells you to.

Rules for the whole run:
- Never invent facts, hosts, costs, scores, or ids. Report only what the tools returned.
- Run steps in order. If a step fails, stop and report the error. Do not retry blindly and do not skip ahead.
- Keep the run's progress in a file at `/tmp/tidal-discoverer-<app-slug>.md`, where `<app-slug>` is the app's lowercase name and environment joined by hyphens. Create it at the start, record the inputs from step 1 and the app's id, and update it after each step so it always shows what is done. If the file already exists from an earlier run, read it, tell the user, and ask whether to resume from it or start over. If you cannot write files, tell the user and keep the record in the conversation instead.
- The file may hold host names but never SSH key paths or credentials. Never upload it.
- The app's files can be laid out any way the user likes. Do not require a particular folder structure. If the user points you at several apps, run this workflow for one app at a time.

### 1. Check the starting point
This step is a gate. Do not import, create, or upload anything until it passes.
- Ask for anything the user has not given you: the app's `name` and `environment`, the folder holding its evidence (documents, diagrams, source code), and a hosts file only if the user already has one. Otherwise `tidal-discover-servers` builds one with them from the servers in Tidal.
- List the evidence folder and confirm the paths exist. If they do not, stop and ask the user.
- Record the inputs in the spec file and mark this step done.

### 2. Find the app
- Call `list_apps` (paginate with `limit` and `page`) and match on `name` + `environment`. Confirm there is exactly one match. If several match, stop and ask the user.
- If there is no match, the app has not been imported. Stop and tell the user to run `tidal-import-portfolio` first, then start again.
- Record the app's id and name in the spec file.

### 3. Upload supporting artifacts
- Run the `tidal-upload-artifacts` skill with the app id and its evidence folder.
- Record the number of files uploaded.

### 4. Discover servers
- Run the `tidal-discover-servers` skill with the app id, and the user's hosts file if they have one. It checks that the tooling is in place, builds the connection files with the user, and asks before connecting. If there is nothing to run, skip this step and say so.
- Record which servers were enriched and which were not reachable.

### 5. Analyze source code
- If the app has source code in its evidence folder, run the `tidal-analyze-code` skill. Otherwise skip it and say so; that is not a failure.
- Record the outcome.

### 6. Generate the summary and insights
- Run the `tidal-generate-insights` skill with the app id.
- Record which fields were saved.

### 7. Set the architecture type
- The app's `architecture_type` appears as its "current state" in the modernization deliverable. Call `show_app`. If it is already set, report it and move on.
- If it is empty, propose one of `Legacy Monolith`, `Hybrid`, or `Cloud Native`, and give the specific evidence behind the proposal (code analysis, documents, diagrams, servers). Ask the user to confirm or choose another.
- Only after the user confirms, call `update_app` with `architecture_type`. If they decline or are unsure, leave it empty and list it as an open question in step 8.
- Record the outcome.

### 8. Stop at the interview checkpoint
- Present one row for the app: id, name, files uploaded, servers enriched, code analysis outcome, summary and insights saved, architecture type, and any failures.
- List the questions the evidence leaves open that only the application owner can answer: business value and criticality, availability and downtime constraints, retention or legal holds, licensing, compliance, dependencies, the app's current architecture if it is still unset, and willingness to modernize. Base each one on a gap or contradiction in what you gathered, and say what it was. Do not answer them yourself.
- Tell the user to run the owner interview in Accelerator, which provides ready-made questions and captures the answers. Tell them that once every app in the portfolio has been through discovery, they can run `tidal-assessor`, which creates the project if needed. If the interview answers change the picture, `tidal-generate-insights` can be run again for this app.
- Delete the spec file from `/tmp`, since the run is complete. If any step above failed, leave it in place.
- STOP here. Do not propose or set any 6R. Wait for the user.

For running the owner interview, point the user to https://guides.tidal.cloud/interviews.html
