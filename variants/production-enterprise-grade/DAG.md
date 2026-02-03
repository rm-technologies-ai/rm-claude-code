# DAG Catalog - Production Enterprise Grade

> Dependency graph for variant specification synchronization.

```yaml
variant: production-enterprise-grade
version: 1.0.0
root: CLAUDE.md
quality_tier: enterprise
enforcement: strict

dependencies:
  skills:
    - path: skills/create-issue/SKILL.md
      lazy_load: true
      required: true
      invoked_by: [CLAUDE.md]

    - path: skills/start-work/SKILL.md
      lazy_load: true
      required: true
      invoked_by: [CLAUDE.md]
      depends_on: [skills/create-issue]

    - path: skills/complete-work/SKILL.md
      lazy_load: true
      required: true
      invoked_by: [CLAUDE.md]
      depends_on: [skills/start-work]

    - path: skills/save-state/SKILL.md
      lazy_load: true
      required: true
      invoked_by: [CLAUDE.md]
      description: Persist session state to BMAD artifacts

    - path: skills/load-state/SKILL.md
      lazy_load: true
      required: true
      invoked_by: [CLAUDE.md]
      depends_on: [skills/save-state]
      description: Load session state from BMAD artifacts

  agents: []
    # Future agents:
    # - path: agents/solid-reviewer/AGENT.md
    # - path: agents/security-scanner/AGENT.md
    # - path: agents/test-runner/AGENT.md

  workflows: []
    # Future workflows:
    # - path: workflows/implementation-workflow.md
    # - path: workflows/review-workflow.md

  templates:
    - path: templates/CLAUDE-ADD.md
      required: true
      description: Project extension template

  hooks: []
    # Future hooks:
    # - path: hooks/pre-commit/
    # - path: hooks/post-write/

validation:
  consistency_check: required
  orphan_detection: enabled
  circular_dependency_check: enabled

workflow_sequence:
  implementation:
    - /create-issue
    - /start-work
    - "[implement with TDD]"
    - /complete-work

  session:
    - /load-state
    - "[work]"
    - /save-state

checksum: pending
last_validated: pending
```

## Dependency Graph

```
CLAUDE.md (root)
    │
    ├── skills/
    │   │
    │   ├── Source Control:
    │   │   ├── create-issue/SKILL.md
    │   │   │       ↓
    │   │   ├── start-work/SKILL.md
    │   │   │       ↓
    │   │   └── complete-work/SKILL.md
    │   │
    │   └── State Management:
    │       ├── save-state/SKILL.md ←→ BMAD artifacts
    │       └── load-state/SKILL.md ←→ BMAD artifacts
    │
    ├── templates/
    │   └── CLAUDE-ADD.md
    │
    └── @import CLAUDE-ADD.md (project-specific)
```

## Validation Rules

| Check | Status |
|-------|--------|
| All skill files exist | Pending |
| No circular dependencies | Verified |
| No orphaned specifications | Pending |
| Checksum current | Pending |

## Notes

- Skills are lazy-loaded on `/skill-name` invocation
- Agents and workflows to be added in future iterations
- CLAUDE-ADD.md is never overwritten during provisioning
