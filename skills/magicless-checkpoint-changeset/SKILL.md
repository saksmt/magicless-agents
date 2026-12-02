---
name: magicless-checkpoint-changeset
description: Disposable checkpoint commits and single-commit squash integration for worktree-based spec steps. Do not load unless explicitly told by the user or system prompt.
---

# Checkpoint-squash changeset lifecycle

Conditional procedure: applies ONLY when execution is `sequential-worktrees` or
`parallel-worktrees` and the changeset lifecycle is `checkpoint-squash`. This is an orchestrator-only
procedure: the orchestrator owns every commit, amend, and integration.

## Step base and capture

- At worktree creation, record the temporary branch's initial commit as the immutable full-SHA step
  base. It must be the working-branch HEAD from which the worktree was created.
- Before every ordinary implementer spawn, require the worktree to be clean and record its HEAD,
  which must be the expected checkpoint or, before the first checkpoint, the step base. The
  implementer is the exclusive writer during its attempt; the user and other agents may inspect but
  not edit the worktree. At implementer return, require HEAD still to equal the recorded pre-spawn
  HEAD before staging anything. Unexpected dirt, external edits, or commits stop the lifecycle; never
  fold unknown edits into a checkpoint. The conflict procedure in `magicless-worktree-synchronization`
  is the only exception to the clean-spawn requirement.
- After every implementer return with a non-empty step diff, including partial work accompanying
  BLOCKED, create ONE local checkpoint before gates or review. For BLOCKED, proceed directly to the
  orchestrator's BLOCKED routing after capture. A successful report with an empty diff creates no
  checkpoint and follows the orchestrator's false-report handling.
- Stage the complete current step state, including unexpected out-of-scope code so the reviewer can
  flag it. Exclude the feature-spec tree and every orchestration/feedback artifact according to the
  existing ignored-artifact rules. Do not discard, hide, or silently fix out-of-scope changes.
- Give the checkpoint a subject prefixed with `r<round>:` and a monotonically increasing checkpoint
  sequence. The subject needs no meaningful prose. Include these trailers with full SHAs:

  ```text
  Magicless-Step-Base: <step-base-sha>
  Magicless-Checkpoint: <monotonic-sequence>
  Magicless-Round: <review-round>
  Magicless-User-Presented: no
  ```

  All checkpoints in one review round have the same round prefix; the sequence, not the round,
  identifies a checkpoint. Use first-parent, linear checkpoint history only.
- Require the checkpoint commit to leave the worktree clean. If capture fails, stop without running
  gates/review or switching to uncommitted review. Checkpoint commits never push, never enter the
  working branch directly, and never make the step `committed`.

## Review and human diff bases

- For every gate-passing review, pass `changeset=<step-base-sha>..<current-checkpoint-sha>` using
  full SHAs. Require current HEAD to equal the supplied head and the worktree to be clean before
  spawning the reviewer. The reviewer always examines the complete cumulative step changeset; it
  receives no lifecycle name or incremental-review contract.
- At EVERY green user-review pause, first find the human delta base: the newest first-parent
  ancestor, EXCLUDING the current checkpoint, whose message has `Magicless-User-Presented: yes`.
  If none exists, use the step base.
- Unless the current checkpoint is already marked, amend ONLY current HEAD to change
  `Magicless-User-Presented` to `yes`. Require a clean worktree and compare `HEAD^{tree}` before and
  after the amend; any tree change is a bookkeeping failure. Never amend an older checkpoint or one
  with descendants. Do not create a new checkpoint for message-only feedback or repeat an amend when
  the trailer is already `yes`.
- At the pause, present both ordinary Git ranges and their SHAs: cumulative
  `<step-base>..<current-head>` and since-last-user-review `<human-delta-base>..<current-head>`.
  The ranges, not a prose summary, are the diff contract; the user may inspect either in their IDE.
- When an active checkpoint step resumes in a fresh session, recover its diff state from
  first-parent `git log` messages. Validate that every checkpoint has the same existing step-base
  ancestor, the first checkpoint's parent equals that base, sequences are unique and monotonic,
  rounds are valid, and the current HEAD belongs to that chain. Derive the human delta base from the
  trailers. Malformed metadata, a missing base, non-linear history, or unexpected dirt stops the
  lifecycle; never guess a replacement base.
  Recovery alone does not establish a green run or approval. For a `reviewed` step, re-present the
  current code with available review evidence, propose the final message again, and request current
  approval. If required green evidence is missing or uncertain, rerun gate, review, and project suite
  rather than fabricating it. Never infer prior approval from the index alone. Stop for user
  direction whenever the phase is uncertain rather than scheduling different work.

## Final squash integration

- Finalization requires the green run, explicit approval of the CURRENT cumulative code state and
  proposed final message, a clean worktree, and a clean main working tree. The approved checkpoint
  must already have been presented to the user, and the working-branch HEAD must still equal the
  presented `Magicless-Step-Base`. If it advanced, repeat synchronization and review instead of
  integrating. Immediately after this check, record that exact SHA as `integration-base`.
- If Git reports tracked coordination-only changes in the main tree, do not include them in the
  squash or weaken the cleanliness rule, regardless of spec-root classification. Present the exact
  coordination diff and gate evidence for separate HUMAN review — not the implementation reviewer,
  whose scope excludes the feature-spec tree. Require explicit approval of the current metadata and
  commit message, then create their own non-step commit before integration; otherwise stop with the
  step worktree intact. After that exact
  coordination commit, verify its parent is `integration-base` and update `integration-base` to its
  SHA. Only this reviewed metadata commit may advance the base without another synchronization; any
  other advancement repeats synchronization and review.
- Record the approved checkpoint. Before changing the main tree, compute the expected integration
  tree with `git merge-tree --write-tree <integration-base> <approved-checkpoint>`. On conflicts or
  any other failure, stop without discarding anything. Immediately before merging, require the
  working branch still to equal `integration-base` and the temporary branch still to equal the
  approved checkpoint.
- On the working branch, run `git merge --squash <approved-checkpoint-full-sha>`, never the movable
  branch name. Before committing, verify that `git write-tree` equals the expected integration tree
  and that the staged step diff is non-empty; any mismatch stops before an integration commit is
  created. Then create exactly ONE commit with the explicitly approved final subject/body. Never
  fast-forward the temporary branch, create a merge commit, or accept the autogenerated squash
  message. The final message contains no checkpoint subjects, metadata trailers, review history, or
  `Squashed commit of the following...` text; it describes only final behavior as if implemented
  just now.
- Verify that exactly one commit was added, it has one parent, its message exactly matches the
  approved message, its tree equals the expected integration tree, and the approved checkpoint is
  not its ancestor. Only then report integration success to the worktree lifecycle for cleanup.
- If merge, commit, or verification fails, leave the worktree and temporary branch intact, do not
  reset or discard anything, do not mark the step `committed`, and report the exact state to the
  user. If a commit was created before verification failed, require explicit user-directed recovery
  and prohibit automatic retry or another integration attempt. Parallel steps still integrate in
  user-approval order, one final commit per step.
- After the orchestrator records `committed` and any applicable `overall_status: done`, if Git reports
  tracked coordination-only changes, handle them through the same separate gates/review and explicit
  message/commit approval, regardless of spec-root classification. Create their non-step coordination
  commit before cleanup or scheduling, even when a pre-integration coordination commit was already
  required. With no tracked coordination changes, proceed directly to cleanup.
