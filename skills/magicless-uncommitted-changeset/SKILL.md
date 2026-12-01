---
name: magicless-uncommitted-changeset
description: Uncommitted working-tree changeset lifecycle for spec-driven implementation. Do not load unless explicitly told by the user or system prompt.
---

# Uncommitted changeset lifecycle

Conditional procedure: applies when the changeset lifecycle is `uncommitted`. This is an
orchestrator-only procedure.

## Baseline

- `sequential-main`: if the session started with kept changes, use the baseline recorded by
  `magicless-git-ground-rules` and pass that baseline to every reviewer spawn.
- Worktree modes: each worktree starts clean from its temporary branch. Never pass a kept-change
  baseline to a worktree reviewer.

## Capture and review

- Make no commits mid-step. The implementer may stage changes, but staged, unstaged, and untracked
  changes all remain part of the step until finalization.
- After every implementer return, verify changes exist with `git status --porcelain` and a diff
  against `HEAD`. Apply the orchestrator's false-report handling when a successful report has an
  empty diff.
- Pass `changeset=uncommitted` to the reviewer, together with the kept-change baseline only when
  required above. The generic reviewer contract owns the diff calculation and feature-spec
  exclusion.

## Finalization

- After the green run and explicit approval of the current proposal and final code state, stage
  exactly the reviewed implementation changeset. This includes new, previously untracked,
  NON-IGNORED files reported by `git status` and reviewed as part of the implementation. Never stage
  ignored files, unrelated untracked files, kept-baseline paths, or feature-spec/orchestration
  artifacts. If a kept baseline occupies the index or overlaps implementation paths and cannot be
  excluded mechanically, stop and ask the user rather than risking its inclusion.
- Before committing, verify that the staged diff contains exactly the approved cumulative step diff
  and that the index contains no kept-baseline or orchestration changes. Any mismatch stops before
  commit. Then create one commit with the approved message and verify its diff and the remaining
  tree again: only the recorded baseline or excluded orchestration artifacts may remain.
- In `sequential-main`, that commit is already the integration. In a worktree, do not integrate
  until the commit is verified; then fast-forward/merge the working branch to it and verify the
  working branch contains it before reporting integration success for cleanup. If verification fails
  after a commit exists, report the exact state, require explicit user-directed recovery, and
  prohibit automatic retry or another integration attempt.
- No intermediate commits or squash procedure is part of this lifecycle. If the current worktree
  already has a magicless checkpoint chain, stop: switching an active step to this lifecycle is not
  a supported migration and must never merge that checkpoint history.
