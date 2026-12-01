---
name: valuemap
description: >
  Runs a structured interview on a PRD, feature description, or user story to surface every business rule, constraint, and expectation — then produces a Value Map stored in meta/features/. Use this skill whenever a user shares a PRD, feature spec, user story, or requirements document and wants to fully understand or document what the feature must do. Also triggers on "map this feature", "what are the rules for X", "help me define requirements", "run a valuemap", "build a value map", or "analyze this PRD". Even if the user only pastes a few sentences of context, run this skill — a brief description still benefits from being mapped before coding starts. Requires meta/ to exist; if it doesn't, run the meta skill first.
---

# ValueMap

ValueMap turns a rough feature description into a precise, shared understanding before any code is written. The output is a **Value Map** — a structured guide capturing every business rule, expectation, and constraint the feature must satisfy.

Each feature gets its own folder inside `meta/features/`. Every version of the Value Map is stored there permanently. When a feature changes, the **delta** skill adds a delta document and publishes a new version on top — the folder always has the full history.

## Folder structure

```
meta/
├── product.md
├── business-rules.md
├── technical.md
└── features/
    └── [feature-slug]/
        ├── value-map-v1.md       ← this skill writes this
        ├── delta-v2.md           ← delta skill writes this
        └── value-map-v2.md       ← delta skill writes this
```

**Never edit or delete existing files.** History is immutable. A change always produces a new delta + new value-map version via the delta skill.

## The process

### Step 1 — Read the metaframework

Before anything else, read all six meta documents:
- `meta/product.md`
- `meta/business-rules.md`
- `meta/technical.md`
- `meta/design.md`
- `meta/telemetry.md`
- `meta/security.md`

If `meta/` doesn't exist, tell the user: "No metaframework found. Run the **meta** skill first to set up the product foundation, then come back to map features."

These documents are your context. The feature value map inherits product-wide business rules, technical patterns, design standards, telemetry requirements, and security requirements — do not ask about things already defined there. Reference them when relevant rather than re-stating them.

### Step 2 — Understand the input

When the user provides a PRD, description, or story:

1. Read it carefully. Extract everything already specified: actors, triggers, happy paths, stated constraints.
2. Cross-reference with the meta docs — anything already covered product-wide does not need to be re-established in the feature map, only referenced.
3. Identify what's *missing* — gaps where behavior is ambiguous or unspecified at the feature level.
4. Do **not** start asking questions yet. First, acknowledge what you understood.

Open with a brief summary:
> "Here's what I understood from your description: [2–3 sentence summary]. Before I build the Value Map, I have some questions to fill in the gaps."

### Step 3 — Conduct the interview

Ask targeted questions to fill the gaps you found. Ask **all of them at once** in a single message — not conversationally one at a time. Group by theme. Keep questions concrete and specific.

Do not ask about anything already defined in the meta docs. Reference them when relevant (e.g., "per business-rules.md, all data is archived not deleted — does that apply here?").

Cover these areas (ask only what's relevant, skip what's already clear):

**Actors & context**
- Who are the users of this feature? Are there different roles with different permissions?
- In what context does this feature appear?

**Triggers & entry points**
- What action or event starts this feature?
- Can a user arrive mid-flow (e.g., via deep link or notification)?

**Business rules**
- What must always be true for this feature to work correctly?
- What is explicitly forbidden?
- Are there conditions that change the behavior (plan type, role, feature flags)?

**Validation & errors**
- What inputs does this feature accept, and what validation applies to each?
- What should happen when validation fails?
- What edge cases could cause silent failure or unexpected behavior?

**State & side effects**
- Does this feature read from or write to persistent state?
- What other parts of the system does this feature affect?
- Is the action reversible?

**Success & metrics**
- What does "success" look like for a user completing this feature?
- Any performance, latency, or volume constraints?

**Regulatory & compliance**
- Any legal, privacy, or security requirements not already in business-rules.md?

### Step 4 — Determine the feature slug and version

Before writing any file:

1. Derive a `feature-slug` from the feature name: lowercase, hyphenated, no spaces (e.g., `user-authentication`, `checkout-flow`).
2. Check if `meta/features/[feature-slug]/` already exists.
   - If it does **not exist**: this is v1. Create the folder.
   - If it **does exist**: do not proceed — tell the user this feature already has a Value Map and they should use the **delta** skill to update it.

### Step 5 — Write value-map-v1.md

Write the Value Map to `meta/features/[feature-slug]/value-map-v1.md`:

```markdown
# Value Map: [Feature Name]
**Version:** v1
**Date:** [YYYY-MM-DD]
**Status:** Active

## Overview
One paragraph describing what the feature does and why it exists.

## Actors
| Actor | Role | Permissions |
|---|---|---|
| ... | ... | ... |

## Business Rules
Numbered list. Each rule is a single, unambiguous statement of what must be true.
Where a rule is inherited from the product level, note it: *(from business-rules.md)*

1. [Rule]
2. [Rule]

## User Expectations
What users expect at each step of the flow. Written from the user's perspective.

- When [user does X], they expect [Y] to happen.

## Validations & Constraints
| Field / Input | Validation | Error Behavior |
|---|---|---|
| ... | ... | ... |

## Edge Cases
- **[Edge case]:** [Expected behavior]

## Side Effects
- Records created / modified
- Emails / notifications sent
- External systems called

## Acceptance Criteria
- [ ] ...

## Open Questions
- [ ] ...
```

### Step 6 — Write history.md

Create `meta/features/[feature-slug]/history.md` with the first entry:

```markdown
# Feature History: [Feature Name]

---
## [YYYY-MM-DD] — Value Map v1 created
**Skill:** valuemap
**Summary:** [1-line description of what this feature does]
**Open questions:** [count, or "none"]
**Value Map:** value-map-v1.md
```

This file is append-only. Every subsequent skill run (delta, project, test) will add an entry below this one.

### Step 7 — Confirm and offer next steps

After writing both files:
> "Value Map written to `meta/features/[feature-slug]/value-map-v1.md`. History started at `history.md`. When this feature needs to change, run the **delta** skill with a description of what's changing."

## Tips for a good Value Map

- Keep business rules atomic. One rule = one statement. Split anything with an "and".
- Write exceptions as separate rules, not clauses.
- Use precise language. "User" is vague; "authenticated user with an active subscription" is not.
- Reference the meta docs rather than duplicating them — if a rule is already in `business-rules.md`, note it rather than rewriting it.
- Mark anything unresolved as an Open Question — never guess.
- After drafting, ask: "Could an engineer build this feature from this document alone?" If not, something is missing.
