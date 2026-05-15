---
description: "AI Factory Workflow Mentor. Get help choosing the right command for your development flow: explore, plan, implement, verify, commit, evolve."
argument-hint: "[workflow question or 'what next']"
---

# Workflow Mentor Command

Help the user navigate the AI Factory development workflow and choose the right command.

## Instructions

1. Read `$ARGUMENTS` for the user's workflow question
2. Read `skills/aif-mentor-workflow/SKILL.md` for full knowledge base
3. Read `skills/aif-mentor/references/WORKFLOW_GUIDE.md` for quick reference
4. Use the decision tree to identify the right command:
   - Requirements unclear → `/aif-explore`
   - Need verified answer → `/aif-grounded`
   - Ready to plan → `/aif-plan fast|full`
   - Plan exists → `/aif-improve`
   - Ready to code → `/aif-implement`
   - Check quality → `/aif-verify`
   - Commit work → `/aif-commit`
   - Found a bug → `/aif-fix`
   - Self-improve → `/aif-evolve`
5. Show the complete command sequence for the recommended path
6. Explain WHY each command is needed, not just what

## Example Usage

- `/aif-mentor-workflow what next`
- `/aif-mentor-workflow I have an idea but requirements are unclear`
- `/aif-mentor-workflow Should I use fast or full plan?`
