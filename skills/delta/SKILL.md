---
name: delta
description: >
  Updates an existing feature Value Map by recording a delta (what changed and why) and publishing a new version on top — keeping the full history intact in meta/features/. Use this skill whenever a user describes a change to a feature that already has a Value Map. Triggers on "update the value map for X", "something changed in X", "new requirement for X", "run a delta", "X feature is changing", or any description of a modification to an existing feature's rules, behavior, or constraints. If the feature doesn't have a Value Map yet, direct the user to the valuemap skill first.
---

# Delta

Delta records a change to an existing feature's Value Map. It never overwrites history — it always appends: a delta document explaining what changed and why, followed by a new full Value Map reflecting the current state.

The `meta/features/[feature-slug]/` folder is a complete audit trail: anyone can read how the feature evolved, and the latest `value-map-vN.md` is always the authoritative current state.

## Folder structure

```
meta/
└── features/
    └── [feature-slug]/
        ├── value-map-v1.md       ← original (never modified)
        ├── delta-v2.md           ← what changed going from v1 → v2
        ├── value-map-v2.md       ← full map at v2
        ├── delta-v3.md
        └── value-map-v3.md       ← latest is always the highest version number
```

**Never edit or delete existing files.** Each change is a new pair: delta + updated value map.

## The process

### Step 1 — Read the metaframework and locate the feature

1. Read all six meta documents for product-level context:
   - `meta/product.md`, `meta/business-rules.md`, `meta/technical.md`
   - `meta/design.md`, `meta/telemetry.md`, `meta/security.md`
2. Find the feature folder: `meta/features/[feature-slug]/`.
3. If it doesn't exist: tell the user this feature has no Value Map yet and they should run **valuemap** first.
4. Find the latest value map — it's the one with the highest version number (e.g., `value-map-v3.md`).
5. Read the latest value map in full.

### Step 2 — Understand the change

Review what the user has described. Then ask targeted questions about anything ambiguous — **all at once**, not conversationally.

Focus on:
- **Scope:** Which specific rules, behaviors, or sections are affected?
- **Reason:** Why is this changing? (new requirement, bug fix, product decision, compliance?)
- **New behavior:** What exactly should happen now that didn't before (or vice versa)?
- **Conflicts:** Does this change contradict anything in the current Value Map or the meta docs?
- **Side effects:** Does this cascade to other rules, validations, or side effects?
- **Open questions closed:** Does this resolve any Open Questions from previous versions?

If the change description is already detailed enough, skip questions and proceed.

### Step 3 — Determine the new version number

Current version = highest N in `value-map-vN.md` in the folder.
New version = N + 1.

You will write two files:
- `meta/features/[feature-slug]/delta-v[N+1].md`
- `meta/features/[feature-slug]/value-map-v[N+1].md`

### Step 4 — Write delta-v[N+1].md

The delta records the change itself — not the full updated state, just what moved and why.

```markdown
# Delta: [Feature Name] — v[N] → v[N+1]
**Date:** [YYYY-MM-DD]
**Reason:** [Why this change is happening]

## Summary
One or two sentences describing the overall change.

## Changes

### Added
- [New rule, expectation, constraint, or section content]

### Modified
- **[Section > Item]:** [Old text] → [New text]

### Removed
- [Rule, expectation, or constraint that no longer applies]

### Open Questions Resolved
- [Question from vN] → [Answer / resolution]

### New Open Questions
- [ ] [Anything this change raises that still needs an answer]
```

### Step 5 — Write value-map-v[N+1].md

Write the full, updated Value Map. This is not a diff — it's the complete current state, as if writing fresh today, with all changes from the delta applied.

Use the same structure as the original Value Map:

```markdown
# Value Map: [Feature Name]
**Version:** v[N+1]
**Date:** [YYYY-MM-DD]
**Status:** Active
**Previous version:** value-map-v[N].md

## Overview
...

## Actors
...

## Business Rules
...

## User Expectations
...

## Validations & Constraints
...

## Edge Cases
...

## Side Effects
...

## Acceptance Criteria
...

## Open Questions
...
```

The `Previous version:` line is the only reference to history inside the value map itself — it stays self-contained. Full history lives in the delta files.

### Step 6 — Append to history.md

Append an entry to `meta/features/[feature-slug]/history.md`:

```markdown
---
## [YYYY-MM-DD] — Delta v[N+1]: [short change title]
**Skill:** delta
**Reason:** [why this change happened]
**Changes:** [1–2 line summary: what was added, modified, removed]
**Open questions resolved:** [count, or "none"]
**New open questions:** [count, or "none"]
**Files:** delta-v[N+1].md · value-map-v[N+1].md
```

### Step 7 — Confirm and summarize

After writing all files:

> "Delta recorded in `meta/features/[feature-slug]/delta-v[N+1].md`. Updated Value Map published to `meta/features/[feature-slug]/value-map-v[N+1].md`. History updated.
>
> **Changes:** [1–3 bullet summary of what changed]"

Flag any new Open Questions explicitly.

## Tips

- The delta document is the reason trail — be specific about *why* something changed, not just *what*. Future readers need this.
- If a change resolves an Open Question from an earlier version, note it in the delta. It closes the loop.
- If a change contradicts a product-level business rule in `meta/business-rules.md`, flag it rather than silently overriding it — the user may need to update the meta docs too.
- If the user describes a change that doesn't actually affect any rule or expectation (e.g., a UI-only change with no behavior change), write a minimal delta that records the context and explicitly states "no business rules changed."
