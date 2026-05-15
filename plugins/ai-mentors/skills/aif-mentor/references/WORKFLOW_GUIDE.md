# AI Factory — Workflow Decision Guide

## Which Command Should I Use?

### Starting Point
| Situation | Command | Why |
|---|---|---|
| New to project | `/aif-mentor` | Get oriented |
| Need to set up AI Factory | `/aif` | Analyze & configure |
| Requirements unclear | `/aif-explore <topic>` | Think before planning |
| Need verified answer | `/aif-grounded <question>` | Zero guessing |
| Ready to plan | `/aif-plan fast\|full <desc>` | Spec-driven development |
| Improve existing plan | `/aif-improve` | Second-pass analysis |

### During Development
| Situation | Command | Why |
|---|---|---|
| Execute plan | `/aif-implement` | Task-by-task execution |
| Check quality | `/aif-verify` | Audit against plan |
| Commit work | `/aif-commit` | Structured commits |
| Found a bug | `/aif-fix <error>` | Fix + learn |
| Iterate on quality | `/aif-loop new <task>` | Strict quality gates |

### Project Setup & Maintenance
| Situation | Command | Why |
|---|---|---|
| Architecture guidelines | `/aif-architecture` | Structure & dependency rules |
| Strategic milestones | `/aif-roadmap` | Long-term planning |
| Project conventions | `/aif-rules` | Codify best practices |
| Generate documentation | `/aif-docs` | README + docs tree |
| Set up CI/CD | `/aif-ci [github\|gitlab]` | Pipeline configuration |
| Docker configuration | `/aif-dockerize` | Containerize project |
| Build automation | `/aif-build-automation` | Make/Task/Just/Mage files |
| External docs reference | `/aif-reference <url>` | Local knowledge from URLs |
| Learn from experience | `/aif-evolve` | Patches → smarter skills |
| Create custom skill | `/aif-skill-generator` | Generate or learn |
| Security audit | `/aif-security-checklist` | OWASP-based review |

## Fast vs Full Plans

| Aspect | Fast | Full |
|---|---|---|
| Scope | Small tasks, quick fixes | Full features, epics |
| Branch | No branch created | Creates feature branch |
| Storage | `.ai-factory/PLAN.md` | `.ai-factory/plans/<slug>.md` |
| After completion | Offer to delete | User decides to keep |
| Best for | < 5 tasks | 5+ tasks |

## Plan File Structure

```markdown
# Implementation Plan: [Title]
Branch: feature/[name] (full plans only)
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
