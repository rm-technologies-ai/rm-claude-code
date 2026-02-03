---
name: start-work
description: Begin implementation block. Syncs main, fetches issue context, creates feature branch.
argument-hint: <issue-number>
---

# Start Work Skill

Initialize implementation block with branch creation.

## Usage

```
/start-work <issue-number>
```

## Arguments

- `<issue-number>` - GitHub issue number (e.g., `7` or `#7`)

## Authentication

Uses `GITHUB_PERSONAL_ACCESS_TOKEN` environment variable.

## Preconditions

- Clean working tree (no uncommitted changes)
- Remote `origin` is set and reachable
- Issue exists on GitHub

## Operations

Execute in order. Halt on failure.

### Step 1: Verify Clean State

Ensure no uncommitted changes. If dirty, halt with guidance.

### Step 2: Sync Main

```
git checkout main
git pull origin main
```

### Step 3: Fetch Issue Context

Retrieve issue details: title, body, labels.
Store for branch naming and implementation context.

### Step 4: Create Feature Branch

```
git checkout -b issue-<N>-<slug>
```

Branch naming:
- Prefix: `issue-<N>-`
- Slug: Lowercase title, hyphens, max 50 chars

### Step 5: Output

```
Started work on issue #<N>: <title>
Branch: issue-<N>-<slug>
Ready for implementation.
```

## Error Handling

- Dirty working tree: Halt, advise commit or stash
- Issue not found: Halt, verify issue number
- Branch exists: Checkout existing, confirm with user
- Network failure: Halt, report connectivity issue

## Integration

After `/start-work`:
1. Implement solution (follow TDD if applicable)
2. Commit changes to feature branch
3. Use `/complete-work <issue-number>` to PR and merge

## Workflow Position

```
/create-issue → /start-work → [implement] → /complete-work
```
