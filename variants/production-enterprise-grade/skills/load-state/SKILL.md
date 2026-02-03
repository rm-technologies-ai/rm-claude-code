---
name: load-state
description: Load session state from BMAD workflow artifacts. Reads workflow status, completed activities, and recovery info to resume work seamlessly.
argument-hint: [--full]
---

# Load State Skill

Resume session from BMAD workflow state.

## Usage

```
/load-state [options]
```

## Options

- `--full` - Show complete state including all completed activities

## How It Works

Reads BMAD state management artifacts to restore session context.

### Source Artifacts

| Artifact | Path | Information |
|----------|------|-------------|
| Project State | `_bmad-output/project-state-*.md` | Workflow, recovery, activities |
| PRD | `_bmad-output/prd-*.md` | Requirements context |
| CLAUDE.md | `CLAUDE.md` | Operational rules |

## Operations

Execute in order.

### Step 1: Locate Project State

Find the project state file:

```bash
ls _bmad-output/project-state-*.md
```

### Step 2: Parse BMAD Workflow Status

Extract from YAML block:

```yaml
current_phase: <phase>
current_step: <step>
next_step: <next>
blockers: [<blockers>]
operational_mode: <mode>
```

### Step 3: Parse Session Recovery Information

Extract from YAML block:

```yaml
last_agent: <agent>
last_activity: <activity>
last_artifact: <artifact>
recovery_point: <point>
context_files:
  - <file1>
  - <file2>
```

### Step 4: Parse Recent Activities

Extract from Completed Activities section:
- Today's activities
- Yesterday's activities (if relevant)

### Step 5: Parse Next Actions

Extract numbered list from Next Actions section.

### Step 6: Verify State

Check:
- [ ] Referenced files exist
- [ ] Git branch matches (if tracked)
- [ ] No major conflicts with current state

### Step 7: Present Summary

```markdown
## State Loaded

**Project**: <project_name>
**State File**: _bmad-output/project-state-<name>.md (v1.2.3)
**Last Updated**: <timestamp>

---

### Workflow Status

| Property | Value |
|----------|-------|
| Phase | <current_phase> |
| Step | <current_step> |
| Next | <next_step> |
| Mode | <operational_mode> |
| Blockers | <blockers or "None"> |

---

### Recovery Point

```yaml
last_agent: <agent>
last_activity: <activity>
last_artifact: <artifact>
recovery_point: <point>
```

---

### Recent Activities

- [x] <recent activity 1>
- [x] <recent activity 2>
- [x] <recent activity 3>
...

---

### Next Actions

1. <next action 1>
2. <next action 2>
3. <next action 3>

---

### Context Files

| File | Status |
|------|--------|
| <file1> | ✅ Exists |
| <file2> | ✅ Exists |

---

**Actions**: `continue` | `review <section>` | `status`
```

## Quick Actions

After loading:

| Command | Action |
|---------|--------|
| `continue` | Execute first next action |
| `review activities` | Show all completed activities |
| `review requirements` | Show PRD requirements |
| `status` | Show current git/file status |

## Conflict Detection

If current state differs from saved:

```markdown
## State Conflict Detected

| Aspect | Saved | Current |
|--------|-------|---------|
| Branch | <saved> | <current> |
| Last commit | <saved> | <current> |
| Uncommitted | <saved count> | <current count> |

### Options
1. **Use saved** - Trust BMAD state, align to it
2. **Use current** - Update BMAD state to current reality
3. **Review** - Inspect differences before deciding
```

## Workflow Integration

```
/load-state
      │
      ▼
┌─────────────────────────────────────────┐
│ 1. Find _bmad-output/project-state-*.md │
│ 2. Parse BMAD Workflow Status           │
│ 3. Parse Session Recovery Info          │
│ 4. Parse Recent Activities              │
│ 5. Parse Next Actions                   │
└─────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────┐
│ 6. Verify state:                        │
│    - Files exist                        │
│    - No conflicts                       │
│    - Branch alignment                   │
└─────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────┐
│ 7. Present summary:                     │
│    - Workflow status                    │
│    - Recovery point                     │
│    - Recent activities                  │
│    - Next actions                       │
└─────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────┐
│ 8. User chooses:                        │
│    - Continue from next action          │
│    - Review specific section            │
│    - Check status                       │
└─────────────────────────────────────────┘
```

## Deprecation Notice

**Deprecated**: `.claude/context/` file loading

This skill replaces `/load-context`. The following are no longer used:
- `.claude/context/*.md` files
- `--list` option (no longer multiple files)
- `--file` option (single state file per project)

## Automatic Loading

For new sessions, consider adding to CLAUDE.md:

```markdown
## Session Start

On session start, automatically execute:
1. Read _bmad-output/project-state-*.md
2. Present workflow status and next actions
```

This provides seamless continuation without explicit `/load-state`.

## References

@_bmad-output/project-state-*.md
@_bmad-output/prd-*.md
@CLAUDE.md
@.claude/skills/save-state/SKILL.md
