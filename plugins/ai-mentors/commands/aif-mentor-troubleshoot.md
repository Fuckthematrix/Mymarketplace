---
description: "AI Factory Troubleshoot Mentor. Diagnose and resolve AI Factory issues: workflow problems, config errors, skill conflicts, and common gotchas."
argument-hint: "[error description or 'diagnose']"
---

# Troubleshoot Mentor Command

Diagnose and resolve AI Factory issues.

## Instructions

1. Read `$ARGUMENTS` for the error or issue description
2. Read `skills/aif-mentor-troubleshoot/SKILL.md` for full knowledge base
3. Read `skills/aif-mentor/references/TROUBLESHOOT.md` for quick reference
4. Run the quick diagnostic checklist:
   - Is AI Factory initialized? (`.ai-factory.json` exists?)
   - Is config.yaml present and valid?
   - Are skills installed?
   - Is the plan file valid?
   - Is git configured?
   - Are MCP servers running?
   - Is Python available?
5. Match against common issues:
   - Branch not created → check git config
   - Plan not found → check plan paths
   - Nothing to commit → stage changes first
   - Tasks NOT FOUND → implementation divergence
   - Loop won't converge → adjust rules
   - MCP not connecting → check env vars
6. Provide step-by-step fix instructions
7. Offer recovery procedures if needed

## Example Usage

- `/aif-mentor-troubleshoot diagnose`
- `/aif-mentor-troubleshoot /aif-plan full doesn't create branch`
- `/aif-mentor-troubleshoot MCP server not connecting`
- `/aif-mentor-troubleshoot /aif-implement can't find plan`
