---
name: aif-mentor-troubleshoot
description: "AI Factory Troubleshooting Mentor. Expert in diagnosing and resolving AI Factory issues: workflow problems, configuration errors, skill conflicts, plan issues, and common gotchas. Read by orchestrator when user reports problems."
---

# Troubleshoot Mentor — Common Issues & Solutions

## Quick Diagnostic Checklist

When something isn't working, check in order:

1. **Is AI Factory initialized?** → `.ai-factory.json` exists?
2. **Is config.yaml present?** → `.ai-factory/config.yaml` exists and valid?
3. **Are skills installed?** → Check `.claude/skills/aif*/SKILL.md` files exist
4. **Is the plan file valid?** → Check for syntax errors in plan markdown
5. **Is git configured?** → `git.enabled: true` in config.yaml?
6. **Are MCP servers running?** → Check settings.json for MCP config
7. **Is Python available?** → Security scanner needs Python

---

## Common Issues

### Issue: `/aif-plan full` doesn't create a branch

**Causes:**
- `git.enabled: false` in config.yaml → Set to `true`
- `git.create_branches: false` → Set to `true`
- Not in a git repo → Run `git init` first
- Already on a feature branch → Full plan reuses existing branch
- Detached HEAD state → Checkout a branch first

**Solution:**
```bash
# Check git config
cat .ai-factory/config.yaml | grep -A5 git

# Fix
# Edit config.yaml: git.create_branches: true
```

### Issue: `/aif-implement` can't find a plan

**Causes:**
- No plan was created → Run `/aif-plan fast <desc>` or `/aif-plan full <desc>` first
- Plan was moved or deleted → Check `.ai-factory/PLAN.md` or `.ai-factory/plans/`
- Config path was customized → Check `paths.plan` and `paths.plans` in config.yaml

**Solution:**
```bash
/aif-implement --list              # List available plans
/aif-implement @path/to/plan.md    # Use explicit plan path
```

### Issue: `/aif-commit` has nothing to commit

**Causes:**
- No changes staged → Stage changes first with `git add`
- Plan didn't include commit checkpoint → Manual commit with `/aif-commit`
- Changes already committed → Check `git status`

**Solution:**
```bash
git status                    # Check working tree
git add -A                    # Stage all changes
/aif-commit                   # Now commit
```

### Issue: `/aif-verify` reports tasks as NOT FOUND

**Causes:**
- Implementation didn't follow plan exactly → Expected files/code not present
- Task description was too vague → Verify manually, re-plan if needed
- Implementation diverged from plan → Accept partial, or re-implement

**Solution:**
```bash
# Check specific task
/aif-verify --strict          # Get detailed report

# Fix missing tasks
/aif-implement N              # Re-run specific task

# Or update plan to match reality
/aif-improve "adjust task N to match actual implementation"
```

### Issue: External skill security scan fails

**BLOCKED (exit 1):**
- Critical threats detected → Skill is deleted automatically
- Do NOT use this skill → Find alternative or generate custom

**WARNINGS (exit 2):**
- Suspicious patterns → Read the skill yourself (Level 2 review)
- Decide: accept risk or reject → User must explicitly confirm
- Can run with `--strict` for tighter scanning

```bash
# Re-scan
python3 .claude/skills/aif-skill-generator/scripts/security-scan.py <path>

# Strict mode (code blocks treated as real threats)
python3 .claude/skills/aif-skill-generator/scripts/security-scan.py --strict <path>
```

### Issue: `/aif-loop` keeps looping without converging

**Causes:**
- Rules are too strict → Lower threshold or relax rules
- Max iterations too low → Increase (confirm during setup)
- Stagnation → Rules may conflict, check for contradictory criteria

**Solution:**
```bash
/aif-loop status              # Check current state
/aif-loop stop                # Stop the loop

# Adjust and restart
/aif-loop new <task>          # With revised criteria
```

### Issue: `/aif-evolve` removes useful skill-context rules

**Cause:** Upstream skill was updated and now covers the same behavior

**Solution:**
- Check the evolution log in `.ai-factory/evolutions/`
- If rule was wrongly removed, restore from git history
- Add the rule to `.ai-factory/RULES.md` instead (survives evolution)

### Issue: MCP server not connecting

**Causes:**
- Environment variable not set → `GITHUB_TOKEN`, `DATABASE_URL`, etc.
- Wrong format in settings.json → Check runtime-specific format
- npm not in PATH → Use full path to npx

**Solution:**
```bash
# Check env vars
echo $GITHUB_TOKEN
echo $DATABASE_URL

# Check MCP config
cat .claude/settings.json     # Claude Code
cat .vscode/mcp.json          # GitHub Copilot
```

### Issue: `/aif` tries to implement the project

**Cause:** Misunderstanding of the `/aif` scope

**Solution:** `/aif` ONLY sets up context. It:
- Creates DESCRIPTION.md, AGENTS.md, config.yaml
- Installs skills and configures MCP
- Generates architecture via `/aif-architecture`
- Does NOT create src/, app/, or any code files

### Issue: Config.yaml keeps getting overwritten

**Cause:** Running `/aif` again does a full refresh

**Solution:**
- `/aif` uses `update-config.mjs` with merge mode for existing config
- Custom keys outside managed schema are preserved
- Only managed keys (language, paths, git, rules.base) are updated

### Issue: Plan tasks have wrong dependencies

**Solution:**
```bash
/aif-improve "fix task dependencies"     # Auto-detect and fix
# Or manually edit the plan file
```

### Issue: `/aif-implement` skips tasks

**Causes:**
- Tasks marked as `[x]` in plan → Already considered done
- Task requires unmet dependency → Implement dependency first
- `/aif-implement N` starts from N, skipping earlier tasks

**Solution:**
```bash
/aif-implement status          # Check which tasks are marked done
/aif-implement 1               # Force start from task 1
```

---

## Recovery Procedures

### Reset a stuck workflow
```bash
# Remove active plan
rm .ai-factory/PLAN.md

# Reset loop state
rm -rf .ai-factory/evolution/current.json

# Start fresh
/aif-plan fast <description>
```

### Reset skill-context
```bash
# Remove all evolved contexts
rm -rf .ai-factory/skill-context/

# Reset evolution cursor
rm .ai-factory/evolutions/patch-cursor.json

# Re-evolve from scratch
/aif-evolve all
```

### Full reset (nuclear option)
```bash
# Remove all AI Factory state
rm -rf .ai-factory/ .ai-factory.json

# Re-initialize
ai-factory init
/aif
```

---

## Getting Help

When the troubleshoot mentor can't resolve:
1. Check AI Factory docs at the configured documentation path
2. Search GitHub issues: `https://github.com/lee-to/ai-factory/issues`
3. Ask with full context: `.ai-factory.json` content, error message, command used

---

## Diagnostic Commands

```bash
cat .ai-factory.json | head -20      # AI Factory state
cat .ai-factory/config.yaml           # Configuration
cat .ai-factory/PLAN.md | head -20    # Active plan
cat .ai-factory/evolution/current.json # Loop state
git status                            # Git status
git branch -a                         # Branches
ls .claude/skills/aif*/               # Installed skills
```

---

## Deep Documentation Access

When `AIF_DOCS_PATH` is set, all documentation files may be relevant for cross-cutting issues. Key files:

| Topic | File |
|---|---|
| All Documentation | `$AIF_DOCS_PATH/*.md` |
| All Detailed Docs | `$AIF_DOCS_PATH/../ai-factory/docs/*.md` |

**Always ask the user before reading external documentation.**
