---
name: magicless-uncommitted-changeset
description: Uncommitted working-tree changeset lifecycle for spec-driven implementation. Do not load unless explicitly told by the user or system prompt.
---

# Uncommitted changeset lifecycle

Conditional procedure: applies when the changeset lifecycle is `uncommitted`. This is an
orchestrator-only procedure.

## Capture and review

- Make no commits mid-step. The implementer may stage changes, but staged, unstaged, and untracked
  changes all remain part of the step until finalization.
- After every implementer return, verify changes exist with `git status --porcelain` and a diff
  against `HEAD`. Apply the orchestrator's false-report handling when a successful report has an
  empty diff.
- Pass `changeset=uncommitted` to the reviewer. The generic reviewer contract owns the diff
  calculation and feature-spec exclusion.

## Finalization

- After the green run and explicit approval of the current proposal and final code state, stage
  exactly the reviewed implementation changeset. This includes new, previously untracked,
  NON-IGNORED files reported by `git status` and reviewed as part of the implementation. Never stage
  ignored files, unrelated untracked files, or feature-spec/orchestration artifacts.
- Before committing, inspect the staged diff for completeness and confirm that the index contains no
  ignored, unrelated, or orchestration changes. Any mismatch stops before commit. Then create one
  commit with the approved message and verify its diff and that no intended implementation changes
  remain uncommitted.
- In `sequential-main`, that commit is already the integration. In a worktree, do not integrate
  until the commit is verified; then fast-forward/merge the working branch to it and verify the
  working branch contains it before reporting integration success for cleanup. If verification fails
  after a commit exists, report the exact state, require explicit user-directed recovery, and
  prohibit automatic retry or another integration attempt.
- No intermediate commits or squash procedure is part of this lifecycle. If the current worktree
  already has a magicless checkpoint chain, stop: switching an active step to this lifecycle is not
  a supported migration and must never merge that checkpoint history.

## Fresh-session recovery

- Before touching changes, confirm from the decomposition index that this is an existing active
  `uncommitted` step. This is the only dirty-start exception; it never authorizes a pending/new step
  or unrelated kept changes. Recover the current changeset with `git status --porcelain` and
  `git diff HEAD`. For a `reviewed` step, re-present the current code with available review evidence,
  propose the final message again, and request current approval. Never infer prior approval from the
  index alone.
- If required green evidence is missing or uncertain, rerun gate, review, and project suite rather
  than fabricating it. Stop for user direction whenever the phase is uncertain rather than scheduling
  different work.
