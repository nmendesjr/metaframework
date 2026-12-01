# Metaframework

A set of Claude Code skills for building software systematically — from product definition through feature mapping, prototyping, implementation, testing, and documentation.

Every feature built with this system has a complete, versioned paper trail: why it was built, what it does, how it was built, how it tested, and a dedicated agent that knows everything about it.

---

## The idea

Most engineering problems aren't technical — they're communication problems. Requirements get misunderstood. Business rules live in someone's head. The code diverges from what was spec'd. Tests check the wrong things. A new engineer picks up a feature and has no idea how it's supposed to work.

Metaframework forces the conversation that usually gets skipped. Before any code is written, the product's rules, stack, design system, telemetry standards, and security requirements are locked into a `meta/` folder. Before any feature is implemented, its business rules, edge cases, and acceptance criteria are mapped in a value map. After it's built, an agent carries the full context forward.

The result: every feature is built to spec, every change is traceable, and nothing lives only in someone's head.

---

## Skills

There are seven skills. They form a chain, but can also be used independently.

### `meta`
Initializes the product foundation. Interviews you to produce six documents that every other skill reads as context.

**Run once per project** (or update individual docs as decisions are made).

```
meta/
├── product.md        ← what the product is, who it's for, goals
├── business-rules.md ← product-wide rules, compliance, data, permissions
├── technical.md      ← stack, architecture, conventions, decisions
├── design.md         ← design system, components, accessibility
├── telemetry.md      ← logging standards, analytics events, monitoring
├── security.md       ← auth/authz, encryption, PII, secrets
└── features/         ← feature value maps live here
```

---

### `valuemap`
Maps a feature from a PRD or description into a structured guide. Asks gap-filling questions all at once, then produces a value map covering business rules, user expectations, validations, edge cases, side effects, and acceptance criteria.

**Run once per feature** to establish the spec before building.

Output: `meta/features/[feature-slug]/value-map-v1.md`

---

### `delta`
Records a change to an existing feature. Writes a delta document (what changed and why) and publishes a new full value map on top. History is immutable — existing files are never touched.

**Run whenever requirements change.**

Output: `meta/features/[slug]/delta-v2.md` + `value-map-v2.md`

---

### `prototype`
Builds a fast, clickable UI prototype with no backend. Everything is stubbed — hardcoded fixtures, mock users, fake responses. The goal is something you can put in front of users today.

**Run before valuemap** to validate the concept, or after valuemap to show stakeholders a working version fast.

Output: prototype UI code + `meta/features/[slug]/prototype-v1.md` with a true-up checklist

---

### `project`
Implements the feature as production code. Reads all meta docs and the feature's value map, surveys the existing codebase, asks only the remaining technical questions, then builds. Writes a versioned build log.

**Run after valuemap** (or after delta for a re-build).

Output: code + `meta/features/[slug]/build-vN.md`

---

### `test`
Writes unit tests and business logic tests, runs them, scores the results, and produces a QA handover document. Every business rule and acceptance criterion in the value map must trace to either an automated test or a manual QA scenario. Failing tests are classified as code bugs, test bugs, or spec gaps — and concrete build suggestions are made for each.

**Run after project.**

Output: tests + `meta/features/[slug]/test-report-vN.md` + `qa-vN.md`

---

### `agent`
Creates a dedicated feature agent and a technical map. The agent carries the full feature context — business rules, codebase location, test commands, QA scenarios, history — and can run tests, detect regressions, and answer questions about the feature. The technical map documents how the feature actually works: data flows, external dependencies, telemetry, security, and a safe-change checklist.

**Run after test** to close the lifecycle. Re-run after any delta cycle to keep the agent current.

Output: `meta/features/[slug]/agent-vN.md` + `technical-map-vN.md`

---

## Workflows

### Full path — spec first
Best for features with clear requirements, or anything touching security/payments/core flows.

```
meta → valuemap → project → test → agent
```

### Fast path — validate first
Best for new concepts, uncertain UX, or anything you want to test before committing.

```
meta → prototype → [user sessions] → valuemap → project → test → agent
```

### Change path — after a feature is live
```
delta → project → test → agent
```
*(Add `prototype` between `delta` and `project` to validate the change visually first.)*

---

## The `meta/features/` folder

Every feature gets its own folder. All artifacts are versioned and append-only — nothing is ever overwritten.

```
meta/features/checkout-flow/
├── value-map-v1.md        ← valuemap skill
├── prototype-v1.md        ← prototype skill (optional)
├── build-v1.md            ← project skill
├── test-report-v1.md      ← test skill
├── qa-v1.md               ← test skill
├── agent-v1.md            ← agent skill
├── technical-map-v1.md    ← agent skill
├── delta-v2.md            ← delta skill (when requirements change)
├── value-map-v2.md        ← delta skill
├── build-v2.md            ← project skill (re-build)
├── test-report-v2.md      ← test skill
├── qa-v2.md               ← test skill
├── agent-v2.md            ← agent skill
├── technical-map-v2.md    ← agent skill
└── history.md             ← append-only timeline, written by every skill
```

**Version numbers are consistent across the chain.** `build-v2` was built from `value-map-v2`, tested in `test-report-v2`, and documented in `agent-v2`. The version line at the top of each file is the trust indicator.

---

## `history.md`

Every skill appends a dated entry to `meta/features/[slug]/history.md`. It's an append-only log of everything that happened to the feature — a complete audit trail.

```
# Feature History: Checkout Flow

---
## 2024-01-10 — Value Map v1 created
Skill: valuemap
...

## 2024-01-14 — Build v1
Skill: project
...

## 2024-01-15 — Test Run v1
Score: 17/20 (85%)
...

## 2024-01-22 — Delta v2: add guest checkout
Skill: delta
Reason: PM decision — reduce friction for first-time buyers
...
```

---

## What each skill reads from `meta/`

| Skill | product | business-rules | technical | design | telemetry | security |
|---|---|---|---|---|---|---|
| valuemap | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| delta | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| prototype | ✓ | ✓ | ✓ | ✓ | aware | aware |
| project | ✓ | ✓ | ✓ | ✓ | ✓ (implements) | ✓ (implements) |
| test | ✓ | ✓ | ✓ | ✓ | ✓ (verifies) | ✓ (verifies) |
| agent | ✓ | ✓ | ✓ | ✓ | ✓ (reports gaps) | ✓ (reports gaps) |

`prototype` reads telemetry and security for awareness — if a business rule surfaces in the UI it must be shown — but does not implement either.

---

## Installing the skills

Each skill in `skills/` is a `SKILL.md` file. To use them in Claude Code, install each one through your Claude Code skill settings, pointing at the `SKILL.md` file for each skill.

---

## Philosophy

**The value map is the source of truth.** Not the ticket, not the Slack message, not the PR description. If a behavior isn't in the value map, it's either missing (add it via delta) or out of scope (don't build it).

**History is immutable.** No file is ever overwritten. A change always produces new files on top of existing ones. The folder is a complete audit trail.

**Standards are set at the top.** Security, telemetry, and design requirements are defined once in `meta/` and inherited by everything. A feature doesn't negotiate its own security model.

**Prototypes are questions, not commitments.** Build fast to learn. Formalize once you know.

**The agent ages.** An agent whose version doesn't match the current value map is stale. Re-run `agent` after every delta cycle.
