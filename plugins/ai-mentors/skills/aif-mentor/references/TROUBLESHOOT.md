# AI Factory — Troubleshooting Guide

## Top 10 Issues

### 1. `/aif-plan full` doesn't create branch
→ Check `git.enabled: true` and `git.create_branches: true` in config.yaml

### 2. `/aif-implement` can't find plan
→ Run `/aif-plan` first, or use `/aif-implement @path/to/plan.md`

### 3. `/aif-commit` nothing to commit
→ Stage changes first: `git add`, then `/aif-commit`

### 4. `/aif-verify` reports NOT FOUND
→ Implementation diverged from plan. Re-run task or update plan with `/aif-improve`

### 5. External skill BLOCKED by security scan
→ Critical threats detected. Skill deleted. Find alternative.

### 6. `/aif-loop` won't converge
→ Stop with `/aif-loop stop`, revise rules/thresholds, restart

### 7. MCP server not connecting
→ Check env vars ($GITHUB_TOKEN etc) and settings.json format

### 8. `/aif` tries to implement
→ `/aif` ONLY sets up context. Use `/aif-plan` + `/aif-implement` for code

### 9. Config.yaml overwritten
→ `/aif` merges, doesn't replace. Custom keys preserved.

### 10. Skill-context rules removed by evolve
→ Upstream now covers them. Check evolution log, restore from git if wrong.

## Recovery Commands

```bash
# Reset stuck workflow
rm .ai-factory/PLAN.md

# Reset loop
/aif-loop stop

# Reset skill-context
rm -rf .ai-factory/skill-context/
/aif-evolve all

# Full reset
rm -rf .ai-factory/ .ai-factory.json
ai-factory init
/aif
```

## Diagnostic Checks

```bash
# AI Factory state
cat .ai-factory.json | head -20

# Config
cat .ai-factory/config.yaml

# Active plan
cat .ai-factory/PLAN.md | head -20

# Loop state
cat .ai-factory/evolution/current.json

# Git status
git status
git branch -a

# Skills installed
ls .claude/skills/aif*/
```
