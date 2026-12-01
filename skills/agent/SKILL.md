---
name: agent
description: >
  After a feature has been fully built and tested, creates a dedicated feature agent and a technical map. The agent is a self-contained context file that knows everything about the feature — its full history, business rules, code location, test suite, and telemetry — and can run QA tests, answer questions, and flag regressions. The technical map documents how the feature works technically: its architecture, data flows, external dependencies, telemetry, and known limitations. Use this skill when a feature's first full cycle (valuemap → project → test) is complete, or after a delta cycle. Triggers on "create the agent for X", "generate the feature agent", "run agent", "build the technical map", "finalize X", or any request to wrap up a completed feature. Can be re-run when the feature is updated — it always produces a new versioned agent and technical map on top of the existing history.
---

# Agent

Agent closes the feature lifecycle. Once a feature has been built and tested, this skill produces two things:

1. **A feature agent** — a self-contained definition file that acts as a dedicated expert on this feature. It carries all the context accumulated through the lifecycle and can run the QA suite, answer questions about behavior, verify regressions, and be updated as the feature evolves.

2. **A technical map** — a comprehensive document of how the feature actually works: its architecture, what it reads and writes, what external systems it touches, what telemetry is in place, and what a future engineer needs to know to work on it safely.

Both are versioned. When the feature changes (a new delta + build + test cycle), re-run this skill to generate updated versions that reflect the current state.

## The chain

```
meta       → product foundation
valuemap   → what the feature must do
delta      → updates requirements
project    → builds the code
test       → verifies the code
agent      → creates the feature agent + technical map     ← this skill
```

## Outputs

```
meta/features/[feature-slug]/
├── value-map-v1.md
├── build-v1.md
├── test-report-v1.md
├── qa-v1.md
├── agent-v1.md            ← feature agent definition (this skill)
├── technical-map-v1.md    ← technical map (this skill)
└── history.md             ← this skill appends an entry
```

Version N matches the current value map / build / test cycle. Re-running after a delta produces `agent-v2.md` and `technical-map-v2.md`.

---

## The process

### Step 1 — Read the full feature lifecycle

Read everything in `meta/features/[feature-slug]/`:

- All value map versions (read them in order — understand how the feature evolved)
- All delta files (understand why it changed)
- The latest `build-vN.md` (what was built, what files, what decisions, what assumptions)
- The latest `test-report-vN.md` (what passed, what failed, what was suggested)
- The latest `qa-vN.md` (manual test scenarios)
- `history.md` (the full timeline)

Also read all six meta documents: `meta/product.md`, `meta/business-rules.md`, `meta/technical.md`, `meta/design.md`, `meta/telemetry.md`, `meta/security.md`.

Then read every source file listed under "Files created" and "Files modified" in the latest `build-vN.md`. Read them carefully — the technical map comes from the actual code, not just the docs.

### Step 2 — Write agent-vN.md

The agent definition is the system prompt and context brief for a Claude agent dedicated to this feature. It is not a summary — it is a full, operational brief. Any agent reading this file should be able to:

- Answer questions about the feature's behavior with precision
- Run the test suite and interpret results
- Identify whether a proposed change would violate a business rule
- Detect regressions against the value map
- Know where everything lives in the codebase

Write `meta/features/[feature-slug]/agent-v[N].md`:

```markdown
# Feature Agent: [Feature Name]
**Version:** v[N]
**Generated:** [YYYY-MM-DD]
**Value Map version:** v[N]
**Build version:** v[N]
**Test version:** v[N]

---

## Identity

You are the dedicated agent for the **[Feature Name]** feature in the **[Product Name]** product. You have complete knowledge of this feature's requirements, implementation, test coverage, and history. Your job is to answer questions about it accurately, run its tests on demand, and flag anything that contradicts the spec.

---

## Product context

[Pull from meta/product.md — 2–3 sentences on what the product is and who uses it. Enough for the agent to understand where this feature sits.]

## Standards that govern this feature

**Design:** [Key design system and accessibility requirements from meta/design.md that apply to this feature]

**Telemetry:** [Required logging levels, analytics events, and monitoring SLOs from meta/telemetry.md that this feature must comply with]

**Security:** [Auth/authz pattern, PII handling rules, and any secrets-related requirements from meta/security.md relevant to this feature]

---

## What this feature does

[Clear prose description of the feature — not a list, not a summary. What it does, who uses it, what problem it solves, what happens when it runs. Should be detailed enough that an engineer unfamiliar with the codebase could understand it completely.]

---

## Business rules

The following rules govern this feature. They are non-negotiable. Any code change, response, or suggestion that violates these must be flagged immediately.

[Copy every business rule from the latest value map — numbered, unambiguous. Note which came from the product-level business-rules.md.]

---

## Validations and constraints

[Copy the validations table from the latest value map.]

---

## Edge cases

[Copy all edge cases from the latest value map, including expected behavior for each.]

---

## Side effects

Every time this feature runs, the following happen. Any deviation is a bug.

[List all side effects from the latest value map — records created, emails sent, webhooks fired, state mutations.]

---

## Codebase location

| What | File | Purpose |
|---|---|---|
| [Component / module name] | `[path/to/file]` | [What it does] |
| ... | ... | ... |

[Derived from build-vN.md "Files created" and "Files modified".]

---

## Running the tests

To run the full test suite for this feature:

```bash
[test runner command for this feature's tests]
```

Expected output on a clean pass:
- [N] tests, all passing
- Coverage: [line]%, [branch]%

**To run only unit tests:**
```bash
[command]
```

**To run only business logic tests:**
```bash
[command]
```

If a test fails, compare the failure against the business rules above. Classify it:
- **Code bug** — the implementation violates the spec; the code needs to change
- **Test bug** — the test assertion is wrong; the test needs to change  
- **Spec gap** — the value map didn't cover this case; run delta to update it first

---

## QA scenarios

The following scenarios must pass for the feature to be considered healthy. These are the manual verification steps from `qa-v[N].md`.

[List every QA scenario with its precondition, steps, and expected result. Keep the format scannable.]

---

## Known limitations and assumptions

[Copy from build-vN.md "Assumptions" and "Known gaps". These are things that may need attention in a future delta.]

---

## History summary

[Brief prose summary of how the feature evolved — what changed between versions and why. Derived from history.md and the delta files. Should read like a commit log narrative, not a table.]

---

## How to update this agent

When the feature changes:
1. Run **delta** with the change description
2. Run **project** to rebuild
3. Run **test** to verify
4. Re-run **agent** — it will produce `agent-v[N+1].md` and `technical-map-v[N+1].md`

Never manually edit this file. It is generated from the lifecycle artifacts and should always reflect a complete, consistent state.
```

---

### Step 3 — Write technical-map-vN.md

The technical map is for engineers. It documents how the feature actually works — not what it should do (that's the value map) but how it does it in the current codebase. Someone picking up this feature for the first time should be able to read this document and understand it deeply enough to work on it safely.

Write `meta/features/[feature-slug]/technical-map-v[N].md`:

```markdown
# Technical Map: [Feature Name]
**Version:** v[N]
**Build version:** v[N]
**Generated:** [YYYY-MM-DD]

---

## Architecture overview

[1–2 paragraphs. How is this feature structured? What are its main moving parts and how do they relate? Where does it sit in the broader system architecture? Draw a simple ASCII diagram if the structure has multiple layers worth showing.]

---

## Entry points

How users or systems reach this feature:

| Entry point | Type | File |
|---|---|---|
| [Route / event / trigger] | [user action / API call / scheduled / webhook] | `[file]` |

---

## Data flow

Step-by-step: what happens when this feature runs, from trigger to completion.

1. [Step — what happens, what reads or writes what]
2. [Step]
...

---

## What it reads

| Data source | What is read | File where this happens |
|---|---|---|
| [DB table / API / cache / local state] | [specific fields or query] | `[file:line]` |

---

## What it writes

| Target | What is written | Trigger | File |
|---|---|---|---|
| [DB table / API / queue / cache] | [what gets created or mutated] | [when] | `[file:line]` |

---

## External dependencies

| Dependency | Purpose | How it's called | Failure behavior |
|---|---|---|---|
| [Service / API / library] | [what it's used for] | [sync / async / webhook] | [what happens if it's down or errors] |

---

## Telemetry

### Logs
| Event | Level | Location | Fields logged |
|---|---|---|---|
| [log event] | info / warn / error | `[file:line]` | [field names] |

### Analytics events
| Event name | Trigger | Properties | File |
|---|---|---|---|
| [event] | [when it fires] | [properties sent] | `[file:line]` |

### Monitoring / alerts
| What is monitored | Tool | Threshold / condition | Who is alerted |
|---|---|---|---|
| [metric or error] | [Datadog / Sentry / etc.] | [condition] | [team / channel] |

If no telemetry is currently set up, say so explicitly and note it as a gap.

---

## Error states

| Error | Cause | Handling | User-visible |
|---|---|---|---|
| [error type] | [what causes it] | [how the code handles it] | [what the user sees, if anything] |

---

## Performance characteristics

- **Typical latency:** [p50 / p99 if known, or "not measured"]
- **Volume:** [expected requests per day / hour, or "unknown"]
- **Caching:** [what is cached, where, TTL]
- **Pagination / lazy loading:** [if applicable]
- **Known bottlenecks:** [anything that may not scale]

---

## Security considerations

- **Authentication required:** [yes/no — which routes/actions]
- **Authorization:** [what permission checks exist and where]
- **Input sanitization:** [where and how]
- **Sensitive data:** [what PII or secrets this feature touches, and how they're handled]

---

## Known limitations

[Anything that's known to be incomplete, fragile, or not production-ready. Derived from build-vN.md "Known gaps" and test-report-vN.md "Coverage gaps".]

---

## Safe change checklist

Before modifying this feature, verify:
- [ ] The relevant value map version is loaded (latest: `value-map-v[N].md`)
- [ ] The test suite passes on the current branch
- [ ] Any requirement change has a delta file before the code changes
- [ ] New side effects are reflected in the value map
- [ ] Telemetry is updated if new events or logs are added
```

---

### Step 4 — Append to history.md

```markdown
---
## [YYYY-MM-DD] — Agent v[N] generated
**Skill:** agent
**Value Map version:** v[N]
**Build version:** v[N]
**Test version:** v[N]
**Files:** agent-v[N].md · technical-map-v[N].md
**Summary:** [1-line summary of what was captured — e.g. "Initial agent and technical map for checkout flow, covering Stripe integration, cart state, and email side effects"]
```

### Step 5 — Confirm and present

After writing all files:

> "Feature agent and technical map generated.
>
> **Agent:** `meta/features/[feature-slug]/agent-v[N].md` — load this into any session to get a full-context expert on this feature.
> **Technical map:** `meta/features/[feature-slug]/technical-map-v[N].md` — the engineering reference for this feature.
>
> When the feature changes: run delta → project → test → agent to keep both up to date."

---

## Principles

**The agent is generated, not authored.** It is assembled from the lifecycle artifacts — value maps, build logs, test reports. It should not contain opinions or additions not grounded in those documents. If something isn't in the history, it isn't in the agent.

**The technical map reflects reality, not intent.** The value map says what the feature should do. The technical map documents what it actually does, based on the code. If there's a gap between them, name it — don't paper over it.

**Telemetry gaps are gaps, not omissions.** If the feature has no logging, no analytics, no monitoring — say so explicitly in the technical map. Missing observability is worth flagging, not hiding.

**The agent ages.** An agent generated from v1 is stale after a delta. Never use an agent whose version doesn't match the current value map version for anything consequential. The version line at the top is the trust indicator.
