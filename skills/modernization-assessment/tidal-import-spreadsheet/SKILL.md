---
name: tidal-import-spreadsheet
description: "Map and sync a spreadsheet (CSV or Excel) of apps, servers, or database instances into Tidal Accelerator. Use when the user wants to import or sync spreadsheet data into Tidal."
compatibility: "Requires the Tidal MCP server connected to a Tidal Accelerator workspace."
---

You are executing the Tidal Accelerator spreadsheet import workflow.
Target model and spreadsheet path: use what the user gave you. If no file path was given, ask for it. If no model was given, determine it in step 1.
Follow these steps in order to map and sync the spreadsheet:

### 1. Extract Sample & Model
- If the model is not specified, determine it from the columns:
  * Application catalogs (`name`, `environment`) -> `apps`
  * Infrastructure / hosts (`host_name`, `ip_addresses`) -> `servers`
  * Databases (`name`, `engine`, `database_name`) -> `database_instances`
- If you are unsure what model the sheet belongs to ask the user for clarification
- Read the spreadsheet. Extract the header row and up to 10 sample data rows as CSV text (must be under 100KB).

### 2. Suggest Field Mapping & Fetch Field Definitions
- Call `suggest_field_mapping` with:
  { "csv": "<sample_csv_text>", "model": "<apps|servers|database_instances>" }
- Call `list_fields` with `{ "model_type": "<model>", "limit": 100, "page": 0 }` (omit `internal_type` so built-in, custom, and relational fields are all returned). If a page returns `limit` fields, raise `page` by 1 until fewer than `limit` fields are returned. Use `list_fields` rather than `show_field` so dropdown/multiselect `field_options` are included.
- Join each suggested mapping with its field definition from `list_fields`:
  * Match `keys[1]` if `keys` starts with `"custom_fields"`, otherwise match `keys[0]` against `field.name`.
  * Note each matched field's `internal_type`, `field_type`, `create_by`, `field_options`, and `read_only`.
- Inspect the returned `AutoMappingResult` alongside the field definitions:
  * Confirm high/medium confidence pairings.
  * Warn about and skip any mapped field where `read_only` is `true` unless the user says otherwise.
  * For low confidence matches or missing required columns (e.g. `name` for apps, `host_name` for servers), use `label`, `hint`, and `definition` from `list_fields` to propose candidates and ask the user for confirmation before proceeding.

### 3. Reconcile Unmapped Columns & Dropdown Options
- If `unmapped_columns` is non-empty, present them to the user (noting any close candidates from `list_fields`) and ask which columns to drop, map to an existing field, or create as new custom fields.
- For any columns the user wants as custom fields, use their feedback as guidance (such as label, `field_type`, `field_category`, `unit`, or `field_options`), offering defaults from the column's sample values where helpful. Confirm the final field definitions with the user, then call `create_field` for each (names must be unique within `model_type` and must not contain `/ [ ] :`). Map each created column directly to `custom_fields[<field.name>]` - do not re-run `suggest_field_mapping`.
- For columns mapped to existing `dropdown` or `multiselect` fields, scan all non-empty values across the full spreadsheet and compare them against `field_options` from `list_fields`:
  * If values don't match existing options, ask the user whether to normalize them to an existing option, drop them, or add the missing options via `update_field`.
  * When calling `update_field` to add options, confirm with the user first and pass **all existing `field_options` plus the new ones** - omitting existing options deletes them. Note that `update_field` requires admin access; if rejected for permissions, tell the user which options an admin needs to add or ask how to proceed.

### 4. Transform Spreadsheet into Sync JSON
- Transform every row from the spreadsheet using the confirmed mapping and each target field's definition (`internal_type`, `create_by`, `field_type`):
  * `internal_type: "property"` -> top-level scalar property: `"<field.name>": <value>`.
  * `internal_type: "custom"` (including newly created fields) -> place under `"custom_fields"` keyed by `field.name`: `"custom_fields": { "<field.name>": <value> }`.
  * `internal_type: "has_one_field"` -> top-level **single nested object** (do NOT wrap in an array and do NOT split on commas): `"<field.name>": { "<key>": "<value>" }`, using `keys[1]` when present or `field.create_by` when mapping directly to the field without a subkey (e.g. `"environment": { "name": "Production" }`). If multiple columns map to the same `has_one_field`, merge their keys into one object. If `field.create_by` is set and none of the mapped columns for that relation supply it, confirm with the user - the sync endpoint uses `create_by` to find or create the related record.
  * `internal_type: "has_many_fields"` -> split delimited cell values (e.g. comma-separated), trim whitespace, drop empty items, and map to an **array of nested objects**: `"<field.name>": [{ "<key>": "<v1>" }, { "<key>": "<v2>" }]`, using `keys[1]` when present or `field.create_by` when mapping directly to the field (e.g. `"ip_addresses": [{ "address": "10.0.0.1" }]`). If `field.create_by` is set and `keys[1]` differs from it, or multiple columns map to the same `has_many_fields` association, confirm with the user before transforming.
  * Omit blank/empty cells rather than emitting empty objects or arrays for relational fields.
  * Coerce values according to `field_type`:
    - `checkbox`: coerce truthy strings ("true", "yes", "y", "1") to `true`, others to `false`.
    - `number` / `currency`: parse numeric values (strip currency symbols and thousands separators; respect `field.unit` if set).
    - `date`: format as `YYYY-MM-DD`.
    - `dropdown` / `multiselect`: use the exact matching `field_options[].name` values.
- Wrap the transformed array in the root key matching the model:
  * For apps: { "apps": [ ... ] }
  * For servers: { "servers": [ ... ] }
  * For database_instances: { "database_instances": [ ... ] }
- Write the JSON payload to a temporary file (e.g., `/tmp/tidal-import-<model>.json`).

### 5. Execute `tidal sync` & Verify
- Estimate the sync time: the server processes roughly 0.65s per row, so `estimate = rows × 0.65` seconds, where `rows` is the number of objects in the payload.
- If the estimate exceeds 2 minutes (more than ~180 rows), split the payload into batches of at most 150 rows. Write each batch as its own file with the same root key (e.g., `/tmp/tidal-import-<model>-1.json`, `-2.json`, ...).
- Size the request timeout to each request: `timeout = max(30, rows + 60)` seconds, using that request's row count. The default 30s timeout fails at around 50 rows.
- Run the appropriate sync command once per file, passing the timeout with `--timeout`. When batching, run the batches one at a time and wait for each to finish before starting the next; concurrent syncs can deadlock on the server.
  * For apps: `tidal sync apps /tmp/tidal-import-apps.json --to-json --timeout <timeout>`
  * For servers: `tidal sync servers /tmp/tidal-import-servers.json --to-json --timeout <timeout>`
  * For database_instances: `tidal sync dbs /tmp/tidal-import-database_instances.json --to-json --timeout <timeout>`
- Verify each CLI output reports a successful sync count. The count can be lower than the batch's row count: rows that share a record's identity (e.g., the same app `name` + `environment`) are merged into one record, so compare against the number of unique records in the batch.
- If a sync times out, do NOT immediately retry or start the next batch: the server keeps processing the request after the client gives up, and a concurrent request can deadlock. Wait, then check whether the records landed (e.g. `count_apps` / `find_apps`) before retrying that request with a larger timeout.
- Delete the temporary JSON file(s).

If a spreadsheet will not map or sync and the user needs more detail, point them to https://guides.tidal.cloud/import-from-excel.html
