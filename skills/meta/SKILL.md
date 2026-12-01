---
name: meta
description: >
  Initializes the metaframework for a new project by interviewing the user to produce six foundational documents: product, business rules, technical foundation, design system, telemetry standards, and security requirements. These documents live in a meta/ folder and serve as the shared context that all feature-level work (valuemap, delta, project, test, agent) inherits from. Use this skill when starting a new project, onboarding a codebase, or when no meta/ folder exists yet. Triggers on "set up the metaframework", "initialize meta", "create the product docs", "run meta", "document this project", or any request to establish foundational product or technical context before feature work begins. Individual documents can also be updated in isolation — e.g. "update the design system in meta" or "add a security rule to meta".
---

# Meta

Meta creates the foundation that everything else builds on. Before any feature gets mapped or any code gets written, the product needs to be understood at a structural level: what it does, what rules govern it, how it's built, how it looks, what it measures, and how it's secured.

The output is a `meta/` folder with six documents. Every subsequent skill reads these as context — they are the source of truth for the whole project.

## Folder structure

```
meta/
├── product.md        ← what the product is, who it's for, core goals
├── business-rules.md ← product-wide rules, compliance, data, permissions
├── technical.md      ← stack, architecture, patterns, conventions, decisions
├── design.md         ← design system, components, UX principles, accessibility
├── telemetry.md      ← logging standards, analytics events, monitoring, alerting
├── security.md       ← auth/authz, encryption, PII, secrets, vulnerability policy
└── features/         ← created empty; valuemap populates this
```

**These documents are living references, not frozen snapshots.** Update them in place as the product evolves, appending a dated `## Updated [YYYY-MM-DD]` section at the bottom of the relevant file to record what changed and why.

---

## The process

### Step 1 — Understand what the user already has

Ask: "Do you have any existing documentation — a README, a design doc, a pitch deck, a style guide, anything written down?" If yes, read it before asking questions. Extract everything already specified. If no, proceed with the full interview.

### Step 2 — Conduct the interview

Ask all questions in one message, organized by document. Skip any that existing documentation already answers clearly. If the user is in early stages and doesn't have answers for everything, that is fine — write what you have and mark the rest as `> **TBD:** [question]` in the document so it's visible and can be filled in later.

---

**For product.md:**

- What does this product do? One sentence.
- Who are the primary users? What problem does it solve for them?
- What are the core goals — what does success look like?
- What are the explicit non-goals — things this product deliberately does not do?
- What is the current stage? (idea, MVP, live, scaling)

**For business-rules.md:**

- What are the most important product-wide rules — things that must be true regardless of which feature a user is in? (e.g. "free users cannot export", "all actions are auditable", "nothing is permanently deleted")
- What access tiers or user roles exist, and what can each do?
- What are the data rules — who owns data, how long is it retained, what can be deleted vs. archived?
- Are there legal, compliance, or regulatory requirements? (GDPR, HIPAA, SOC2, etc.)
- What invariants must always be true for the system to be considered healthy?

**For technical.md:**

- What languages and runtimes are in use?
- What frameworks, libraries, and databases?
- What infrastructure and cloud provider?
- What is the overall architecture style? (monolith, microservices, serverless, etc.)
- What are the key patterns? (REST vs GraphQL, event-driven vs request-response, etc.)
- What are the established code conventions? (naming, file structure, module organization)
- What testing approach is expected? (unit, integration, e2e — coverage thresholds?)
- What are the technical decisions already made that should not be revisited without strong reason?
- What is the deployment pipeline? (CI/CD tool, environments: dev / staging / prod)
- How are feature flags managed?

**For design.md:**

- What design system is in use, if any? (custom, Material, Tailwind, Radix, etc.)
- What component library is in use?
- Are there design files? (Figma, Sketch — where do they live?)
- What are the core design principles? (e.g. "mobile-first", "accessibility-first", "minimal chrome")
- What accessibility standard is required? (WCAG 2.1 AA, AAA, none specified?)
- What are the typography, color, spacing, and motion rules?
- Are there brand constraints? (logo usage, tone of voice, restricted colors)
- What breakpoints / responsive behavior is expected?

**For telemetry.md:**

- What tools are in use for logging, analytics, error tracking, and monitoring? (e.g. Datadog, Sentry, Mixpanel, Amplitude, Segment, Grafana)
- What must every feature log? (e.g. all errors at ERROR level, all user actions at INFO level)
- What is the log format standard? (structured JSON, plain text, specific fields required)
- What analytics events must every feature emit? (e.g. feature_viewed, action_completed)
- What naming convention is used for analytics events? (e.g. `object_action`, `feature.action`)
- What properties are required on every analytics event? (user_id, session_id, timestamp, etc.)
- What performance SLOs exist? (e.g. p99 latency < 500ms, error rate < 0.1%)
- What alerting is required, and who gets alerted? (on-call rotation, Slack channels, PagerDuty)

**For security.md:**

- What authentication mechanism is in use? (JWT, session cookies, OAuth, SSO, etc.)
- How is authorization handled? (RBAC, ABAC, middleware, per-route checks)
- What data must be encrypted at rest? In transit?
- How are secrets and credentials managed? (env vars, Vault, AWS Secrets Manager, etc.)
- What counts as PII in this product, and how must it be handled? (masked in logs, not stored, encrypted, etc.)
- Are there any vulnerability scanning or dependency audit requirements?
- What is the policy on third-party dependencies? (approval required, license restrictions, etc.)
- Are there rate limiting or abuse prevention requirements?
- What is the incident response process for a security issue?

---

### Step 3 — Write the six documents

Write each file after the user answers. Use the templates below. For anything marked TBD, use this format inline: `> **TBD:** [the unanswered question]`

---

**`meta/product.md`**

```markdown
# Product: [Product Name]
**Last updated:** [YYYY-MM-DD]

## What it does
[One clear paragraph.]

## Users
[Who uses this. Roles if relevant.]

## Core goals
- [Goal]

## Non-goals
- [What this product explicitly does not do]

## Stage
[idea / MVP / live / scaling]
```

---

**`meta/business-rules.md`**

```markdown
# Business Rules
**Last updated:** [YYYY-MM-DD]

These rules apply across the entire product, regardless of feature. Every feature value map and every build inherits these constraints. A change to any rule here requires explicit review — it may affect every feature already built.

## Access & permissions
| Role | Can | Cannot |
|---|---|---|
| [Role] | [permissions] | [restrictions] |

## Product-wide rules
Numbered. Each rule is a single unambiguous statement.

1. [Rule]

## Data rules
1. [Rule about ownership, retention, deletion, archiving]

## Compliance & legal
1. [Rule from regulatory or legal requirement — name the regulation]

## System invariants
Things that must always be true for the system to be healthy:
1. [Invariant]
```

---

**`meta/technical.md`**

```markdown
# Technical Foundation
**Last updated:** [YYYY-MM-DD]

## Stack
| Layer | Choice | Notes |
|---|---|---|
| Language | [e.g. TypeScript] | [version, any constraints] |
| Framework | [e.g. Next.js] | |
| Database | [e.g. PostgreSQL via Prisma] | |
| Infrastructure | [e.g. Vercel + AWS S3] | |
| CI/CD | [e.g. GitHub Actions] | |

## Architecture
[Brief description of the overall architecture. Monolith vs services. Key boundaries. How data flows at a high level.]

## Key patterns
- **API style:** [REST / GraphQL / tRPC / etc.]
- **State management:** [how client state is handled]
- **Auth flow:** [how auth is wired through the stack]
- **Background jobs:** [how async work is handled, if any]

## Conventions
- **Naming:** [files, functions, variables, components]
- **File structure:** [how code is organized]
- **Module organization:** [how features/domains are divided]
- **Error handling:** [pattern used throughout]

## Testing
- **Framework:** [Jest / Vitest / pytest / etc.]
- **Required test types:** [unit / integration / e2e]
- **Coverage threshold:** [X% lines, Y% branches]
- **Test file location:** [colocated / separate __tests__ folder / etc.]

## Deployment
- **Environments:** dev / staging / prod
- **Deploy process:** [how code gets to production]
- **Feature flags:** [tool and approach]
- **Rollback:** [how to roll back a bad deploy]

## Decided — do not revisit without strong reason
1. [Decision and rationale]
```

---

**`meta/design.md`**

```markdown
# Design System
**Last updated:** [YYYY-MM-DD]

## Foundation
- **Design system:** [name / custom]
- **Component library:** [name and version]
- **Design files:** [Figma link or location, if any]
- **Accessibility standard:** [WCAG 2.1 AA / AAA / none specified]

## Principles
[2–4 core design principles that govern every UI decision. E.g. "Mobile-first", "Clarity over cleverness", "Accessibility is not optional".]

## Tokens

### Typography
| Use | Font | Size | Weight |
|---|---|---|---|
| Heading 1 | | | |
| Body | | | |
| Caption | | | |

### Colors
| Token | Value | Use |
|---|---|---|
| primary | | |
| surface | | |
| error | | |

### Spacing
[Scale in use — e.g. 4pt base grid, Tailwind spacing scale]

### Motion
[Animation principles — e.g. duration ranges, easing curves, reduced motion policy]

## Breakpoints
| Name | Min width | Behavior |
|---|---|---|
| mobile | 0 | [layout behavior] |
| tablet | 768px | |
| desktop | 1280px | |

## Component standards
Rules every component must follow:

1. [e.g. All interactive elements must have a visible focus state]
2. [e.g. All images must have alt text]
3. [e.g. All form inputs must have an associated label]

## Brand constraints
[Logo usage, restricted colors, tone of voice, anything off-limits]
```

---

**`meta/telemetry.md`**

```markdown
# Telemetry Standards
**Last updated:** [YYYY-MM-DD]

These are requirements, not suggestions. Every feature built in this product must comply with these standards. The test skill verifies coverage; the agent skill reports gaps.

## Tools
| Purpose | Tool | Notes |
|---|---|---|
| Logging | [e.g. Datadog / stdout] | |
| Error tracking | [e.g. Sentry] | |
| Analytics | [e.g. Amplitude / Segment] | |
| Performance monitoring | [e.g. Datadog APM] | |
| Alerting | [e.g. PagerDuty / Slack] | |

## Logging standards

### Required log levels
| Level | When to use |
|---|---|
| ERROR | Unhandled exceptions, failures that affect the user |
| WARN | Recoverable issues, unexpected but non-fatal states |
| INFO | Key user actions, feature entry/exit, state transitions |
| DEBUG | Detailed flow for debugging — not in production |

### Log format
[Structured JSON / plain text / etc. Required fields:]
- `timestamp` — ISO 8601
- `level` — log level
- `feature` — feature slug
- `user_id` — masked/hashed if PII rules require
- `message` — human-readable description
- [any additional required fields]

### What must always be logged
Every feature must log:
1. Feature entry (user reached this feature)
2. All errors at ERROR level with stack trace
3. All external API calls (service, endpoint, latency, status)
4. All significant state mutations (what changed, what triggered it)

## Analytics standards

### Event naming convention
[e.g. `object_action` in snake_case — `checkout_started`, `form_submitted`]

### Required properties on every event
- `user_id`
- `session_id`
- `timestamp`
- `feature` — feature slug
- [any additional required properties]

### Events every feature must emit
1. `[feature_slug]_viewed` — when the feature is first seen by the user
2. `[feature_slug]_completed` — when the user successfully completes the feature's primary action
3. `[feature_slug]_errored` — when the user encounters an error

## Performance SLOs
| Metric | Target | Measurement method |
|---|---|---|
| p99 latency | < [Xms] | [tool] |
| Error rate | < [X%] | [tool] |
| [Other] | | |

## Alerting requirements
| Condition | Severity | Alert channel | Who is paged |
|---|---|---|---|
| Error rate > [X%] | P1 | [Slack / PagerDuty] | [team] |
| p99 latency > [Xms] | P2 | | |
```

---

**`meta/security.md`**

```markdown
# Security Requirements
**Last updated:** [YYYY-MM-DD]

These are requirements, not guidelines. Every feature must comply. Any deviation requires explicit sign-off and must be documented in the feature's value map.

## Authentication
- **Mechanism:** [JWT / session / OAuth / SSO / etc.]
- **Token storage:** [where tokens live — httpOnly cookie, memory, etc.]
- **Session expiry:** [timeout rules]
- **Multi-factor:** [required / optional / not in use]

## Authorization
- **Model:** [RBAC / ABAC / custom]
- **Implementation:** [middleware / per-route / centralized policy]
- **Rule:** Every route and mutation must have an explicit authorization check. No implicit access.

## Encryption
- **In transit:** TLS [version] required on all connections. No HTTP in production.
- **At rest:** [what data is encrypted at rest, what tool/service handles it]
- **Field-level encryption:** [any fields encrypted at the application layer, e.g. payment tokens]

## PII handling
Definition of PII in this product:
- [e.g. email address, name, IP address, device ID]

Rules:
1. PII must never appear in logs in plain text — mask or hash.
2. PII must not be stored in analytics event properties.
3. [Any additional rules]

## Secrets management
- **Tool:** [env vars / AWS Secrets Manager / Vault / etc.]
- **Rule:** No secrets in source code, ever. No secrets in logs.
- **Rotation policy:** [how and how often secrets are rotated]

## Dependencies
- **Vulnerability scanning:** [tool — e.g. Dependabot, Snyk — and frequency]
- **License policy:** [allowed licenses — e.g. MIT, Apache 2.0 — and what requires review]
- **Third-party approval:** [process for adding a new dependency]

## Rate limiting & abuse prevention
- [What rate limiting is in place and at what layer]
- [Any CAPTCHA, bot detection, or fraud prevention]

## Incident response
1. [Step 1 — detection / alert]
2. [Step 2 — triage / severity classification]
3. [Step 3 — containment]
4. [Step 4 — notification — who is told, when]
5. [Step 5 — post-mortem]

## Compliance
[Certifications or regulations in scope — SOC 2, GDPR, HIPAA, etc. — and what they require of the engineering team]
```

---

### Step 4 — Create the features/ folder

Create `meta/features/` with a `.gitkeep`. This is where `valuemap` will add feature-specific folders.

### Step 5 — Confirm and explain what's next

After writing all six files:

> "The metaframework is set up at `meta/`. Six documents written:
>
> - `product.md` — what the product is and who it's for
> - `business-rules.md` — product-wide rules and compliance
> - `technical.md` — stack, architecture, conventions
> - `design.md` — design system and component standards
> - `telemetry.md` — logging, analytics, monitoring requirements
> - `security.md` — auth, encryption, PII, secrets, compliance
>
> Any TBD items are marked inline — fill them in as decisions are made. When you're ready to map a feature, run **valuemap**."

If significant TBDs remain (especially in security or business-rules), name them and suggest they be resolved before the first feature is built.
