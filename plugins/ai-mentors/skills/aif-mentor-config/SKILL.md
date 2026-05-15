---
name: aif-mentor-config
description: "AI Factory Config Mentor. Expert in .ai-factory.json, config.yaml, MCP configuration, paths, rules hierarchy, extensions, and project structure. Read by orchestrator for configuration questions."
---

# Config Mentor — Configuration & Project Structure

## Configuration Files

### `.ai-factory.json` — Package-managed CLI state

Tracks installed agents, skills, MCP, and extensions. **Do not edit manually.**

```json
{
  "version": "2.8.0",
  "agents": [{
    "id": "claude",
    "skillsDir": ".claude/skills",
    "agentsDir": ".claude/agents",
    "installedSkills": ["aif", "aif-plan", "aif-implement", ...],
    "installedAgentFiles": ["plan-coordinator.md", ...],
    "mcp": { "github": true, "postgres": false, ... }
  }],
  "extensions": [{ "name": "ext-name", "source": "url", "version": "1.0.0" }]
}
```

### `.ai-factory/config.yaml` — User-editable preferences

**Writers:** `/aif` (whole file) and `/aif-rules` (rules entries only). All others read-only.

```yaml
language:
  ui: en              # Prompts, questions, summaries language
  artifacts: en        # Generated artifact language
  technical_terms: keep

paths:
  description: .ai-factory/DESCRIPTION.md
  architecture: .ai-factory/ARCHITECTURE.md
  docs: docs/
  roadmap: .ai-factory/ROADMAP.md
  research: .ai-factory/RESEARCH.md
  rules_file: .ai-factory/RULES.md
  plan: .ai-factory/PLAN.md
  plans: .ai-factory/plans/
  fix_plan: .ai-factory/FIX_PLAN.md
  security: .ai-factory/SECURITY.md
  references: .ai-factory/references/
  patches: .ai-factory/patches/
  evolutions: .ai-factory/evolutions/
  evolution: .ai-factory/evolution/
  specs: .ai-factory/specs/
  rules: .ai-factory/rules/

git:
  enabled: true
  base_branch: main
  create_branches: true
  branch_prefix: feature/
  skip_push_after_commit: false

workflow:
  auto_create_dirs: true
  plan_id_format: slug
  verify_mode: normal

rules:
  base: .ai-factory/rules/base.md
  # rules.api: .ai-factory/rules/api.md
  # rules.frontend: .ai-factory/rules/frontend.md
```

## Rules Hierarchy

Priority (highest to lowest):
1. `rules.<area>` — Area-specific (api, frontend, backend, database)
2. `rules/base.md` — Project-specific base conventions
3. `paths.rules_file` (RULES.md) — Universal project axioms

## MCP Configuration

### Server Templates

**GitHub:**
```json
{ "command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"],
  "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" } }
```

**Postgres:**
```json
{ "command": "npx", "args": ["-y", "@modelcontextprotocol/server-postgres"],
  "env": { "DATABASE_URL": "${DATABASE_URL}" } }
```

**Playwright:**
```json
{ "command": "npx", "args": ["-y", "@playwright/mcp@latest"] }
```

**Filesystem:**
```json
{ "command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "."] }
```

### Runtime-Specific Formats

| Runtime | Root Key | Entry Format |
|---|---|---|
| Claude Code, Cursor, Roo, Kilo, Qwen | `mcpServers.<name>` | `{command, args, env}` |
| OpenCode | `mcp.<name>` | `{type:"local", command:[...], environment}` |
| GitHub Copilot | `servers.<name>` | `{type:"stdio", command, args, env}` |
| Codex app | `mcp_servers.<name>` in TOML | `command = "...", args = [...]` |

## Project Structure After Init

```
project/
├── .ai-factory/
│   ├── config.yaml          # User preferences
│   ├── DESCRIPTION.md       # Project description
│   ├── ARCHITECTURE.md      # Architecture guidelines
│   ├── ROADMAP.md           # Strategic milestones
│   ├── RULES.md             # Universal rules
│   ├── RULES_CHECK.md       # Rules check results
│   ├── SECURITY.md          # Security ignore state
│   ├── RESEARCH.md          # Exploration notes
│   ├── PLAN.md              # Current fast plan
│   ├── FIX_PLAN.md          # Fix plan
│   ├── plans/               # Full plans
│   ├── rules/               # Area rules
│   │   └── base.md
│   ├── patches/             # Bug fix patches
│   ├── evolutions/          # Evolution logs
│   ├── evolution/           # Reflex Loop state
│   │   ├── current.json
│   │   └── <alias>/
│   │       ├── run.json
│   │       ├── history.jsonl
│   │       └── artifact.md
│   ├── references/          # External doc references
│   ├── skill-context/       # Project-specific skill overrides
│   │   └── <skill>/SKILL.md
│   └── specs/               # Specs / archived plans
├── .ai-factory.json         # Package-managed state
├── .claude/                 # Claude Code config
│   ├── settings.json
│   ├── skills/              # Installed skills
│   └── agents/              # Bundled agent files
├── AGENTS.md                # Project map for AI agents
└── CLAUDE.md                # Claude instructions
```

## Artifact Ownership

| Artifact | Owner Command | Others |
|---|---|---|
| DESCRIPTION.md | `/aif` | `/aif-implement` may update on context change |
| ARCHITECTURE.md | `/aif-architecture` | `/aif-implement` may update structure notes |
| ROADMAP.md | `/aif-roadmap` | `/aif-implement` marks milestones complete |
| RESEARCH.md | `/aif-explore` | Read-only for others |
| PLAN.md / plans/ | `/aif-plan` | `/aif-improve` refines existing |
| FIX_PLAN.md + patches/ | `/aif-fix` | Read-only for others |
| skill-context/ | `/aif-evolve` | Read by workflow skills |
| config.yaml | `/aif` + `/aif-rules` | Read-only for others |

## Extensions

**Structure:**
```
extension/
├── extension.json     # Required: name, version, optional: commands, agents, injections, mcp
├── commands/          # Custom CLI commands
├── injections/        # Content to prepend/append to existing skills
├── skills/            # Custom skills
└── mcp/               # MCP server templates
```

**extension.json:**
```json
{
  "name": "my-ext",
  "version": "1.0.0",
  "commands": [{ "name": "hello", "description": "...", "module": "./commands/hello.js" }],
  "agents": [{ "id": "my-agent", "displayName": "...", "configDir": ".my-agent", "skillsDir": ".my-agent/skills" }],
  "injections": [{ "target": "aif-implement", "position": "append", "file": "./injections/extra.md" }]
}
```

## Common Config Questions

**Q: How to change the default branch from `main` to `master`?**
Edit `.ai-factory/config.yaml`: `git.base_branch: master`

**Q: How to disable automatic branch creation?**
Set `git.create_branches: false` in config.yaml

**Q: How to add area-specific rules?**
Run `/aif-rules area:api` — creates `rules/api.md` and registers in config

**Q: Where are MCP credentials stored?**
Environment variables (e.g., `GITHUB_TOKEN`, `DATABASE_URL`). Set in `.env` or shell profile.

**Q: How to change artifact language?**
Edit `language.artifacts` in config.yaml, then `/aif` to refresh

---

## Deep Documentation Access

When `AIF_DOCS_PATH` is set, read these files for deeper answers:

| Topic | File |
|---|---|
| Configuration | `$AIF_DOCS_PATH/7.Configuration.md` |
| Config Reference | `$AIF_DOCS_PATH/9.Config-Reference.md` |
| Extensions | `$AIF_DOCS_PATH/8.Extensions.md` |
| Configuration Details | `$AIF_DOCS_PATH/../ai-factory/docs/configuration.md` |
| Config Reference Details | `$AIF_DOCS_PATH/../ai-factory/docs/config-reference.md` |
| Extension Details | `$AIF_DOCS_PATH/../ai-factory/docs/extensions.md` |

**Always ask the user before reading external documentation.**
