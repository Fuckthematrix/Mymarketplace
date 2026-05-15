# AI Factory — Setup Quick Guide

## Installation
```bash
npm i -g ai-factory        # or bun/pnpm/yarn
npx ai-factory init        # or without install
```

## Init Options
```bash
ai-factory init                                    # Interactive
ai-factory init --agents claude,codex              # Specific agents
ai-factory init --agents claude --mcp github,postgres  # With MCP
ai-factory init --agents cursor --skills commit,plan    # Specific skills
ai-factory init --agents claude --no-skills --mcp github # Skills only via /aif
```

## First Project Flow
```
1. ai-factory init       → Install skills + configure MCP
2. /aif                  → Analyze project, generate DESCRIPTION.md + AGENTS.md
3. /aif-architecture     → Generate architecture guidelines
4. /aif-roadmap          → Create strategic milestones
5. /aif-rules            → Codify project conventions
6. (optional) /aif-docs  → Generate documentation
7. (optional) /aif-ci    → Set up CI/CD pipeline
8. (optional) /aif-dockerize → Containerize project
```

## CLI Commands
```bash
ai-factory init                  # Initialize project
ai-factory update                # Update skills
ai-factory update --force        # Clean reinstall
ai-factory upgrade               # Migrate v1 → v2
ai-factory extension add <path>  # Add extension
ai-factory extension list        # List extensions
ai-factory extension update      # Update extensions
ai-factory extension remove <n>  # Remove extension
```

## Supported Agents
Claude Code, Cursor, Windsurf, Roo Code, Kilo Code, Antigravity, OpenCode, Warp, Zencoder, Codex CLI, GitHub Copilot, Gemini CLI, Junie, Qwen Code, Codex app, + Universal

## MCP Servers
| Server | Env Var | Use Case |
|---|---|---|
| GitHub | GITHUB_TOKEN | PRs, issues, repo ops |
| Postgres | DATABASE_URL | Database queries |
| Filesystem | - | Advanced file ops |
| Playwright | - | Browser automation |
| Chrome DevTools | - | Browser debugging |

## Skill Acquisition
```
1. npx skills search <name>        → Find on skills.sh
2. npx skills install <name>       → Install
3. python security-scan.py <path>  → Scan (REQUIRED)
4. /aif-skill-generator <name>     → Generate custom
5. /aif-skill-generator <url>      → Learn from docs
```
