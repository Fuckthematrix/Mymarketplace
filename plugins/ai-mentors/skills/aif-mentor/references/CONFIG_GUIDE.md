# AI Factory — Configuration Quick Reference

## Key Config Sections

### language
| Key | Default | Purpose |
|---|---|---|
| `language.ui` | `en` | Communication language |
| `language.artifacts` | `en` | Generated file language |
| `language.technical_terms` | `keep` | Preserve technical terms |

### paths
| Key | Default | Purpose |
|---|---|---|
| `paths.description` | `.ai-factory/DESCRIPTION.md` | Project description |
| `paths.architecture` | `.ai-factory/ARCHITECTURE.md` | Architecture doc |
| `paths.docs` | `docs/` | Documentation directory |
| `paths.roadmap` | `.ai-factory/ROADMAP.md` | Strategic roadmap |
| `paths.research` | `.ai-factory/RESEARCH.md` | Exploration notes |
| `paths.rules_file` | `.ai-factory/RULES.md` | Universal rules |
| `paths.plan` | `.ai-factory/PLAN.md` | Fast plan |
| `paths.plans` | `.ai-factory/plans/` | Full plans dir |
| `paths.fix_plan` | `.ai-factory/FIX_PLAN.md` | Fix plan |
| `paths.patches` | `.ai-factory/patches/` | Bug fix patches |
| `paths.evolutions` | `.ai-factory/evolutions/` | Evolution logs |
| `paths.evolution` | `.ai-factory/evolution/` | Reflex Loop state |
| `paths.rules` | `.ai-factory/rules/` | Area rules |

### git
| Key | Default | Purpose |
|---|---|---|
| `git.enabled` | `true` | Git integration |
| `git.base_branch` | `main` | Target branch |
| `git.create_branches` | `true` | Auto-create on full plans |
| `git.branch_prefix` | `feature/` | Branch name prefix |
| `git.skip_push_after_commit` | `false` | Skip push |

### rules
| Key | Default | Purpose |
|---|---|---|
| `rules.base` | `.ai-factory/rules/base.md` | Base conventions |
| `rules.<area>` | none | Area-specific rules |

## Config Writers
| Skill | Scope |
|---|---|
| `/aif` | Creates/refreshes whole file |
| `/aif-rules area:<name>` | Adds rules.<area> entry only |
| User | Any key (manual edits) |

## Config-Aware Skills
`/aif`, `/aif-plan`, `/aif-implement`, `/aif-verify`, `/aif-commit`, `/aif-review`, `/aif-roadmap`, `/aif-explore`, `/aif-loop`, `/aif-rules`, `/aif-architecture`, `/aif-docs`, `/aif-fix`, `/aif-improve`, `/aif-evolve`, `/aif-reference`, `/aif-security-checklist`

## Config-Agnostic Skills
`/aif-best-practices`, `/aif-build-automation`, `/aif-ci`, `/aif-dockerize`, `/aif-grounded`, `/aif-skill-generator`

## MCP Runtime Formats
| Runtime | Root Key | Special |
|---|---|---|
| Claude Code, Cursor, Roo, Kilo, Qwen | `mcpServers` | Standard |
| OpenCode | `mcp` | `type: "local"`, command as array |
| GitHub Copilot | `servers` | `type: "stdio"`, `${env:VAR}` |
| Codex app | `mcp_servers` in TOML | `env_vars = ["VAR"]` |

## Rules Hierarchy
`rules.<area>` > `rules/base.md` > `paths.rules_file` (RULES.md)
