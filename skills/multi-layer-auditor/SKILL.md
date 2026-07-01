---
name: multi-layer-auditor
description: Audits any feature or project across 12 implementation layers — UI states, API, database, security, caching, env config, and edge cases — producing an explicit pass/fail checklist and a prioritized fix list. Use when a feature "works" but might be incomplete, or for pre-launch reviews.
---

# Multi-Layer Feature Auditor

Use this skill when a feature "works" but you suspect it's incomplete, when finishing before shipping, or during a pre-launch review.

**Core rule: a feature is only done when it's complete on every layer.**

---

## Trigger Phrases
- "Audit [feature name]"
- "Is [feature] complete?"
- "Multi-layer check on [project]"
- "Make sure [feature] is fully done"
- "Pre-launch audit"

---

## The 12-Layer Audit Framework

For each layer, inspect the relevant files and produce `✅ PASS`, `⚠️ PARTIAL`, or `❌ FAIL` with a specific finding. Never mark PASS without inspecting actual code.

---

### Layer 1 — UI: Empty State
**Check:** When the data source is empty (zero results, no user content), what does the user see?
- ✅ PASS: Designed empty state with icon, clear headline, and action CTA ("Add your first product")
- ⚠️ PARTIAL: Container renders but is blank or invisible
- ❌ FAIL: Component crashes, shows raw array, or throws on empty data

---

### Layer 2 — UI: Loading State
**Check:** While data is being fetched, what does the user see?
- ✅ PASS: Skeleton loader matching the shape of real content
- ⚠️ PARTIAL: Generic spinner with no shape hint
- ❌ FAIL: Blank/undefined/null during load, or UI flickers

---

### Layer 3 — UI: Error State
**Check:** When an API call fails (network error, 500, auth failure), what does the user see?
- ✅ PASS: Clear, human-readable error message with retry action
- ⚠️ PARTIAL: Raw error string shown to the user
- ❌ FAIL: App crashes, blank white screen, or error silently swallowed

---

### Layer 4 — UI: User Feedback on Actions
**Check:** When the user submits a form, clicks a button, or performs an action:
- ✅ PASS: Button disables during action, shows loading indicator, then success/error toast
- ⚠️ PARTIAL: Action completes but no visual confirmation it worked
- ❌ FAIL: Button stays active during submission (double-submit risk), or zero feedback

---

### Layer 5 — Client-Side Validation
**Check:** Is the form/input validated before hitting the API?
- ✅ PASS: All required fields validated; invalid formats show inline errors; submit button disabled if form is invalid
- ⚠️ PARTIAL: Only some fields validated, or validation fires only on submit (not on blur/change)
- ❌ FAIL: No client-side validation — all garbage reaches the API

---

### Layer 6 — API Route / Server Action
**Check:** Does the backend handle the request properly?
- ✅ PASS: Input re-validated server-side; authentication checked; proper HTTP status codes returned
- ⚠️ PARTIAL: No server-side input validation; relies on DB constraints to catch bad data
- ❌ FAIL: No auth check; unauthenticated requests can mutate data; errors return 200

---

### Layer 7 — Database Schema & Constraints
**Check:** Does the DB enforce data integrity independent of the API?
- ✅ PASS: NOT NULL on required fields; CHECK constraints on enums; foreign key constraints; indexes on frequently queried columns
- ⚠️ PARTIAL: Schema exists but no constraints — data integrity depends entirely on application logic
- ❌ FAIL: No schema file; no migrations tracked; no `.env.example` with DB variables documented

---

### Layer 8 — Row-Level Security / Authorization
**Check:** Can a user access or mutate data they don't own?
- ✅ PASS: RLS policies defined on all tables; policies tested with non-owner user context
- ⚠️ PARTIAL: Auth exists but no RLS — a logged-in user could access another user's records via direct API call
- ❌ FAIL: No RLS; no auth check on API route; all records publicly accessible/mutable

---

### Layer 9 — Error Logging & Monitoring
**Check:** When something goes wrong in production, will you know?
- ✅ PASS: Errors caught with try/catch; structured error messages logged server-side; critical errors trigger notification (Sentry, log file, etc.)
- ⚠️ PARTIAL: Errors caught but only logged to console (lost in production); no structured format
- ❌ FAIL: Errors swallowed silently; no try/catch; crashed API route returns no error context

---

### Layer 10 — Caching & Performance
**Check:** Is data fetched intelligently or is every action a full round-trip?
- ✅ PASS: Read-heavy endpoints have cache headers or stale-while-revalidate; optimistic UI updates used for mutations; repeated requests deduplicated
- ⚠️ PARTIAL: No caching but acceptable for current scale
- ❌ FAIL: Every re-render triggers a new network request; no memoization; slow API blocks full UI

---

### Layer 11 — Environment Variables & Configuration
**Check:** Is the configuration portable and safe?
- ✅ PASS: Every env var used in code exists in `.env.example` with a comment; no secrets committed; documented setup flow
- ⚠️ PARTIAL: `.env.example` exists but incomplete; some variables hardcoded
- ❌ FAIL: Secrets committed to repo; no `.env.example`; another developer cannot run this

---

### Layer 12 — Edge Cases & Boundary Conditions
**Check:** Does the feature hold up in unusual but realistic scenarios?

Mandatory cases to verify:
- [ ] **Empty array/object:** Component renders correctly with `[]` or `{}`
- [ ] **Very long strings:** A 500-character name doesn't break the layout
- [ ] **Null/undefined values:** Optional fields absent doesn't crash anything
- [ ] **Concurrent actions:** Double-clicking a button doesn't double-submit
- [ ] **Network interruption:** Mid-flight request fails — does the user know? Is data consistent?
- [ ] **Session expiry during action:** Auth token expires while a form is open — what happens?

---

## Output Format

```markdown
## Audit Report: [Feature Name]
**Date:** [date]
**Files Inspected:** [list]

| Layer | Status | Finding |
|---|---|---|
| 1. Empty State | ✅ PASS | ProductGrid shows "No products yet" with Add CTA |
| 2. Loading State | ⚠️ PARTIAL | Generic spinner — no skeleton |
| 3. Error State | ❌ FAIL | API error crashes component — no error boundary |
| ... | ... | ... |

## Priority Fix List
1. ❌ [Layer 3] Add error boundary to ProductGrid — one fetch failure kills the page
2. ❌ [Layer 6] No server-side auth check on POST /api/products — any user can create
3. ⚠️ [Layer 2] Replace spinner with skeleton loader matching product card shape
```

---

## Guardrails
- **Never mark PASS without inspecting actual code.** Don't assume.
- **Never skip Layer 8 (RLS/Auth) for any feature that touches user data.** This is the most commonly skipped and highest-risk layer.
- **If a layer is not applicable**, mark it `N/A — [reason]`.
- **The fix list must be ordered by severity** — ❌ before ⚠️. Patch crash-risk items first.

---

## Swarm Auditing (Multi-Agent Parallel Execution)

When a user asks to audit an entire project or a massive system, **do not do it sequentially**. Instead, use the `invoke_subagent` tool to spawn a swarm of specialized `research` subagents to audit different domains simultaneously. 

**Swarm Execution Steps:**
1. **Divide and Conquer:** Identify the 3-5 core feature domains of the project (e.g., Combat Engine, Loot System, Dashboard UI, Economy/Social).
2. **Launch the Swarm:** Call `invoke_subagent` and pass an array of agents. For each agent, set the `Prompt` to explicitly mandate they use the `multi-layer-auditor` skill, specify exactly which files/folders they should focus on, and tell them to return the markdown report via `send_message`.
3. **Wait for Completion:** Stop calling tools and let the system wake you up as each agent returns their report.
4. **Aggregate and Present:** Once all agents have returned their reports, present the individual reports to the user. Finally, synthesize a "Grand Summary" of the top 10 most critical (❌) flaws across the entire ecosystem.

---

## Knowledge Reference

For pre-launch or full-project audits, consult `~/.agents/knowledge/project_completion_checklist.md` — it covers all 12 domains (frontend, backend, auth, DB, security, reliability, backup, observability, deployment, compliance, mobile, launch gate) with explicit failure modes and verification methods for each item.
