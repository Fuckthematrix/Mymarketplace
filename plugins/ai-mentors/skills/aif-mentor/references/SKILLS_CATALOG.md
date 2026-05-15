# AI Factory — Complete Skills Catalog

## All Skills Quick Reference

| Skill | Type | Config | Purpose |
|---|---|---|---|
| `/aif` | Workflow | Aware | Project setup & analysis |
| `/aif-explore` | Workflow | Aware | Exploration & trade-offs |
| `/aif-grounded` | Workflow | Agnostic | Evidence-only answers |
| `/aif-plan` | Workflow | Aware | Spec-driven planning |
| `/aif-roadmap` | Workflow | Aware | Strategic milestones |
| `/aif-improve` | Workflow | Aware | Plan refinement |
| `/aif-loop` | Workflow | Aware | Strict iterative quality loop |
| `/aif-implement` | Workflow | Aware | Execute plan tasks |
| `/aif-verify` | Workflow | Aware | Post-implementation audit |
| `/aif-commit` | Workflow | Aware | Structured commits |
| `/aif-fix` | Workflow | Aware | Bug fix + patches |
| `/aif-evolve` | Workflow | Aware | Self-improve from patches |
| `/aif-architecture` | Utility | Aware | Architecture guidelines |
| `/aif-docs` | Utility | Aware | Documentation generation |
| `/aif-reference` | Utility | Aware | External docs to local |
| `/aif-rules` | Utility | Aware | Project conventions |
| `/aif-review` | Utility | Aware | Code review |
| `/aif-security-checklist` | Utility | Aware | OWASP security audit |
| `/aif-dockerize` | Utility | Agnostic | Docker configuration |
| `/aif-build-automation` | Utility | Agnostic | Build tool generation |
| `/aif-ci` | Utility | Agnostic | CI/CD pipelines |
| `/aif-skill-generator` | Utility | Agnostic | Create custom skills |
| `/aif-best-practices` | Utility | Agnostic | Best practices review |
| `/aif-qa` | Utility | Aware | QA testing |
| `/aif-rules-check` | Utility | Aware | Rules compliance check |

## Skill Details

### `/aif` — Project Setup
**Flags:** `[project description]`
**Creates:** DESCRIPTION.md, AGENTS.md, config.yaml, rules/base.md, ARCHITECTURE.md
**Security:** Two-level scan for external skills
**Modes:** Existing project / New with description / Interactive

### `/aif-explore` — Exploration
**Args:** `[topic or plan name]`
**Creates:** Optional RESEARCH.md
**No code changes** — thinking partner only

### `/aif-grounded` — Evidence Gate
**Args:** `<question or task>`
**Returns:** Answer (100/100 confidence) or INSUFFICIENT INFORMATION
**No code changes**

### `/aif-plan` — Planning
**Args:** `[fast|full] <description>`
**Flags:** `--parallel`, `--list`, `--cleanup <branch>`
**Creates:** PLAN.md (fast) or plans/<slug>.md (full) + branch (full)
**Two modes:** fast (small) / full (features)

### `/aif-roadmap` — Strategic Planning
**Args:** `[check | vision or requirements]`
**Creates:** ROADMAP.md
**check mode:** Auto-scan for milestone evidence

### `/aif-improve` — Plan Refinement
**Args:** `[prompt]`, `[@plan-file]`, `[--list]`
**Reads:** Active plan or explicit path
**Output:** Improvement report → approval → apply

### `/aif-loop` — Reflex Loop
**Subcommands:** `new`, `resume`, `status`, `stop`, `list`, `history`, `clean`
**Phases:** PLAN → PRODUCE||PREPARE → EVALUATE → CRITIQUE → REFINE
**State:** .ai-factory/evolution/
**Requires:** Confirmed criteria + max iterations before iteration 1

### `/aif-implement` — Execute Plan
**Args:** `[task-number]`, `[@plan-file]`, `[--list]`, `[status]`
**Features:** skill-context first, docs routing, patch fallback

### `/aif-verify` — Quality Audit
**Flags:** `--strict`
**Checks:** Tasks, build, test, lint, TODO drift, env vars, context gates

### `/aif-commit` — Structured Commits
**Format:** Conventional commits
**Auto-analyzes:** Staged changes

### `/aif-fix` — Bug Fix
**Args:** `[bug description]`
**Modes:** Fix now / Plan first
**Creates:** Patch in .ai-factory/patches/

### `/aif-evolve` — Self-Improvement
**Args:** `[skill-name | all | fix | implement]`
**Reads:** Patches incrementally via patch-cursor.json
**Writes:** skill-context/<skill>/SKILL.md

### `/aif-architecture` — Architecture
**Args:** `[clean|ddd|microservices|monolith|layers]`
**Creates:** ARCHITECTURE.md

### `/aif-docs` — Documentation
**Flags:** `--web` (static HTML site)
**Creates:** README + docs/ structure

### `/aif-reference` — External Docs
**Args:** `<url...> --name <name>`
**Stores:** .ai-factory/references/

### `/aif-rules` — Conventions
**Args:** `[rule text]`, `[area:<name>]`
**Creates:** RULES.md + rules/<area>.md

### `/aif-ci` — CI/CD
**Args:** `[github|gitlab]`, `[--enhance]`
**Languages:** Node, Python, Go, Rust, PHP, Java

### `/aif-dockerize` — Docker
**Flags:** `--audit`
**Templates:** Dockerfiles, compose files, scripts

### `/aif-build-automation` — Build Tools
**Args:** `[makefile|taskfile|justfile|mage]`
**Languages:** Node, Python, Go, Rust, PHP, Ruby, Java

### `/aif-skill-generator` — Custom Skills
**Args:** `[name or URL]`
**Templates:** basic, research, task, dynamic-context, visual
**Security:** Includes security-scan.py

### `/aif-security-checklist` — Security Audit
**Args:** `[auth|prompt-injection|category]`
**Based on:** OWASP Top 10
**Tracks ignores:** SECURITY.md
