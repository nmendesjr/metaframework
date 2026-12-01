---
name: project
description: >
  Implements a feature as working code, using the metaframework and feature Value Map as the source of truth. Reads meta/ docs and the feature's latest value map, surveys the existing codebase, asks only the technical questions not already answered, then builds. Use this skill whenever a user asks to implement, build, or code a feature that has a Value Map in meta/features/. Triggers on "build this feature", "implement X", "write the code for X", "run project", "project the X feature", or any request to turn a value map into code. Requires meta/ and a value map for the target feature; if either is missing, direct the user to run meta or valuemap first.
---

# Project

Project is the implementation step. By the time it runs, the *what* is already defined in the Value Map and the *how* is partially defined in the technical meta. Project fills the remaining gaps with targeted questions, then builds the feature as working code.

It writes two things: the code itself, and a versioned `build-vN.md` in the feature folder recording what was built, what files were created or modified, and what implementation decisions were made. It also appends an entry to `history.md` — the feature's append-only timeline that ties every value map, delta, build, and test run together.

## The chain

```
meta       → defines the product foundation
valuemap   → maps what a feature must do
delta      → updates the value map when requirements change
project    → builds the feature as code          ← this skill
test       → verifies the code against the spec
```

## Outputs

```
meta/features/[feature-slug]/
├── value-map-v1.md
├── delta-v2.md
├── value-map-v2.md
├── build-v1.md        ← this skill (built from value-map-v1)
├── build-v2.md        ← this skill (rebuilt after delta-v2)
└── history.md         ← append-only timeline; this skill appends an entry
```

**Version numbers match the value map version the build is based on.** Building from `value-map-v2.md` produces `build-v2.md`. This makes the full chain explicit: `value-map-v2 → build-v2 → test-report-v2`.

**Never overwrite an existing build file.** If `build-v2.md` already exists, something went wrong — tell the user and stop.

## The process

### Step 1 — Read the metaframework

Read all six meta documents before doing anything else:
- `meta/product.md` — product context
- `meta/business-rules.md` — product-wide rules, compliance, data constraints
- `meta/technical.md` — stack, architecture, conventions, decided choices
- `meta/design.md` — design system, component standards, accessibility requirements
- `meta/telemetry.md` — logging standards, required analytics events, monitoring SLOs
- `meta/security.md` — auth/authz patterns, encryption, PII rules, secrets handling

Everything in these documents is non-negotiable — build within them, don't ask about them. If the feature requires a deviation from any standard defined here, surface it explicitly rather than silently overriding it.

If `meta/` doesn't exist, stop and tell the user to run the **meta** skill first.

### Step 2 — Read the feature Value Map

1. Identify the target feature slug. If the user didn't specify, ask.
2. Find `meta/features/[feature-slug]/`. If it doesn't exist, tell the user to run **valuemap** first.
3. Read the latest value map (highest version number, e.g., `value-map-v3.md`).
4. Extract: actors, business rules, validations, edge cases, side effects, acceptance criteria, open questions.

If there are unresolved Open Questions in the value map, flag them to the user before proceeding. An unanswered question at this stage becomes a hidden assumption in the code — that's how bugs are born.

### Step 3 — Survey the existing codebase

Before writing a line of code, understand what already exists:

1. Look at the top-level file and folder structure.
2. Find files most relevant to this feature — look for existing patterns in routing, data models, components, services, or similar features already built.
3. Read enough to understand:
   - How existing features are structured (file naming, folder layout, separation of concerns)
   - How data flows through the system (how state is managed, how API calls are made, how errors are handled)
   - Any shared utilities, hooks, components, or modules this feature should use rather than recreate
   - Naming conventions in use

The goal is to build something that looks like it belongs — consistent with everything already there.

### Step 4 — Identify implementation gaps

Compare what you now know (meta docs + value map + codebase survey) against what you need to know to build the feature. Gaps are technical questions the meta docs didn't answer and that the existing code doesn't resolve.

Common gaps:
- **Data model:** how should new entities be structured? What fields, types, relationships?
- **API design:** new endpoints needed? What shape should request/response take?
- **State management:** where does this feature's state live? Local, global, server?
- **Error handling:** what should the UI/API do on each error class?
- **Third-party dependencies:** does this feature need a library not already in the project?
- **Testing:** what level of test coverage is expected? Unit, integration, e2e?
- **Performance:** any caching, pagination, or lazy-loading needed?

### Step 5 — Ask the remaining questions

Ask **all remaining questions at once** in a single message, grouped by theme. Only ask what you genuinely can't infer from the meta docs, the value map, or the existing code.

Be specific. Not "how should errors be handled?" but "the value map says the form should block submission on validation failure — should inline field errors appear immediately on blur, or only on submit?"

If you can make a reasonable default decision (consistent with the existing codebase), state your assumption instead of asking: "I'll follow the existing pattern of inline errors on blur — let me know if you want something different."

### Step 6 — Build the feature

Implement the feature. Follow these principles:

**Stay inside the lines.** The business rules and acceptance criteria in the value map are requirements, not suggestions. Build exactly what's specified. If something is in the value map, it must be in the code. If something isn't in the value map, don't add it.

**Match the codebase.** Use the same patterns, naming, and structure as the existing code. A new file should look like it was written by the same person who wrote the rest of the project.

**Reference the meta docs.** When making an implementation decision that connects to a product-level business rule or technical decision, note it in a code comment if the reason would otherwise be non-obvious to a future reader.

**Handle the edge cases.** The value map listed them — make sure the code handles them. Each edge case in the value map should map to a code path.

**Satisfy the acceptance criteria.** The value map's acceptance criteria checklist is your definition of done. Before writing `build.md`, verify each item is covered.

### Step 7 — Write build-v[N].md

After the code is written, write `meta/features/[feature-slug]/build-v[N].md` where N matches the value map version this build is based on:

```markdown
# Build: [Feature Name]
**Version:** v[N]
**Value Map version:** v[N]
**Date:** [YYYY-MM-DD]

## What was built
[1–2 paragraph summary of what was implemented.]

## Files created
- `[path/to/file]` — [what it does]
- `[path/to/file]` — [what it does]

## Files modified
- `[path/to/file]` — [what changed and why]

## Implementation decisions
Decisions made during this build that aren't captured in the value map or meta docs.

- **[Decision]:** [What was decided and why]

## Assumptions
Things that were inferred or defaulted, not explicitly specified.

- **[Assumption]:** [What was assumed and where it came from]

## Acceptance criteria coverage
- [x] [Criterion from value map] → [file/function that covers it]
- [ ] [Criterion not yet covered — explain why]

## Known gaps
Anything from the value map that wasn't implemented in this build, and why.
```

### Step 8 — Append to history.md

Append an entry to `meta/features/[feature-slug]/history.md`. Create the file with a header if it doesn't exist yet.

```markdown
---
## [YYYY-MM-DD] — Build v[N]
**Skill:** project
**Value Map version:** v[N]
**Files created:** [comma-separated list]
**Files modified:** [comma-separated list]
**Key decisions:** [1–2 line summary of the most important implementation choices made]
**Build log:** build-v[N].md
```

### Step 9 — Confirm and hand off

After writing both files, tell the user:

> "Feature built. Build log at `meta/features/[feature-slug]/build-v[N].md`.
>
> **Created:** [list of new files]
> **Modified:** [list of changed files]"

If any acceptance criteria are uncovered, name them explicitly. If there are Open Questions that became concrete assumptions during the build, flag them so the user can decide whether to update the value map.

## When requirements change mid-build

If, while building, you discover the value map is incomplete, contradictory, or doesn't match reality (e.g., the data model implies something the value map doesn't account for):

1. Stop and surface the conflict to the user.
2. Do not silently resolve it in code — that creates undocumented behavior.
3. Ask whether to update the value map first (run **delta**) or proceed with an explicit assumption logged in `build.md`.

The value map is the source of truth. Code that diverges from it without a delta is drift.
