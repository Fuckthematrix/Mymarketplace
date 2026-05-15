---
description: "AI Factory Config Mentor. Get help with config.yaml, .ai-factory.json, MCP setup, paths, rules hierarchy, and project structure."
argument-hint: "[config question or file name]"
---

# Config Mentor Command

Provide expert guidance on AI Factory configuration and project structure.

## Instructions

1. Read `$ARGUMENTS` for the user's configuration question
2. Read `skills/aif-mentor-config/SKILL.md` for full knowledge base
3. Read `skills/aif-mentor/references/CONFIG_GUIDE.md` for quick reference
4. Provide guidance covering:
   - `.ai-factory.json` (package-managed CLI state)
   - `.ai-factory/config.yaml` (user-editable preferences)
   - MCP configuration and runtime-specific formats
   - Rules hierarchy (area > base > RULES.md)
   - Project structure after init
   - Artifact ownership (which command owns which file)
   - Extension management
5. Include exact config snippets and file paths

## Example Usage

- `/aif-mentor-config How to change default branch?`
- `/aif-mentor-config config.yaml explained`
- `/aif-mentor-config MCP server setup`
- `/aif-mentor-config rules hierarchy`
