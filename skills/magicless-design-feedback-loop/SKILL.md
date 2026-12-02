---
name: magicless-design-feedback-loop
description: "The review loop for spec and decomposition files: artifact-first human plan review, configurable clean-slate review, feedback, targeted edits, and resubmission. Do not load unless explicitly told by the user or system prompt."
---

# Design feedback loop

## Review configuration

Resolve these settings from project instructions before the first artifact review:

- `plan_review_tool: <tool-name> | none` selects the human plan-submission mechanism. `none` means
  direct review of the on-disk file. If absent, inspect available mechanisms and SUGGEST one to the
  user; never silently select a harness-specific tool. If none is suitable, suggest direct on-disk
  review. Confirm before first submission and reuse the choice for this workflow unless changed.
- `clean_slate_review: force-enabled | ask | disabled` controls the independent second look. If
  absent, default to `ask`. An explicit user request overrides the setting for the current artifact.

Apply clean-slate policy per artifact:

- `force-enabled`: run it before the artifact's first human submission without asking.
- `ask`: ask separately for each new artifact whether to run it before first human submission.
- `disabled`: do not ask and do not run it.

The run/skip decision persists across ordinary resubmissions of that artifact. If feedback
substantially changes its Goal, public/cross-step contracts, service/data boundaries, dependency
graph, or scope, `force-enabled` runs one new review and `ask` offers one new review. Editorial fixes
and minor refinements do not trigger another.

## Artifact-first review loop

Drive each file to approval:

1. Resolve review policies. Write the complete artifact to its required on-disk path.
2. Run the producing agent's pre-submission review and apply fixes to disk. Apply the clean-slate
   policy and incorporate accepted findings before human submission.
3. Submit the current artifact using the configured/confirmed mechanism, or present the on-disk file
   directly for `none`.
4. On feedback: load `magicless-design-feedback`, then write the feedback verbatim to a
   design-feedback file with `status: new`; apply targeted edits that address ONLY the raised issues;
   mark the feedback file `status: addressed`. Never rewrite the whole file unless the user
   explicitly asks.
5. Post a short summary of what changed and resubmit the updated artifact for human review.
6. Repeat until the user approves and no `status: new` feedback file remains for the file.

## Implementation-origin feedback

When invoked with an existing `origin: implementation` feedback path, load
`magicless-design-feedback` FIRST, then:

- Read that exact file and treat it as required input; do not rely only on a delta summary or
  create a duplicate feedback file for the same issue.
- Resolve it through the normal targeted artifact edits and human-review loop.
- Mark it `status: addressed` ONLY after the corresponding resolution is applied and approved. If any
  part remains unresolved, leave it `new`. Writing edits without approval is not resolution.
- If resolution spans agents (for example, spec amendment followed by decompose revalidation), pass
  the same path forward and let the agent completing the final approval mark it addressed.
- Approval must not complete while relevant implementation-origin feedback remains `new`.

## Submission invariants

- Persist edits and frontmatter status before submission. Submit exactly the current on-disk artifact by
  content (rereading when uncertain) or path; never independently regenerate review prose. After every
  edit, resynchronize that same target. A post-approval transition such as `in-review` → `approved` may
  occur afterward.

## Clean-slate review

Use a fresh read-only `researcher` with the artifact path, applicable checklist, and ONLY the source
spec/code inputs required by that checklist—not the author's conversation history or reasoning. Surface
unresolved disagreements in the summary. The researcher does not approve the artifact or replace human
review.
