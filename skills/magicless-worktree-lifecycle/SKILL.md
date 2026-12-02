---
name: magicless-worktree-lifecycle
description: Per-step git worktree lifecycle for spec-driven implementation. Do not load unless explicitly told by the user or system prompt.
---

# Worktree lifecycle for spec steps

Conditional procedure: applies ONLY when execution is `sequential-worktrees` or
`parallel-worktrees`. `sequential-main` uses no worktree. The orchestrator supplies the selected
`worktree_root`, spec paths, and approved step filename.

## Location and naming

- Custom root: use `<custom-root>/step-<step-id>-<slug>`. Resolve relative custom roots against the
  main repository root and require the root to be outside the main tree and `.git`.
- `spec-local`: use `<spec-root>/<spec-id>_<slug>/worktrees/step-<step-id>-<slug>`. This is allowed
  inside the main tree ONLY when `git check-ignore` confirms the destination is ignored. Otherwise
  ask for an ignore rule or custom root; nested worktrees must never enter main/reviewer changesets.
- Derive `step-<step-id>-<slug>` from the approved step filename and reuse it for the temporary branch
  and directory basename. Do not add session ids, review rounds, or spec-root text to those names.
- Reject `/` and destinations containing unrelated work. Create an approved missing parent, but never
  overwrite or silently clean an unrelated destination.

## Rules

- MAIN-tree cleanliness is a hard precondition. Before every worktree creation,
  `git status --porcelain` in the main tree must be empty. On EVERY dirty occurrence, create nothing
  and ask the user again how to resolve it: commit through normal checks with explicit message/commit
  approval, reset/discard after showing exactly what will be discarded and receiving confirmation, or
  stash with a clear identifier. Never silently reuse the session-start or an earlier worktree
  decision. Create the worktree only after the newly confirmed action leaves status empty.
  Implementation edits inside the worktree are normal and are not covered by this main-tree rule.
- Create the worktree on a temp branch forked from the CURRENT working-branch HEAD for sequential
  execution — it must contain all previously committed steps, or dependent steps build on a tree
  missing their dependency. Parallel steps fork from the same base.
- Implementation, gate, and review all happen inside the worktree; implementer and reviewer receive
  its full path. Before gates/review and every green user pause, compare the review base with the
  working-branch HEAD. When it advanced, load `magicless-worktree-synchronization` and follow its
  outcomes before ordinary review or recovery. The creation-time base is not a permanent review base.
- On explicit approval of the current proposal and final code state, follow the selected changeset
  lifecycle for commit and integration. Only after successful, verified integration AND completion of
  any required post-integration coordination commit, remove only the per-step worktree and delete the
  temp branch. Squash integration does not mark the temp branch as merged: forced branch deletion is
  permitted only after those checks, never to recover from a failed or incomplete integration.
  Mid-step commit and squash behavior belongs to the lifecycle.
- Parallel steps integrate in the order the user approves them — disjoint `touches` makes conflicts
  less likely, not impossible. A parallel selection with no eligible group proceeds sequentially in
  worktrees without another prompt.
- Parallel execution REQUIRES worktrees. Main-tree execution is strictly sequential:
  concurrent implementers in one tree contaminate each other's diffs and break the
  reviewer's scope check.
