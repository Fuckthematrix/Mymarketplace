---
name: aif-mentor-skills
description: "AI Factory Skills Reference Mentor. Complete catalog of all AI Factory skills with usage examples, flags, and when to use each. Read by orchestrator for skill-related questions."
---

# Skills Mentor — Complete Command Catalog

## Workflow Skills (Core Loop)

### `/aif` — Project Setup
- **Purpose:** Analyze project, install skills, configure MCP, generate architecture
- **Modes:** Mode 1 (existing project), Mode 2 (new with description), Mode 3 (interactive)
- **Security:** Two-level scan for external skills (Python scanner + semantic review)
- **Creates:** DESCRIPTION.md, AGENTS.md, config.yaml, rules/base.md
- **IMPORTANT:** Does NOT implement code — only sets up context

### `/aif-explore [topic]` — Exploration
- **When:** Requirements unclear, need direction
- **Output:** Optional RESEARCH.md
- **No code changes**

### `/aif-grounded <question>` — Evidence Gate
- **When:** Must be 100% certain, no guessing
- **Output:** Answer or INSUFFICIENT INFORMATION
- **No code changes**

### `/aif-plan [fast|full] [description]` — Planning
- **fast:** Small tasks → `.ai-factory/PLAN.md`
- **full:** Full features → `.ai-factory/plans/<slug>.md` + branch
- **full --parallel:** Worktree isolation
- **Flags:** `--list`, `--cleanup <branch>`
- **Output:** Ordered tasks with dependencies + commit checkpoints

### `/aif-roadmap [check|vision]` — Strategic Planning
- **Creates:** `.ai-factory/ROADMAP.md`
- **check:** Auto-scan for milestone evidence
- **Updates:** `/aif-implement` marks milestones complete

### `/aif-improve [prompt]` — Plan Refinement
- **When:** Plan exists but needs polish
- **Also:** `@plan-file.md` for explicit plan path, `--list` for available plans
- **Output:** Improvement report, asks approval before applying

### `/aif-loop [new|resume|status|stop|list|history|clean]` — Reflex Loop
- **6 Phases:** PLAN → PRODUCE||PREPARE → EVALUATE → CRITIQUE → REFINE
- **State:** `.ai-factory/evolution/`
- **Requires:** Success criteria + max iterations confirmed before iteration 1
- **Stops:** threshold_reached, no_major_issues, iteration_limit, user_stop, stagnation
- **Default max iterations:** 4

### `/aif-implement` — Execute Plan
- **Variants:** `implement` (all), `implement N` (from task N), `implement status`, `implement @plan.md`
- **Features:** skill-context first, patch fallback, docs routing through `/aif-docs`

### `/aif-verify [--strict]` — Quality Audit
- **Checks:** Tasks COMPLETE/PARTIAL/NOT FOUND, build, test, lint, TODO drift, env vars
- **Context gates:** Architecture, roadmap, rules alignment
- **Recommends:** `/aif-fix` first when problems found

### `/aif-commit` — Structured Commits
- **Format:** Conventional commits with scope
- **Auto-analyzes:** Staged changes

### `/aif-fix [description]` — Bug Fix
- **Modes:** Fix now (immediate + patch) or Plan first (FIX_PLAN.md)
- **Patch:** `.ai-factory/patches/YYYY-MM-DD-HH.mm.md`
- **Patch structure:** Problem, Root Cause, Solution, Prevention, Tags

### `/aif-evolve [skill|all]` — Self-Improvement
- **Reads:** Patches incrementally (patch-cursor.json tracks progress)
- **Writes:** `.ai-factory/skill-context/<skill>/SKILL.md`
- **Workflow:** 8 steps from context loading to applying improvements
- **Stale cleanup:** Detects when upstream skills now cover project rules

## Utility Skills

### `/aif-architecture [clean|ddd|microservices|monolith|layers]`
- **Creates:** `.ai-factory/ARCHITECTURE.md`
- **Patterns:** Clean Architecture, DDD, Microservices, Monolith, Layers
- **Content:** Structure, dependency rules, code examples

### `/aif-docs [--web]`
- **Creates:** README + `docs/` structure from codebase
- **`--web`:** Also generates static HTML documentation site
- **Features:** Consolidates scattered markdown, keeps docs in sync

### `/aif-reference <url...> --name <name>`
- **Purpose:** Pull external docs into project-local references
- **Stores:** `.ai-factory/references/`
- **Use case:** External APIs, framework docs AI may not know

### `/aif-rules [rule text]` or `/aif-rules area:<name>`
- **Creates:** `.ai-factory/RULES.md` + `.ai-factory/rules/<area>.md`
- **Hierarchy:** `rules.<area>` > `rules/base.md` > `RULES.md`
- **Writer:** Only `/aif-rules` and `/aif` can write config rules entries

### `/aif-review`
- **Purpose:** Code review sidecar
- **Read-only:** Treats artifacts as context, doesn't modify them

### `/aif-security-checklist [category]`
- **Categories:** auth, prompt-injection, general
- **Based on:** OWASP Top 10 + project best practices
- **Tracks ignores:** `.ai-factory/SECURITY.md`

### `/aif-dockerize [--audit]`
- **Modes:** Generate, enhance, or audit Docker config
- **Templates:** Dockerfiles for Node, Python, Go, PHP; dockerignore; compose files

### `/aif-build-automation [makefile|taskfile|justfile|mage]`
- **Templates:** Per-language build files (Node, Python, Go, Rust, PHP, Ruby, Java, Gradle, Maven)
- **Adapts to:** Detected language, framework, package manager, Docker

### `/aif-ci [github|gitlab] [--enhance]`
- **Platforms:** GitHub Actions, GitLab CI
- **Languages:** Node, Python, Go, Rust, PHP, Java
- **Features:** Concurrency control, permissions, caching, security jobs

### `/aif-skill-generator [name or URL]`
- **Modes:** Generate skill from scratch or learn from documentation URLs
- **Security:** Includes security-scan.py for external skills
- **Templates:** basic, research, task, dynamic-context, visual

### `/aif-best-practices`
- **Purpose:** Read-only best practices review
- **Config-agnostic:** Works without config.yaml

### `/aif-grounded`
- **Purpose:** Reliability gate, prevents guessing
- **Config-agnostic:** Works without config.yaml

## Config-Aware vs Config-Agnostic

**Config-aware (read config.yaml):**
`/aif`, `/aif-plan`, `/aif-implement`, `/aif-verify`, `/aif-commit`, `/aif-review`, `/aif-roadmap`, `/aif-explore`, `/aif-loop`, `/aif-rules`, `/aif-architecture`, `/aif-docs`, `/aif-fix`, `/aif-improve`, `/aif-evolve`, `/aif-reference`, `/aif-security-checklist`

**Config-agnostic:**
`/aif-best-practices`, `/aif-build-automation`, `/aif-ci`, `/aif-dockerize`, `/aif-grounded`, `/aif-skill-generator`

## Skill Acquisition Strategy

```
1. Search skills.sh: npx skills search <name>
2. Found → Install: npx skills install --agent <agent> <name>
3. Security scan → python security-scan.py <path>
4. Not found → Generate: /aif-skill-generator <name>
5. Has docs? → Learn: /aif-skill-generator <url1> [url2]
```

---

## Deep Documentation Access

When `AIF_DOCS_PATH` is set, read these files for deeper answers:

| Topic | File |
|---|---|
| Core Skills | `$AIF_DOCS_PATH/10.AI-Core-Skills.md` |
| Usage | `$AIF_DOCS_PATH/3.Usage.md` |
| Skills Reference | `$AIF_DOCS_PATH/../ai-factory/docs/skills.md` |

**Always ask the user before reading external documentation.**
