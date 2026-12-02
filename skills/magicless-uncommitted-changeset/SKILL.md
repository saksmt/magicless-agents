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
  exactly the reviewed implementation changeset. In worktree modes, if the working branch advanced
  from the presented base before finalization starts, first run `magicless-worktree-synchronization`
  and complete the full review cycle instead of staging. This includes new, previously untracked,
  NON-IGNORED files reported by `git status` and reviewed as part of the implementation. Never stage
  ignored files, unrelated untracked files, or feature-spec/orchestration artifacts.
- Before committing, inspect the staged diff for completeness and confirm that the index contains no
  ignored, unrelated, or orchestration changes. Any mismatch stops before commit. Then create one
  commit with the approved message and verify its diff and that no intended implementation changes
  remain uncommitted.
- In `sequential-main`, that commit is already the integration. In a worktree, immediately before
  commit require both branch HEADs still to equal the presented base, and do not integrate until the
  commit is verified. Record that step commit's parent and, immediately before integration, require
  the working-branch HEAD still to equal it. If the working branch advanced after the step commit was
  created, stop before merging, preserve the commit and worktree, and require explicit user-directed
  recovery; do NOT reset/rebase the commit or retry ordinary synchronization automatically.
- Once the working branch matches the current step commit's parent, run
  `git merge --ff-only <verified-step-commit>` on the working branch and verify it contains that
  commit before reporting integration success for cleanup. Never create an ordinary merge commit or
  improvise conflict resolution. If verification or fast-forward fails, report the exact state,
  require explicit user-directed recovery, and prohibit automatic retry or another integration
  attempt.
- No intermediate commits or squash procedure is part of this lifecycle. If the current worktree
  already has a magicless checkpoint chain, stop: switching an active step to this lifecycle is not
  a supported migration and must never merge that checkpoint history.
- After verified step integration AND after the orchestrator records `committed` and any applicable
  `overall_status: done`, if Git reports tracked coordination-only changes, present the exact
  coordination diff and gate evidence for separate HUMAN review — not the implementation reviewer,
  whose scope excludes the feature-spec tree. Require explicit approval of the current metadata and
  commit message, regardless of spec-root classification. Create their own non-step commit before
  scheduling another step. Never include coordination artifacts in the implementation commit or leave
  them for an unrelated later change.

## Fresh-session recovery

- Before ordinary recovery, check for an in-progress rebase or a stash carrying this step's
  `magicless sync <step-id>` label. If either exists, STOP and report the actual Git/stash state to
  the user instead of re-presenting a possibly empty working diff. This is detection only, not
  automatic recovery.
- Before touching changes, confirm from the decomposition index that this is an existing active
  `uncommitted` step. This is the only dirty-start exception; it never authorizes a pending/new step
  or unrelated kept changes. Recover the current changeset with `git status --porcelain` and
  `git diff HEAD`. For a `reviewed` step, re-present the current code with available review evidence,
  propose the final message again, and request current approval. Never infer prior approval from the
  index alone.
- If required green evidence is missing or uncertain, rerun gate, review, and project suite rather
  than fabricating it. Stop for user direction whenever the phase is uncertain rather than scheduling
  different work.
