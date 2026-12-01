---
name: prototype
description: >
  Builds a fast, clickable prototype of a feature focused entirely on what users can see and interact with — no backend, no auth, no telemetry, no real data connections. Everything is stubbed or hardcoded. The goal is something you can put in front of a user today. Use this skill when you want to test a concept quickly, validate a flow before committing to full implementation, or show stakeholders something working without building the whole thing. Triggers on "build a prototype", "make something clickable", "just show the UI", "prototype this", "mock this up", "get something in front of users", or any request to build fast without worrying about backend concerns. Can run from a feature description alone — a full value map is not required, though it helps.
---

# Prototype

Prototype is the fast path. It builds something visible and interactive as quickly as possible — something you can put in front of a real user, run a session with, or show a stakeholder. Nothing is wired to real systems. Everything that would normally require backend work is stubbed.

The output is working UI code with hardcoded fixtures, local state, and mocked interactions. It looks right, feels right, and behaves right — but none of it is production-ready.

When the prototype has been validated and it's time to build for real, the **project** skill replaces the stubs with real implementation, following the full metaframework.

## What prototype cares about

| In scope | Out of scope |
|---|---|
| Visual design — matches design system | Real API calls |
| User flows — all states navigable | Database reads/writes |
| Interactions — forms, clicks, transitions | Authentication and authorization |
| Business rules visible at the UI level | Telemetry and analytics |
| Component standards and accessibility | Security controls |
| Responsive behavior | Error handling for backend failures |
| All UI states: empty, loading, error, success | Real data or real users |

Prototype reads `telemetry.md` and `security.md` for awareness — if a business rule surfaces in the UI (e.g. "free users see a lock icon on this button"), it must be represented. But no telemetry is instrumented and no security controls are implemented.

## The chain

```
meta       → product foundation (read in full)
prototype  → fast visible UI with stubbed data     ← this skill
             ↓ validate with users
valuemap   → formalize requirements from what you learned
project    → true up — replace stubs with real implementation
test / agent → verify and document
```

Prototype can also run after valuemap if the value map already exists — it uses it as the spec for what to show.

## Outputs

```
meta/features/[feature-slug]/
├── prototype-v1.md     ← what was built, what's stubbed, true-up checklist
└── history.md          ← this skill appends an entry

[codebase]/             ← prototype UI files, following project conventions
```

Prototype files live in the codebase alongside real code. Mark them clearly (see Step 6) so they're easy to find and replace during true-up.

---

## The process

### Step 1 — Read the metaframework

Read these documents before writing any code:
- `meta/product.md` — understand what the product is and who uses it
- `meta/business-rules.md` — know which rules surface at the UI level
- `meta/technical.md` — use the right stack and conventions
- `meta/design.md` — this matters most here: use the correct design system, components, tokens, and accessibility standards

Skim for awareness only (do not implement):
- `meta/telemetry.md` — note if any analytics events are referenced in the UI (e.g. a button label tied to an event name)
- `meta/security.md` — note if any permission rules affect what the UI shows (e.g. role-gated UI elements)

If `meta/` doesn't exist, tell the user to run the **meta** skill first. The design system especially matters — building prototype UI without knowing the component library wastes effort.

### Step 2 — Read the value map (if it exists)

Check for `meta/features/[feature-slug]/`. If a value map exists, read the latest version. It tells you:
- What the feature does
- Who uses it and in what roles
- What states the UI needs to show
- What business rules are visible to the user

If no value map exists yet, work from the feature description the user provided. This is fine — prototype often comes before valuemap. Just note in `prototype-v1.md` that no value map exists yet, and suggest running **valuemap** after the prototype is validated.

### Step 3 — Identify the UI states

Before writing code, map out every screen and state the prototype needs to show. For each user flow:

1. **Entry state** — what does the user see when they first arrive?
2. **In-progress states** — what changes as the user interacts? (typing in a form, loading, selecting options)
3. **Success state** — what does the user see when the action completes?
4. **Empty state** — what if there's no data yet?
5. **Error state** — what does a failure look like? (even if stubbed — just the visual)
6. **Role-gated states** — does anything look different depending on user role or plan tier?

Ask the user about any states that aren't clear — all at once, not conversationally.

### Step 4 — Ask the minimum necessary questions

Only ask what you genuinely cannot infer from the meta docs, the value map, or the feature description. Focus on:

- **Which states are highest priority?** If the prototype has to be short, what must be in it?
- **What data does it need to show?** What do realistic fixtures look like? (names, numbers, content — so the prototype doesn't feel like a blank template)
- **Are there any interactions that need to feel real?** (e.g. "the form validation must work", "the loading state must feel like a real delay")
- **Is there an existing screen or flow this connects to?** Any navigation in or out of this feature?

Keep this short. The whole point of prototype is speed.

### Step 5 — Build the prototype

Build the UI using the project's stack and design system from `meta/technical.md` and `meta/design.md`. Follow all component and accessibility standards — a prototype that ignores the design system creates rework later.

**Stub everything that requires a backend:**

- **Data:** use hardcoded fixture objects or a local JSON file. Name it clearly: `[feature]-fixtures.ts` or similar.
- **API calls:** replace with functions that return the fixture data, optionally with a fake delay (`await sleep(800)`) to simulate network behavior.
- **Auth:** assume an authenticated user. Hardcode a mock user object with realistic properties (name, role, plan tier). Do not implement any login flow.
- **Writes:** form submissions, button clicks that would create or mutate data — show the success state directly after a brief delay. Nothing is actually saved.
- **External services:** replace with stub responses that show what a real response would look like.

**Show all states:** use UI controls (a toggle, a dropdown, a "simulate error" button) to let the viewer switch between states without reloading. This is much more useful in a user session than a single static state.

**Mark prototype code clearly.** Add a comment at the top of every file that is prototype-only:

```
// PROTOTYPE — not production code
// Stubs: [list what this file stubs]
// True-up: replace with [what it should connect to]
```

**Follow the design system exactly.** Use the correct components, tokens, spacing, and typography from `meta/design.md`. The visual fidelity should be high — users react to what they see, and a rough prototype produces misleading feedback.

### Step 6 — Write prototype-v[N].md

Write `meta/features/[feature-slug]/prototype-v[N].md`:

```markdown
# Prototype: [Feature Name]
**Version:** v[N]
**Date:** [YYYY-MM-DD]
**Value Map version:** [vN or "none — run valuemap after validation"]
**Status:** Prototype — not production-ready

## What was built
[1–2 paragraph description of what the prototype shows and what flows are navigable.]

## UI states covered
- [x] [State name] — [file]
- [x] [State name] — [file]
- [ ] [State not built — reason]

## Files
| File | Purpose | Prototype-only? |
|---|---|---|
| `[path]` | [what it does] | Yes / No |

## Stubs — true-up checklist
Everything in this list must be replaced with real implementation during **project**.

- [ ] **Data fixtures** — `[file]` → replace with API call to `[endpoint or service]`
- [ ] **Mock user** — `[file]` → replace with real auth session
- [ ] **Form submission** — `[file]` → replace with real mutation to `[service/table]`
- [ ] **[Other stub]** → replace with [real thing]

## What to validate with users
Suggested questions and observations for the user research session:

- [What to watch for — does the user understand what this screen is for?]
- [What to test — can the user complete [action] without guidance?]
- [What to ask — open question about a design decision that's still uncertain]

## What was learned (fill in after validation)
> [Leave blank until after the user session. Fill in here before running valuemap / project.]

## Suggested next steps
1. Run user sessions with this prototype
2. Fill in "What was learned" above
3. Run **valuemap** to formalize requirements based on what you learned (or update existing value map with **delta**)
4. Run **project** to true up — the stub checklist above is the implementation backlog
```

### Step 7 — Append to history.md

```markdown
---
## [YYYY-MM-DD] — Prototype v[N]
**Skill:** prototype
**Status:** Not production-ready — stubs in place
**States built:** [list]
**Stubs:** [count] items to replace during true-up
**Files:** prototype-v[N].md
```

### Step 8 — Confirm and hand off

> "Prototype built. [N] UI states navigable.
>
> **Prototype log:** `meta/features/[feature-slug]/prototype-v[N].md`
> **True-up checklist:** [N] stubs to replace when moving to production
>
> Next: run user sessions, fill in 'What was learned', then run **valuemap** (or **delta**) followed by **project** to build the real thing."

---

## Principles

**Speed over completeness.** The prototype's job is to generate learning, not to be correct. A prototype that ships in two hours and teaches you something is worth more than a perfect one that ships in two days.

**High visual fidelity, zero backend fidelity.** Users react to what they see. Use the real design system, real copy, realistic data. The backend doesn't matter yet — but the UI does.

**Every stub is a decision deferred, not forgotten.** The true-up checklist in `prototype-v[N].md` is the implementation backlog. Nothing is thrown away — it's just parked.

**Don't prototype security or telemetry.** These are not visible to users and cannot be validated in a prototype session. They get implemented correctly during **project**.

**A prototype is not a commitment.** What gets validated may differ from what was built. The value map and project skills exist to formalize the real thing — the prototype is a question, not an answer.
