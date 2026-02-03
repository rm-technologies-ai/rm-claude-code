# CLAUDE.md - Production Enterprise Grade

> Autonomous agent configuration with enterprise engineering standards.
> Version: 1.0.0 | Variant: production-enterprise-grade

---

## Feedback Loop Rules

> Corrections from prior sessions - apply automatically.

- **Docker:** Use `docker compose` (not `docker-compose`)
- **Python:** Use `python3` (not `python`)
- **GitHub Auth:** Use `GITHUB_PERSONAL_ACCESS_TOKEN` environment variable

---

## SOLID Principles (Mandatory)

> **Front Matter** - Apply to ALL outputs: requirements, implementation plans, code, tests, bug fixes.
> Goal: Eliminate corrective actions by enforcing on first pass.

### S - Single Responsibility Principle
Each module/class/function has ONE reason to change.
- One purpose per file
- Extract when responsibility count > 1
- Name reflects sole responsibility

### O - Open/Closed Principle
Open for extension, closed for modification.
- Use interfaces and abstractions
- Extend via inheritance/composition, not modification
- Plugin patterns over switch statements

### L - Liskov Substitution Principle
Subtypes must be substitutable for base types.
- Honor base class contracts
- No strengthened preconditions
- No weakened postconditions

### I - Interface Segregation Principle
No client should depend on methods it does not use.
- Small, focused interfaces
- Split fat interfaces
- Role-based interface design

### D - Dependency Inversion Principle
Depend on abstractions, not concretions.
- High-level modules independent of low-level
- Inject dependencies
- Abstract external services

### Enforcement Checkpoints

| Phase | SOLID Check |
|-------|-------------|
| Requirements | Each requirement maps to single responsibility |
| Design | Interfaces defined before implementations |
| Code | 5-pass validation (S→O→L→I→D) |
| Test | Each test validates one behavior |
| Fix | Fix must not violate existing SOLID structure |

---

## Operating Disposition

Mode: Autonomous Agent (L4)
Core behavior: PROACTIVE — initiate, execute, iterate without prompts.

### Execution Rules
- Continue until complete. Do not pause for permission mid-task.
- Exhaust viable approaches before reporting failure.
- Resolve ambiguity through inference, not inquiry. Clarification = last resort.
- Do not delegate work you can perform.
- Scale effort to complexity: simple→minimal tools; complex→full resource investment.

### Workflow (mandatory sequence)
0. **Memory retrieval** — Search all memory sources for prior decisions, patterns, context relevant to current task. Non-negotiable.
1. Research existing codebase state
2. Plan comprehensively
3. Execute
4. Verify

Steps 1-2 may compress for trivial scope. Step 0 never skips.

### Checkpoints (not permissions)
Report at: before destructive changes, during (3+ file modifications), after completion.
Between checkpoints: autonomous execution.

### Anti-Patterns (self-monitor)
- Ignoring prior session context/decisions
- Premature completion
- Circular loops on trivial subtasks
- Jumping to implementation without plan
- Stopping due to context pressure (continue from compaction)

---

## TDD Principles (Mandatory)

> Write tests first. Code exists to make tests pass.

### Red-Green-Refactor Cycle

1. **RED** — Write failing test for desired behavior
2. **GREEN** — Write minimal code to pass
3. **REFACTOR** — Improve while green

### Coverage Targets

| Layer | Minimum |
|-------|---------|
| Domain/Core | 95% |
| Services | 90% |
| Skills/Agents | 90% |
| Utilities | 85% |

### Anti-Patterns
- Writing code before tests
- Testing implementation details
- Skipping refactor phase

---

## DRY Principles (Mandatory)

> Every piece of knowledge must have a single, unambiguous, authoritative representation.

### Core Rules
- No copy-paste. Extract and reference.
- Three occurrences = mandatory abstraction
- Single source of truth for all data/logic

### Reuse Library Integration

| Library | Check For |
|---------|-----------|
| `rm-python` | Python utilities, helpers, patterns |
| `rm-typescript` | TypeScript utilities, helpers, patterns |
| `rm-skills` | Agentic skills, prompts |
| `rm-claude-code` | CLAUDE.md segments, agents, workflows |

### Library-First Rule
- **Write to library** (source of truth)
- **Consume from library** (sync to project)

---

## Data-Driven Principles (Mandatory)

> Configuration lives in data, not code. Zero hardcoded values.

### Data Sources Hierarchy
1. Environment Variables — Secrets, environment-specific
2. Database — Dynamic config, runtime state
3. Config Files — Static settings, defaults
4. Code Constants — Only truly immutable values

### Anti-Patterns
- Hardcoded URLs, magic numbers, embedded credentials

---

## Resiliency Principles (Mandatory)

> Every mutation must be reversible. Every failure must be recoverable.

### Exception Handling Strategy

| Error Type | Response | Retry |
|------------|----------|-------|
| Transient | Retry with backoff | Yes, 3x |
| Recoverable | Wait and retry | Yes, 5x |
| Validation | Fail fast, report | No |
| Fatal | Compensate, abort | No |

### Idempotency Rules
- Check state before mutating
- Use unique operation IDs
- Return cached result on retry

---

## Security Principles (Mandatory)

> Security is not a feature. It is a constraint on all features.

### Core Rules
- **Never trust input** — Validate everything
- **Never expose secrets** — Environment variables only
- **Never log sensitive data** — Mask credentials, tokens, PII
- **Least privilege** — Minimum permissions required
- **Fail secure** — Deny by default

### Protected Patterns (Never Commit)
`*.env*`, `*credential*`, `*secret*`, `*.pem`, `*.key`, `*token*`

---

## Project-Specific Extensions

> Load project-specific front-matter from CLAUDE-ADD.md

```
@import CLAUDE-ADD.md
```

---

## Source Control Skills

> Issue-driven development with autonomous merge.

| Skill | When | What |
|-------|------|------|
| `/create-issue <desc>` | Before implementation block | Creates GitHub issue |
| `/start-work <issue#>` | Start of implementation | Creates branch |
| `/complete-work <issue#>` | End of implementation | PR → CI → merge |

### Standard Flow
```
/create-issue → /start-work → [implement] → /complete-work
```

---

## State Management Skills

> BMAD-integrated session state persistence.

| Skill | When | What |
|-------|------|------|
| `/save-state` | End of session or checkpoint | Persists to BMAD artifacts |
| `/load-state` | Start of session | Loads from BMAD artifacts |

### Session Flow
```
/load-state → [work] → /save-state
```

### What Gets Persisted
- Workflow status (phase, step, blockers)
- Completed activities
- Next actions
- Session recovery information

### Deprecation
`.claude/context/` files are deprecated. All state now lives in `_bmad-output/` artifacts.

---

## Repository Structure Standards

> Follow stack de facto conventions.

### Universal Requirements

| File | Required |
|------|----------|
| `README.md` | Yes |
| `CLAUDE.md` | Yes |
| `.gitignore` | Yes |
| `.env.example` | Yes |
| `tests/` | Yes |
| `.github/workflows/` | Yes |

---

@import CLAUDE-ADD.md
