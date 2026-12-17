---
name: multi-repo-worktrees
description: Create, reuse, inspect, and clean up task-scoped Git worktrees so multiple tasks can proceed in parallel within a meta-workspace.
compatibility: Git 2.20+ and a shell; no workspace manager required.
---

# Task-scoped Git worktrees

Give each isolated task its own `tasks/<task-id>/` directory, with one Git worktree per participating repository. Parallel tasks use separate directories and task branches. A new session resuming the same task reuses its existing directory and worktrees.

## Identify participating repositories and the task directory

1. Find the workspace root: from the current directory, look up for `repos.json` at the root of the workspace that contains your checkout or `tasks/<task-id>/` directory. From a task worktree, keep looking above `tasks/`. Resolve repository paths relative to the manifest and include only the repositories the task touches.
2. Reuse the existing task ID when resuming. For a new task, use a unique short ID. Within the workspace, use `tasks/<task-id>/<repo-path>` and a task branch such as `task/<task-id>` in each participating repository.

For a standalone Git repository, skip the manifest and use a dedicated task directory alongside the main checkout.

## Create or resume

For each participating repository, check `git worktree list --porcelain` and use `git status --short` in any checkout you might reuse:

- If the expected path holds a different checkout or other files, or the task branch is checked out at an unexpected path, stop and inspect. Never overwrite the path or create a second branch to resume the same task.
- If the task branch is checked out at the expected path, reuse it only if it contains no unrelated uncommitted changes. Preserve the task's in-progress edits.
- If the path is free and the task branch exists but is not checked out, use `git worktree add <path> <branch>`.
- If both path and branch are unused, verify the base ref for that repository, then use `git worktree add -b <branch> <path> <base-ref>`.

This example starts a new task in a meta-workspace at `$root`, with `origin/main` confirmed as the base in both repositories:

~~~sh
root="$(pwd)"                # run from the meta-workspace root
mkdir -p "$root/tasks/123-auth"

git -C "$root/api" fetch origin
git -C "$root/sdk" fetch origin

git -C "$root/api" worktree add -b task/123-auth \
  "$root/tasks/123-auth/api" origin/main
git -C "$root/sdk" worktree add -b task/123-auth \
  "$root/tasks/123-auth/sdk" origin/main
~~~

## Work on the task

- Optionally adapt [task guidance](assets/task-AGENTS.md) into `tasks/<task-id>/AGENTS.md` with repository roles and commands. Never blindly overwrite an existing file.
- Start OpenCode from the task directory for cross-repo work or from a worktree for repo-local tooling. Read each affected repo's `AGENTS.md` and check edit permissions. If a repo is inaccessible, use its explicit path or a repo-local session.
- Keep separate Git statuses, commits, and PRs per repository. Do not assume parent-level Git status, snapshots, undo, or an OpenCode built-in single-project worktree tool spans all repositories.
- Test changed repositories and their integration together. Link related PRs and define compatible release/deployment order.
- Avoid assigning multiple agents to edit the same worktree concurrently.

## Cleanup

Before removal, check `git status --short` in each worktree. Leave dirty worktrees and those with unfinished PRs in place. Verify the task is complete, its work is committed and available wherever needed, and no active session still uses its worktrees.

~~~sh
# Standard removal refuses unsafe dirty worktrees.
git -C "$root/api" worktree remove "$root/tasks/123-auth/api"
git -C "$root/sdk" worktree remove "$root/tasks/123-auth/sdk"
~~~

Never use `--force`, `git reset --hard`, `git clean -fd`, `git branch -D`, or recursive deletion as an automatic cleanup shortcut. Remove the task directory only when it is empty. Branch deletion is a separate decision.
