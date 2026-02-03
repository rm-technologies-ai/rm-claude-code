# Tests

Validation tests for rm-claude-code library.

## Structure Validation

The CI workflow validates:
- Each variant has CLAUDE.md
- Each variant has DAG.md
- Each skill folder has SKILL.md
- DAG YAML is well-formed

## Future Tests

- DAG consistency checker (all references resolve)
- Checksum validation
- Circular dependency detection
- Orphan specification detection
