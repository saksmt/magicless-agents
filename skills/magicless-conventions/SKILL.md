---
name: magicless-conventions
description: Spec-root resolution, spec/decomposition directory layout, and path tokens for spec-driven work. Do not load unless explicitly told by the user or system prompt.
---

# Magicless conventions

## Spec-root resolution

`<spec-root>` is the directory that CONTAINS the specs. Resolve its path in this order:

1. project `AGENTS.md` `spec_root` if declared
2. user-global convention
3. fallback `.ignoreme/specs/`

The declaration origin NEVER determines whether the root is tracked or ignored. After approving a safe
path and creating a missing root directory, classify it from actual Git state:

1. **Tracked:** `git ls-files -- <spec-root>/` reports relevant spec artifacts. Apply tracked-spec
   feedback exclusions and separate orchestration-artifact commits, even when other paths are ignored.
   Feedback alone is not a relevant classification artifact.
2. **Ignored:** no spec artifacts are tracked, and `git check-ignore` confirms effective ignore
   coverage for the root and each concrete generated artifact path before it is written. This uses
   all Git ignore layers; never infer state by reading `.gitignore` or from the root's name.
3. **Unresolved:** no spec artifacts are tracked and either the root OR any concrete generated path
   fails that ignore-coverage check. STOP and ask whether the user intends to track or ignore
   generated specs. Proceed with tracked-spec rules only
   after explicit tracked intent (and verify actual tracking at the next artifact commit), or with
   ignored-spec rules after effective ignore coverage exists.

An existing tracked root with ignored feedback is normal; classify from the spec artifacts, not from
the feedback directory. Never silently treat an untracked, non-ignored root as either tracked or
ignored.

## Directory layout

```
<spec-root>/
└── <spec-id>_<slug>/              # one feature spec
    ├── spec.md
    ├── assets/                    # diagrams, images, other assets
    ├── feedback/                  # design feedback
    └── decomposition/
        ├── index.md               # step registry (orchestrate's only scheduling input)
        ├── architecture.md        # numbered decisions (AD-1, AD-2, …)
        ├── common.md              # operational context every step needs
        ├── assets/                # decomposition diagrams
        ├── feedback/              # design feedback
        └── implementation-steps/
            ├── <step-id>_<slug>.md
            └── feedback/          # per-step rework feedback
```

## Tokens

- `<spec-id>` — lowest unused integer in `<spec-root>`.
- `<step-id>` — integer id within a decomposition, zero-padded two digits.
- `<slug>` — short kebab-case name (hyphens inside).
- `<round>` — an implement↔review round within a step.
- `<iteration>` — a feedback iteration.

Join tokens with `_` (e.g. `<spec-id>_<slug>`); a `<slug>` keeps its internal hyphens.
