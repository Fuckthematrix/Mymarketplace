# AI Factory — Advanced Topics Reference

## Reflex Loop (`/aif-loop`)

### Commands
`new <task>` | `resume [alias]` | `status` | `stop` | `list` | `history` | `clean`

### Phases
PLAN → PRODUCE||PREPARE → EVALUATE → CRITIQUE → REFINE

### State Files
- `.ai-factory/evolution/current.json` — Active loop pointer
- `.ai-factory/evolution/<alias>/run.json` — Loop state
- `.ai-factory/evolution/<alias>/history.jsonl` — Event log
- `.ai-factory/evolution/<alias>/artifact.md` — Generated output

### Rule Severities
- `fail` (weight 2) — Blocks pass
- `warn` (weight 1) — Lowers score
- `info` (weight 0) — Tracked only

### Score
`score = sum(passed_weights) / sum(all_active_weights)`

### Stop Conditions
threshold_reached → completed | no_major_issues → completed | iteration_limit → stopped | user_stop → stopped | stagnation → stopped | phase_error → failed

## Subagents (Claude Code)

### Top-Level Agents
- `plan-coordinator` — Iteratively polishes plans
- `implement-coordinator` — Dispatches parallel workers

### Loop Agents
- `loop-orchestrator` (sonnet) — Decides next phase
- `loop-planner` (haiku) — Iteration plan
- `loop-producer` (inherit) — Generate artifact
- `loop-evaluator` (inherit) — Score against rules
- `loop-critic` (sonnet) — Fix instructions
- `loop-refiner` (inherit) — Apply fixes
- `loop-test-prep` (haiku) — Test checks
- `loop-perf-prep` (haiku) — Performance checks
- `loop-invariant-prep` (haiku) — Consistency checks

### Sidecars
- `best-practices-sidecar` — Read-only review
- `commit-preparer` (sonnet) — Commit prep
- `docs-auditor` (sonnet) — Docs drift check
- `review-sidecar` — Code review
- `security-sidecar` — Security audit

## Skill Evolution

### Learning Loop
`/aif-fix → patches → /aif-evolve → skill-context → better runs`

### Patch Format
```markdown
# Bug Title
Date | Files | Severity
## Problem | Root Cause | Solution | Prevention | Tags
```

### Evolution Steps
0. Load context → 1. Read patches → 2. Read base skill → 3. Compare → 4. Show stale → 5. Analyze gaps → 6. Generate → 7. Apply → 8. Suggest next

### Skill-context
`.ai-factory/skill-context/<skill>/SKILL.md`
- Survives update, higher priority than base, cumulative

### When to Evolve
After 5-10 fixes | Stack changes | Recurring bugs | After `ai-factory update`

## Security Scanning

### Two-Level System
**Level 1 (Python):** Deterministic pattern matching → CLEAN/BLOCKED/WARNINGS
**Level 2 (Semantic):** You read and verify intent

### Threat Categories
Prompt injection | Data exfiltration | Stealth | Destructive commands | Config tampering | Encoded payloads | Social engineering | Hidden comments

### Scan Commands
```bash
python3 security-scan.py <path>          # Normal
python3 security-scan.py --strict <path> # Strict (code blocks = threats)
```
