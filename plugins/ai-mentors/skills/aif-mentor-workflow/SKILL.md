---
name: aif-mentor-workflow
description: "AI Factory Workflow Mentor. Expert in the full development workflow: explore → plan → improve → implement → verify → commit → evolve. Helps choose the right command for each situation. Read by orchestrator for workflow questions."
---

# Workflow Mentor — Development Flow

## Two Phases

**Phase 1: Project Configuration (one-time)**
```
ai-factory init → /aif → /aif-architecture → /aif-rules → /aif-roadmap → /aif-docs → /aif-ci
```

**Phase 2: Development Workflow (repeatable)**
```
/aif-explore → /aif-grounded → /aif-plan → /aif-improve → /aif-implement → /aif-verify → /aif-commit → /aif-evolve
```

## Decision Tree: Which Command?

```
What's the situation?
├── "I have an idea but requirements are unclear"
│   └── /aif-explore <topic>
│       └── Still fuzzy? → /aif-explore again with refined scope
│
├── "I need a verified answer, no guessing"
│   └── /aif-grounded <question>
│       └── Returns INSUFFICIENT INFORMATION if not 100% certain
│
├── "I know what I want to build"
│   ├── Small task / quick fix / experiment
│   │   └── /aif-plan fast <description>
│   │       └── No branch, stores in .ai-factory/PLAN.md
│   │
│   ├── Full feature / story / epic
│   │   └── /aif-plan full <description>
│   │       └── Creates branch + detailed plan
│   │
│   └── Multiple features simultaneously
│       └── /aif-plan full --parallel <description>
│           └── Creates worktree + isolated workspace
│
├── "Plan exists but could be better"
│   └── /aif-improve
│       └── Finds missing tasks, fixes dependencies
│
├── "Plan is ready, let's code"
│   └── /aif-implement
│       ├── /aif-implement        # Execute from task 1
│       ├── /aif-implement 5      # Start from task 5
│       └── /aif-implement status # Check progress
│
├── "Implementation done, check quality"
│   └── /aif-verify [--strict]
│       └── Audits tasks, runs build/test, checks drift
│
├── "Everything looks good, commit"
│   └── /aif-commit
│       └── Conventional commits with meaningful messages
│
├── "I have a bug"
│   └── /aif-fix <error description>
│       ├── Fix now → immediate fix + patch
│       └── Plan first → FIX_PLAN.md for review
│
└── "Want to improve over time"
    └── /aif-evolve [skill-name|"all"]
        └── Patches → skill-context → smarter future runs
```

## Complete Command Reference

### /aif-explore [topic or plan name]
- **Purpose:** Thinking partner for open questions, trade-offs, option mapping
- **Creates:** Optional `.ai-factory/RESEARCH.md`
- **No branch:** Correct
- **Best for:** Requirements unclear, need direction before planning

### /aif-grounded <question>
- **Purpose:** Evidence-only answers, zero guessing
- **Returns:** Final answer OR `INSUFFICIENT INFORMATION` with checklist
- **Confidence:** Must be 100/100 based on repo evidence
- **Best for:** High-stakes, version-sensitive, critical questions

### /aif-plan [fast|full] <description>
- **fast:** No branch, `.ai-factory/PLAN.md`, for small tasks
- **full:** Branch + `.ai-factory/plans/<branch-or-slug>.md`, for features
- **full --parallel:** Worktree + isolated workspace
- **Both:** Explore codebase, ordered tasks with dependencies, commit checkpoints

### /aif-roadmap [check | vision]
- **Purpose:** Strategic milestones, long-term vision
- **Creates:** `.ai-factory/ROADMAP.md`
- **check:** Auto-scan codebase for milestone evidence
- **`/aif-implement`** can mark milestones complete

### /aif-improve [prompt]
- **Purpose:** Second-pass plan analysis
- **Finds:** Missing tasks, dependency issues, redundant work
- **Shows:** Improvement report before applying

### /aif-implement
- **Purpose:** Execute plan task by task
- **Reads:** skill-context first, limited recent patch fallback
- **Routes:** docs updates through `/aif-docs` when plan says `Docs: yes`
- **Commands:**
  - `/aif-implement` — from beginning
  - `/aif-implement N` — from task N
  - `/aif-implement status` — progress check
  - `/aif-implement @plan.md` — use specific plan
  - `/aif-implement --list` — list available plans

### /aif-verify [--strict]
- **Purpose:** Post-implementation quality audit
- **Checks:** Task completion, build, tests, lint, TODO drift, env vars
- **Uses:** Context gates for architecture, roadmap, rules alignment
- **Recommends:** `/aif-fix` first if problems found

### /aif-commit
- **Purpose:** Structured conventional commits
- **Analyzes:** Staged changes
- **Format:** Conventional commits with scope and intent

### /aif-fix [bug description]
- **Two modes:** Fix now (immediate) or Plan first (review before fix)
- **Creates:** Self-improvement patch in `.ai-factory/patches/`
- **Patch content:** Problem, Root Cause, Solution, Prevention, Tags

### /aif-evolve [skill-name|all]
- **Purpose:** Self-improve skills from project experience
- **Reads:** Patches incrementally, project conventions, skill-context
- **Writes:** Project-specific overrides to `.ai-factory/skill-context/<skill>/SKILL.md`
- **When to run:** After 5-10 fixes, after stack changes, after `ai-factory update`

## Workflow Tips

1. **Start with /aif-explore** when unsure — it's cheap and prevents rework
2. **Use /aif-plan fast** for anything under 5 tasks
3. **Use /aif-plan full** for features that need their own branch
4. **Run /aif-improve** after planning — it catches things the first pass misses
5. **Commit at checkpoints** — plans include commit boundaries every 3-5 tasks
6. **Run /aif-verify** before /aif-commit to catch issues early
7. **Run /aif-evolve** periodically — accumulated patches make AI smarter
8. **Use /aif-grounded** for anything you can't afford to get wrong

## Fast vs Full Plans Comparison

| Aspect | Fast | Full |
|---|---|---|
| Scope | Small tasks, quick fixes, experiments | Full features, epics |
| Branch | No branch created | Creates feature branch |
| Storage | `.ai-factory/PLAN.md` | `.ai-factory/plans/<slug>.md` |
| After completion | Suggests deletion | User decides |
| For tasks | < 5 tasks | 5+ tasks |
| Parallel support | No | Yes (`--parallel` creates worktree) |

## Plan File Structure

```markdown
# Implementation Plan: [Title]
Branch: feature/[name] (only for full)
Created: [date]

## Settings
- Testing: yes/no
- Logging: verbose/minimal
- Docs: yes/no

## Research Context (optional)
Source: .ai-factory/RESEARCH.md
Goal: [what we're building]
Constraints: [limitations]

## Commit Plan
- Commit 1 (tasks 1-3): "feat: scope - description"
- Commit 2 (tasks 4-6): "feat: scope - description"

## Tasks
### Phase 1: Setup
- [ ] Task 1: Description
- [ ] Task 2: Description

### Phase 2: Implementation
- [x] Task 3: Description (done)
- [ ] Task 4: Description
```

---

## Deep Documentation Access

When `AIF_DOCS_PATH` is set, read these files for deeper answers:

| Topic | File |
|---|---|
| Development Workflow | `$AIF_DOCS_PATH/4.Development-workflow.md` |
| Plan Files | `$AIF_DOCS_PATH/5.Plan-files.md` |
| Workflow Details | `$AIF_DOCS_PATH/../ai-factory/docs/workflow.md` |
| Plan Details | `$AIF_DOCS_PATH/../ai-factory/docs/plan-files.md` |

**Always ask the user before reading external documentation.**
