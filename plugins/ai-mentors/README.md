# AI Mentors

AI Factory Mentor Lab — 7 specialized mentors that help you use AI Factory effectively.

## The 7 Mentors

| Mentor | Domain | Command |
|---|---|---|
| Orchestrator | Main entry point, routes to specialists | `/aif-mentor <question>` |
| Setup | Installation, init, agent selection | `/aif-mentor-setup` |
| Workflow | Development flow: explore → commit | `/aif-mentor-workflow` |
| Skills | Complete command catalog | `/aif-mentor-skills` |
| Config | Configuration, MCP, project structure | `/aif-mentor-config` |
| Advanced | Loops, subagents, CI/CD, Docker | `/aif-mentor-advanced` |
| Troubleshoot | Diagnostics and issue resolution | `/aif-mentor-troubleshoot` |

## Installation

```bash
/plugin install ai-mentors@MyMarketplace
```

## Usage

Ask any AI Factory question through the orchestrator:

```
/aif-mentor I'm new here, where do I start?
/aif-mentor What should I do next?
/aif-mentor How does /aif-loop work?
```

Or go directly to a specialist:

```
/aif-mentor-workflow Should I use fast or full plan?
/aif-mentor-troubleshoot /aif-plan full doesn't create branch
```

## Plugin Structure

```
ai-mentors/
├── .claude-plugin/plugin.json
├── commands/                        # 7 slash commands
│   ├── aif-mentor.md
│   ├── aif-mentor-setup.md
│   ├── aif-mentor-workflow.md
│   ├── aif-mentor-skills.md
│   ├── aif-mentor-config.md
│   ├── aif-mentor-advanced.md
│   └── aif-mentor-troubleshoot.md
├── skills/                          # Knowledge base
│   ├── aif-mentor/                  # Orchestrator + references
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── SETUP_GUIDE.md
│   │       ├── WORKFLOW_GUIDE.md
│   │       ├── SKILLS_CATALOG.md
│   │       ├── CONFIG_GUIDE.md
│   │       ├── ADVANCED_TOPICS.md
│   │       └── TROUBLESHOOT.md
│   ├── aif-mentor-setup/SKILL.md
│   ├── aif-mentor-workflow/SKILL.md
│   ├── aif-mentor-skills/SKILL.md
│   ├── aif-mentor-config/SKILL.md
│   ├── aif-mentor-advanced/SKILL.md
│   └── aif-mentor-troubleshoot/SKILL.md
├── templates/
│   └── PROJECT_STATE.md
└── README.md
```

## Optional: Connect to AI Factory Docs

Set `AIF_DOCS_PATH` to enable deep documentation reads:

```bash
export AIF_DOCS_PATH=/path/to/AI-Factory/Documentation
```

## License

MIT
