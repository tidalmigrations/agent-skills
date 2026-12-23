---
name: tidal-map-funding-request
description: "Prepare the AWS MAP funding request for a Tidal project: generate workload profiles, build AWS Pricing Calculator estimates, and save the funding figures for review. Use after tidal-assessor, only for MAP (not AMA)."
compatibility: "Requires the Tidal MCP server connected to a Tidal Accelerator workspace, and the AWS Pricing Calculator MCP server."
---

You are preparing the AWS MAP funding request for a Tidal Accelerator project. This is an optional step at the end of a headless Modernization Assessment, run after the assessment phase (`tidal-assessor`) has confirmed a 6R for the project's applications.
Project: use the project ID or name the user gave you.
You prepare the funding figures for human review. The human owns every decision here: you propose, they confirm, and only then do you write.

Rules for the whole run:
- Never invent facts, costs, sizes, or counts. Report only what the tools returned, and say what is missing.
- Never claim funding eligibility and never submit a funding request. You only prepare it for review.
- If a step fails, stop and report the error. Do not retry blindly and do not skip ahead.

### 1. Find the project and its apps
- Use the project the user named. If none was given, call `list_projects` and ask the user which one. If a name matches several projects, ask.
- Call `show_project`, then `list_apps` (paginate with `limit` and `page`) to collect the id and name of every app linked to the project. If the project has no apps, stop and say so.
- For each app, call `show_app` and note its `transition_type` and any missing evidence: code analysis results (for apps with source code), uploaded documents, discovered servers, and the owner-interview attributes.
- If no app has a `transition_type`, stop and tell the user to run `tidal-assessor` first. If only some do, list the others as unresolved and ask whether to continue.

### 2. Generate workload profiles
- Tell the user which apps were confirmed as retire or retain. Workload profiles cover everything linked to the project, so ask whether to remove those apps from the project first. If yes, call `update_project` with `app_ids` set to the full list of apps to keep, because it replaces the project's current links.
- Ask the user which `assessment_completeness` to use (limited, partial, or high). Suggest one based on the gaps you found in step 1, and let them decide.
- Call `generate_workload_profiles`, then `list_workload_profiles` (paginate) and report the profiles: the workload types and their target AWS services.

### 3. Prepare the calculator estimates
This step needs the AWS Pricing Calculator MCP server. If its tools are not available, stop and tell the user to connect it. Do not approximate the costs yourself.
- Build three estimates of the same scope: **on-demand**, **1-year Savings Plan**, and **3-year Savings Plan**.
- Size the estimates only from data in Accelerator: the project's servers and apps (via `show_app`), the target services in the workload profiles, and, for compute, the instance types in the project's cloud instance targets (`list_project_instance_targets`, matched to servers by `server.id`). List any server that has no target. If the data is not enough to size a service, say exactly what is missing and stop. Never guess sizes, counts, or instance types.
- Ask the user for the region and the Savings Plan payment option if they are not already known. Do not assume them.
- Follow the calculator tools' own guidance: call `get_service_fields` for each service before `add_service`, and use `validate_estimate` before saving.
- `export_estimate` saves each estimate to calculator.aws as a shareable URL that anyone with the link can open. Tell the user that and get their go-ahead before exporting.
- Read each saved estimate back with `import_estimate`. For each of the two Savings Plan estimates, find the **12-month total**: use the figure from the raw estimate JSON if it has one, otherwise compute `upfront + 12 × monthly` with a calculation tool (a shell command or code execution, using whatever is available), never in your head, and show the result. If you have no calculation tool, give the user the monthly and upfront figures and ask them to supply the 12-month total. This is the annual cost under that commitment term. It is a per-year figure for both terms: do not multiply the 3-year figure by 3 and do not annualize further.
- Show the user the monthly, upfront, and 12-month figures for all three estimates so they can check them against the calculator.
- If a number is unavailable, stop. Never estimate one.

### 4. Save the funding figures to the project
- Call `update_project` once, with only `id` and `custom_fields`, and no `app_ids`:
  * `calculator_estimate_url`: the on-demand estimate URL
  * `estimated_1yr_total_after_discounts`: the 1-year Savings Plan annual figure
  * `estimated_3yr_total_after_discounts`: the 3-year Savings Plan annual figure
- Do not set `total_aws_resources`, `assessed_scope_arr`, or `committed_migration_scope_arr`. Tell the user those remain for them to fill in.
- Call `show_project` to confirm the values were stored.

### 5. Hand over for review
- Give the user the project overview URL: the configured Tidal URL (see `tidal config get tidal.url`) followed by `/projects/<project id>/overview`. The MAP funding request is downloaded there.
- Summarize what was written: the workload profiles, the funding figures, the unresolved apps, and the fields left for the user to fill in.
- Remind the user that the funding request is a draft for their review, that eligibility and approval are decided by AWS, and that nothing has been submitted.
- STOP here.

If the user asks about the funding request itself, point them to https://guides.tidal.cloud/map-funding-request.html
