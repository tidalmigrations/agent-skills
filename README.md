# Tidal Agent Skills

Public [Agent Skills](https://agentskills.io)-compatible skills for **Tidal Tools**, aimed at **AWS SI partners** and consultants who use Tidal Accelerator for discovery and assessment before modernization, migration, and transformation.

This repository is compatible with the open Agent Skills standard. Tidal does not claim ownership of the “Agent Skills” brand.

## Available skills

| Skill | Version | Description |
|-------|---------|-------------|
| [`tidal-tools`](./skills/tidal-tools/) | 0.3.2 | Install/auth Tidal Tools, custom fields, create Accelerator apps, `tidal analyze code`, and portfolio context for AWS Transform handoffs |

### Modernization assessment

Skills for running a Modernization Assessment, in [`skills/modernization-assessment/`](./skills/modernization-assessment/).

| Skill | Description |
|-------|-------------|
| `tidal-import-portfolio` | Import servers, database instances and apps from spreadsheets. Run once, first |
| `tidal-discoverer` | Discovery for one app, ending at the owner interview |
| `tidal-assessor` | Check the evidence and agree a 6R for each app in a project |
| `tidal-map-funding-request` | Optional, MAP only: workload profiles, pricing estimates and funding figures |
| `tidal-build-project` | Create a project and assign apps |
| `tidal-import-spreadsheet`, `tidal-upload-artifacts`, `tidal-discover-servers`, `tidal-analyze-code`, `tidal-generate-insights` | Individual steps, used by the skills above or run alone |

Workflow: `tidal-import-portfolio`, then `tidal-discoverer` per app, then the owner interviews in Accelerator, then `tidal-assessor`, then optionally `tidal-map-funding-request`.

## Scope (`tidal-tools` v0.3.2)

**In scope:** install → auth → optional custom fields → create-app (`POST /api/v1/apps/import` / `tidal request`) → `tidal analyze code` / portfolio business context for **AWS Transform**.

## Source of truth

> Canonical skill text is maintained by Tidal. This repo is a release mirror. Drive-by edits may be closed; open an issue for requested changes.

## Install

### skills CLI (fastest)

```bash
# All skills
npx skills add tidalmigrations/agent-skills

# Only the modernization assessment skills
npx skills add https://github.com/tidalmigrations/agent-skills/tree/main/skills/modernization-assessment

# One skill
npx skills add tidalmigrations/agent-skills --skill tidal-tools
```

### Cursor

```bash
cp -R skills/tidal-tools ~/.cursor/skills/
# or project-local: .cursor/skills/
```

### Claude Code

```bash
cp -R skills/tidal-tools ~/.claude/skills/
# or project-local: .claude/skills/
```

### Kiro (GitHub subdirectory import)

Import a skill → GitHub:

`https://github.com/tidalmigrations/agent-skills/tree/main/skills/tidal-tools`

Or copy the local `skills/tidal-tools` folder into `~/.kiro/skills/` / `.kiro/skills/`.

## Prerequisites

- Tidal Tools CLI — preferred: `curl https://get.tidal.sh/unix | bash` (Linux/macOS). Offline binaries: https://get.tidal.sh/tidal-win-64-latest, https://get.tidal.sh/tidal-win-32-latest, https://get.tidal.sh/tidal-macos-arm64-latest, https://get.tidal.sh/tidal-macos-64-latest, https://get.tidal.sh/tidal-linux-64-latest, https://get.tidal.sh/tidal-linux-32-latest. Prefer https://get.tidal.sh/AGENTS.md when available.
- Docker (Linux containers) for `tidal analyze code`
- Modernization assessment skills: the Tidal MCP server connected to your agent (`tidal mcp --working-dir <evidence folder>`)
- Server discovery: Python 3.10-3.14 and `machine-stats` (`pip install machine-stats`) on Linux/macOS, or the [Windows scripts](https://github.com/tidalmigrations/machine_stats/tree/master/windows)
- MAP funding request: the AWS Pricing Calculator MCP server
- Accelerator workspace credentials (`tidal login`)
- Guides: [https://guides.tidal.cloud](https://guides.tidal.cloud)

## Links

- Installer: [https://get.tidal.sh](https://get.tidal.sh)
- Guides: [https://guides.tidal.cloud](https://guides.tidal.cloud)
- Agent Skills standard: [https://agentskills.io](https://agentskills.io)

## License

Apache-2.0 — see [LICENSE](./LICENSE).
