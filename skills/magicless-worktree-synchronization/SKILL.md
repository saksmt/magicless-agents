---
name: magicless-worktree-synchronization
description: Conditional stash/rebase synchronization and conflict handoff for worktree-based spec steps. Do not load unless explicitly told by the user or system prompt.
---

# Worktree synchronization

Conditional procedure: applies ONLY in `sequential-worktrees` or `parallel-worktrees` when the
working branch has advanced from the review base. Resolve the selected lifecycle, worktree,
working-branch HEAD, step id, index status, and review base from the current run.

## Outcomes

Use these outcomes to choose the next action. Do not run quick gate, reviewer, or project suite
inside this procedure.

- **Already current:** the review base equals the working-branch HEAD. Continue without invalidating
  green evidence.
- **Synchronized:** synchronization and all metadata/ancestry/tree validation completed. Previous
  green evidence, proposal, and approval are invalid; rerun quick gate, cumulative review, and
  project suite before presenting the user.
- **Conflict:** unstash/rebase conflicts need implementer resolution. Record HEAD, stop Git
  mutations, and spawn the implementer as exclusive writer with the exact conflict state. After
  DONE/DONE-WITH-DEVIATIONS, resume synchronization. Do not run normal gate/review before the state
  is synchronized.
- **Blocked:** the implementer could not resolve the conflict. Report the exact Git state and reason;
  make no further mutation until the user decides. If the user chooses to continue, resume the
  existing conflict with the implementer before ordinary spawn/capture; do not route it to `pending`.
- **Failed:** synchronization or validation failed, including a rebase that leaves no step changes.
  Report the actual Git/stash/rebase state and request user direction.

A rebase may require multiple conflict-resolution rounds. Never silently reset, abort, retry, or
drop work on Blocked or Failed. No custom recovery artifact or fresh-session recovery protocol is
added for an interrupted stash/rebase; ordinary recovery stops on that state and presents it to the
user.

## Uncommitted method

`sequential-main` never invokes this procedure. With no interrupted operation, compare the
temporary-branch HEAD with the working-branch HEAD. Equal SHAs mean the state is already current.
If temporary HEAD is not an ancestor of the working-branch HEAD, stop and report the mismatch without
rewriting unrelated history.

1. Record the working-branch HEAD as new step base. Stash the complete implementation state with
   untracked non-ignored files (`git stash push -u -m "magicless sync <step-id>"`), using normal
   feature-spec/orchestration exclusions; ignored files are excluded.
2. Fast-forward the temporary branch to that base with `git merge --ff-only`, then unstash. The stash
   is temporary bookkeeping, not a mid-step branch commit.
3. On unstash conflicts, use the Conflict outcome. After implementer verification, the orchestrator
   owns stash completion/drop and never drops a conflicted stash silently. On implementer BLOCKED,
   preserve the conflict and stash and use the Blocked outcome.
4. After a clean unstash or verified conflict resolution, validate the restored implementation and
   base ancestry. The state is now Synchronized with the new base and current HEAD. Synchronization
   itself creates no implementation round or additional step commit.

## Checkpoint method

With no interrupted operation, compare the checkpoint's recorded step base with the working-branch
HEAD. Equal SHAs mean the state is already current. Require the working branch to descend from that
base and the checkpoint worktree to be clean with linear first-parent history; otherwise stop and
report the mismatch.

1. Run NON-INTERACTIVE
   `git rebase --onto <new-working-head> <previous-step-base> <temporary-step-branch>`.
   Empty or patch-equivalent checkpoints MAY be dropped; never keep them merely to preserve the
   sequence. Remaining sequence numbers may therefore have gaps. If no checkpoint remains, stop and
   report that the step has no changes.
2. On rebase conflicts, use the Conflict outcome. The implementer resolves and verifies the files as
   exclusive writer; the orchestrator stages the resolution and owns `git rebase --continue`.
   Conflict resolution creates no additional checkpoint. Preserve the rebase and conflict state on
   implementer BLOCKED.
3. Once rebase is complete and the worktree clean, require a non-empty diff from the new base to the
   rebased HEAD (`git diff --quiet <new-step-base> <rebased-head>` must fail), even when commits
   remain; an empty cumulative tree is Failed. Then record the rebased HEAD SHA and tree.
   Oldest-first, create each remaining replacement with `git commit-tree`, using the original
   rebased commit's tree, the previous replacement (or new base) as parent, and the original message
   with ONLY `Magicless-Step-Base` changed. Preserve every tree, subject, sequence number, round, and
   presentation marker.
4. Update the temporary branch with compare-and-swap
   `git update-ref HEAD <final-replacement> <recorded-rebased-head>`; a mismatch stops before
   mutation. Require the final replacement tree to equal the recorded rebased HEAD tree and the
   worktree to remain clean.
5. Validate that the new base is an ancestor, the first checkpoint's parent equals that base, every
   remaining checkpoint has the same base trailer, and sequence/round/presentation metadata is
   intact. The state is now Synchronized; derive reviewer and human ranges only from the new
   first-parent history and current HEAD.
