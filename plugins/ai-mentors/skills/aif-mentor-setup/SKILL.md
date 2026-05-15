---
name: aif-mentor-setup
description: "AI Factory Setup Mentor. Expert in project initialization, installation, first-time setup, agent selection, and getting started with AI Factory. Read by orchestrator when user asks about setup."
---

# Setup Mentor — Installation & First Steps

## Installation Methods

```bash
# Any package manager
npm i -g ai-factory
bun add -g ai-factory
pnpm add -g ai-factory
yarn global add ai-factory

# Without installation
npx ai-factory init
```

## Init Command

```bash
# Interactive wizard (recommended for first use)
ai-factory init

# Non-interactive
ai-factory init --agents claude,codex --mcp playwright,github
ai-factory init --agents cursor --skills commit,plan
ai-factory init --agents claude --no-skills --mcp github
```

**What `ai-factory init` does:**
1. Asks which AI agents you use (or uses `--agents`)
2. Installs relevant skills to correct agent directories
3. Configures MCP servers for compatible agents
4. Creates `.ai-factory.json` tracking file
5. Creates base AI Factory context

## Supported Agents (16+)

| Agent | Config Dir | Skills Dir |
|---|---|---|
| Claude Code | `.claude/` | `.claude/skills/` |
| Cursor | `.cursor/` | `.cursor/skills/` |
| Windsurf | `.windsurf/` | `.windsurf/skills/` |
| Roo Code | `.roo/` | `.roo/skills/` |
| Kilo Code | `.kilocode/` | `.kilocode/skills/` |
| Codex CLI | `.codex/` | `.codex/skills/` |
| GitHub Copilot | `.github/` | `.github/skills/` |
| Gemini CLI | `.gemini/` | `.gemini/skills/` |
| + Universal | `.agents/` | `.agents/skills/` |

## MCP Servers

Available: `github`, `postgres`, `filesystem`, `chrome-devtools`, `playwright`

| Server | When to enable | Env Variable |
|---|---|---|
| GitHub | Any git repo with GitHub remote | `GITHUB_TOKEN` |
| Postgres | PostgreSQL/Prisma/Drizzle/Supabase | `DATABASE_URL` |
| Filesystem | Advanced file operations | - |
| Playwright | Browser automation & testing | - |
| Chrome DevTools | Browser debugging | - |

## First Project Sequence

```text
ai-factory init          # Step 1: Install & configure
/aif                     # Step 2: Analyze project & set up context
/aif-architecture        # Step 3: Generate architecture guidelines
/aif-rules               # Step 4: (optional) Set project rules
/aif-roadmap             # Step 5: (recommended) Create roadmap
/aif-docs                # Step 6: (optional) Generate docs
/aif-ci                  # Step 7: (optional) Set up CI pipeline
```

## Update & Upgrade

```bash
ai-factory update          # Update skills to latest
ai-factory update --force  # Clean reinstall of base skills
ai-factory upgrade         # Migrate v1 → v2 naming
```

## Extension Management

```bash
ai-factory extension add ./my-extension      # Local
ai-factory extension add https://github.com/...  # Git
ai-factory extension add aif-ext-example     # npm
ai-factory extension list
ai-factory extension update
ai-factory extension remove my-extension
```

## Common Setup Questions

**Q: Which agents should I select?**
A: Select all agents you actively use. Skills are adapted for each agent's directory structure and config format.

**Q: Which MCP servers do I need?**
A: GitHub for any git project. Postgres only if using PostgreSQL. Playwright for web testing. Others as needed.

**Q: Should I install all skills?**
A: AI Factory installs core skills by default. Additional skills are discovered via `/aif` based on your project's tech stack.

**Q: How do I add skills later?**
A: Use `/aif` to re-analyze, or use `/aif-skill-generator <name>` to create custom skills, or `npx skills install --agent <agent> <name>` from skills.sh.

**Q: Can I use AI Factory with multiple agents?**
A: Yes! `ai-factory init --agents claude,cursor,codex` installs skills to all three with correct paths.

---

## Complete First-Project Sequence

### New project from scratch
```bash
# 1. Install AI Factory
npm i -g ai-factory

# 2. Create project directory
mkdir my-project && cd my-project
git init

# 3. Initialize
ai-factory init --agents claude --mcp github

# 4. Analyze and set up context
/aif                        # Creates DESCRIPTION.md, AGENTS.md, config.yaml

# 5. Architecture
/aif-architecture clean     # Choose: clean, ddd, microservices, monolith, layers

# 6. Roadmap
/aif-roadmap                # Strategic milestones

# 7. Rules
/aif-rules                  # Project conventions

# 8. Documentation (optional)
/aif-docs                   # README + docs/

# 9. CI/CD (optional)
/aif-ci github              # GitHub Actions

# 10. Docker (optional)
/aif-dockerize              # Dockerfile + compose
```

### Multi-agent setup
```bash
# Install for Claude Code + Cursor simultaneously
ai-factory init --agents claude,cursor --mcp github,postgres

# Skills appear in both:
# .claude/skills/aif*/SKILL.md
# .cursor/skills/aif*/SKILL.md
```

### What /aif creates (DOES NOT write code)
- `DESCRIPTION.md` — project description
- `AGENTS.md` — project map for AI agents
- `config.yaml` — user preferences
- `rules/base.md` — base project conventions

---

## Deep Documentation Access

When `AIF_DOCS_PATH` is set, read these files for deeper answers:

| Topic | File |
|---|---|
| Introduction | `$AIF_DOCS_PATH/1.Introduction.md` |
| Installation | `$AIF_DOCS_PATH/2.Installation.md` |
| Getting Started | `$AIF_DOCS_PATH/../ai-factory/docs/getting-started.md` |

**Always ask the user before reading external documentation.**
