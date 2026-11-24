---
name: magicless-git-ground-rules
description: "Git conventions for spec-driven implementation: session-start guards, commit messages, branch naming, ignored-artifact hygiene. Do not load unless explicitly told by the user or system prompt."
---

# Git conventions for spec-driven implementation

Obligations, not reference material.

## Session start (before ANY other action)

1. Run `git status` and check the current branch.
2. Uncommitted changes present -> STOP. Ask the user what to do with them (commit, stash,
   discard, or they belong to the work) before doing anything else. Never silently build on
   a dirty tree. If they belong to the work: record the baseline
   (`git status --porcelain`) and relay it to every reviewer spawn — the reviewer subtracts
   it from its changed-file set.
3. On the project's default branch (main/master/develop — check AGENTS.md and git remote
   for the convention) -> STOP. Ask the user whether to proceed directly on it or create a
   feature branch per project rules. Record the answer; all steps and commits use it.
4. Resolve the spec root per `magicless-conventions`.

## Branch naming

Follow the project's convention (AGENTS.md, git history) for the main working branch. The name
describes the FEATURE and nothing else — no spec-root paths, no session ids, no round numbers.

Temporary per-step worktree branches/directories are the narrow exception: derive
`step-<step-id>-<slug>` from the approved step filename and reuse it for branch and directory basename.
The custom or `spec-local` location never enters the branch name. This exception does not permit
session ids, review rounds, literal spec-root paths, or planning identifiers in the main branch name.

## Commit messages

- The message covers the ENTIRE step as one logical change, written against the final
  state — never the process. No iteration history: anything introduced and flagged within
  the same step (review findings, rework) never happened as far as history is concerned.
- Refine the implementer's SUGGESTED-COMMIT-MESSAGE to the repo's convention (check git
  history and AGENTS.md for style — conventional commits or otherwise).
- A suggested message is never commit authorization. Message-only feedback means refine and
  re-present the proposal without a code-rework loop; commit only after explicit approval of the
  current proposal and final code state.
- Never include ignored-artifact references (see below).
- Do not use decomposition planning identifiers (FR-N, AD-N, or step-N) as commit-message
  references, even when the spec artifacts are tracked. Describe the final behavior instead.

## Ignored-artifact hygiene (strict)

Git-ignored artifacts (a fallback spec root, feedback files, anything the repo excludes)
must NEVER appear in anything tracked by git:

- Not in commit messages, tags, or main working-branch names. The temporary per-step worktree branch
  exception above is the only branch-name exception; it never permits literal spec-root paths.
- Not in code, comments, doc blocks, or tracked docs.
- Not in tracked AGENTS.md either — the default spec location needs no documentation; a
  project override points to a TRACKED path instead.

This rule is shared: the `orchestrate` agent owns messages/branch names, the implementer owns
code/comments (its hard rule 6), the reviewer verifies (a MAJOR finding). Fix any
violation before committing.

Under a tracked `spec_root`, git-ignore `feedback/`, `decomposition/feedback/`, and
`decomposition/implementation-steps/feedback/` (or exclude them from step
commits): feedback files are orchestration artifacts in EVERY configuration, never part
of the step's changeset. Other tracked spec artifacts (index updates, Amendments entries)
ride in their OWN commits, separate from step code commits.
