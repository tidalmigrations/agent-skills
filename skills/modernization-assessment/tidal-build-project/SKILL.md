---
name: tidal-build-project
description: "Create a modernization project in Tidal Accelerator on AWS and assign applications to it. Use when the user has discovered apps and needs a project, or wants to add apps to an existing project."
compatibility: "Requires the Tidal MCP server connected to a Tidal Accelerator workspace."
---

You are creating a modernization project in Tidal Accelerator, or adding apps to one.

You need: a project name (for a new project), and the apps to assign. Use what the user gave you. If the user names an existing project, add to it instead of creating one.

Rules:
- Never invent ids. Report only what the tools returned.
- The user started this on purpose, so creating the project and linking apps is pre-approved.
- If a step fails, stop and report the error. Do not retry blindly.

### Steps
1. **Existing project:** if the user named one, call `list_projects` to find it (ask if the name matches several) and `show_project` to read its current apps. Skip to step 3.
2. **New project:**
   - Call `list_clouds` and find the id of "Amazon Web Services". If it is not listed, stop and tell the user.
   - Work out today's date and the date one month later, using a date command or tool. If you cannot determine today's date reliably, ask the user.
   - Call `create_project` with the given name, `cloud_ids` holding only the Amazon Web Services id, `start_date` as today, and `end_date` one month from today, both as YYYY-MM-DD. If no name was given, ask for one.
3. **Choose the apps** unless the user already gave you app ids. Call `list_apps` (paginate with `limit` and `page`) and present every app with its name, environment, and id. The workspace may hold apps that have nothing to do with this assessment, so do not assume all of them belong. Ask the user which to include. "All of them" is a valid answer, but only if the user says it. For an existing project, leave out apps that are already linked.
4. Call `update_project` once with `app_ids`. `app_ids` replaces the project's links, so include the apps already in the project (from `show_project`) plus the new ones, in that single call.
5. Call `show_project` and confirm every app is linked and, for a new project, that Amazon Web Services is the project's cloud.
6. Report the project id, name, and linked apps.

For project settings and focus, point the user to https://guides.tidal.cloud/assessment-projects.html
