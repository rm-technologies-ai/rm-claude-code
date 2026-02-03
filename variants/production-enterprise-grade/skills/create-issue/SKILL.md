---
name: create-issue
description: Create a GitHub issue with idempotent repo setup. Commits staged changes and pushes before issue creation.
argument-hint: <issue description>
---

# Create Issue Skill

Idempotent repository setup and GitHub issue creation.

## Usage

```
/create-issue <issue description>
```

## Authentication

Uses `GITHUB_PERSONAL_ACCESS_TOKEN` environment variable.
Validation of auth method pending - do not use `gh auth login`.

## Preconditions

- `GITHUB_PERSONAL_ACCESS_TOKEN` set in environment
- Git user.name and user.email configured
- Remote repository exists on GitHub

## Operations

Execute in order. Halt on failure.

### Step 1: Repo Init Check

Verify git repository exists, initialize if needed.

### Step 2: Remote Check

Verify remote origin exists and is reachable.

### Step 3: Branch Check

Ensure on main branch. Track if first commit needed.

### Step 4: Stage Changes

Stage all changes for commit.

### Step 5: Commit

- First commit: "Initial commit"
- Subsequent: Contextual summary from diff
- Clean tree: Skip to Step 7

### Step 6: Push

Push to origin. Set upstream if first push.

### Step 7: Create Issue

Create GitHub issue with derived title from description.
Capture issue number from output.

### Step 8: Output

Report issue number and title.

## Error Handling

- Command failure: Halt, report step and error
- No files for first commit: Halt with message
- Auth failure: Report GITHUB_PERSONAL_ACCESS_TOKEN issue

## Idempotency

- Repo init: Skip if already initialized
- Remote: Skip if origin exists
- Commit: Skip if nothing staged
- Push: Skip if nothing committed

## Integration

After creating issue, use `/start-work <issue-number>` to begin implementation.
