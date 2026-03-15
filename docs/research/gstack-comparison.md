# gstack vs Draft: Comparison & Adaptation Opportunities

**Date**: 2026-03-15
**Source**: https://github.com/garrytan/gstack
**Author**: Garry Tan (Y Combinator President & CEO)

## Overview

gstack is a collection of 8 specialized workflow skills for Claude Code that transforms it into a team of specialists with different "cognitive gears." Created by Garry Tan, it focuses on explicit mode-switching: planning is not review, review is not shipping.

Draft is a Context-Driven Development plugin providing 17 slash commands for structured software development through specifications and plans before implementation.

## Philosophical Difference

| Aspect | Draft | gstack |
|--------|-------|--------|
| **Core metaphor** | Context-Driven Development — build specs/plans first, then implement | Cognitive Gears — different thinking modes for different phases |
| **Structure** | Project-scoped `draft/` directory with rich context files | Global install (`~/.claude/skills/gstack/`) + runtime `.gstack/` |
| **Focus** | Full lifecycle: spec → plan → implement → review | Workflow phases: plan → review → ship → QA → retro |
| **Context model** | Deep — generates architecture.md, .ai-context.md, tech-stack.md | Lightweight — reads existing codebase, git history, diffs |
| **Tracks** | Yes — parallel work streams with specs, plans, metadata | No — works on current branch/PR |
| **Target audience** | Teams doing structured development | Startups shipping fast with founder taste |

## gstack's 8 Skills

### 1. `/plan-ceo-review` — Founder Mode
- Rethinks from first principles; asks "what's the 10-star version?"
- Three scope modes: EXPAND (dream big), HOLD (bulletproof execution), REDUCE (minimum viable)
- 10-section review with mandatory diagrams, error registries, failure mode tables
- "Permission to restart" — can suggest scrapping the approach entirely

### 2. `/plan-eng-review` — Engineering Manager Mode
- Locks in architecture, data flows, state transitions, failure modes, edge cases
- Same scope challenge (EXPAND/HOLD/REDUCE) but engineering-focused
- Enforces "one issue = one question" — never batches decisions

### 3. `/review` — Paranoid Staff Engineer Mode
- Finds bugs that pass CI but break production
- N+1 queries, race conditions, trust boundary violations, stale reads
- Greptile integration: auto-triages automated PR review comments
- Read-only by default — no commits without explicit user approval

### 4. `/ship` — Release Engineer Mode
- **Non-interactive**: merge main → run tests → review → version bump → changelog → push → create PR
- "The user said `/ship` which means DO IT"
- Auto-decides MICRO/PATCH bumps; asks for MINOR/MAJOR
- Auto-generates CHANGELOG from commits
- TODOS.md maintenance

### 5. `/browse` — QA Engineer Mode (Browser)
- Persistent headless Chromium daemon (~100ms per command after startup)
- Cookie import from real browsers (Chrome, Arc, Brave, Edge)
- Playwright-based element refs via accessibility tree
- Annotated screenshots, console error monitoring

### 6. `/qa` — QA Lead Mode
- 4 modes: diff-aware, full exploration, quick smoke (30s), regression
- Auto-identifies affected pages from `git diff main`
- Health scoring with weighted categories (Console 15%, Functional 20%, Accessibility 15%, etc.)
- Screenshot evidence for every issue — "repro is everything"
- Reports saved to `.gstack/qa-reports/`

### 7. `/setup-browser-cookies` — Session Manager
- Imports cookies from real browsers into headless sessions
- macOS Keychain decryption
- Enables testing authenticated pages without manual login

### 8. `/retro` — Engineering Manager Mode (Retrospective)
- Analyzes commit history, work patterns, shipping velocity
- Per-person feedback with specific praise and growth opportunities
- Temporal patterns: peak hours, deep work sessions, shipping streaks
- JSON snapshots in `.gstack/retros/` for trend tracking

## What gstack Has That Draft Doesn't

| Capability | gstack | Draft |
|-----------|--------|-------|
| Shipping automation | `/ship` — merge, test, bump, changelog, PR | None |
| Browser testing | `/browse` — persistent Chromium daemon | None |
| Diff-aware QA | `/qa` — 4 modes with health scoring | None |
| Team retrospectives | `/retro` — commit analysis, per-person metrics | None |
| Dual planning modes | CEO (product) vs Eng Manager (technical) | Engineering-focused only |
| Scope mode selection | EXPAND / HOLD / REDUCE at start of review | No explicit scope modes |
| Greptile integration | Auto-triage automated PR review comments | None |
| Failure modes registry | codepath → failure → test → visibility table | None |
| Shadow path tracing | nil/empty/error paths for every data flow | None |
| Mandatory diagrams | ASCII diagrams enforced; stale diagram audit | Generated in architecture.md |
| Conductor support | 10+ parallel Claude sessions with isolation | Not designed for parallel agents |

## What Draft Has That gstack Doesn't

| Capability | Draft | gstack |
|-----------|-------|--------|
| Deep context generation | architecture.md, .ai-context.md | None |
| Specification-driven development | Formal specs before implementation | None |
| Track system | Parallel work streams with status | None |
| Feature decomposition | `/decompose` — break into sub-tracks | None |
| Systematic bug hunting | `/bughunt` with root cause analysis | None |
| Convention learning | `/learn` — auto-capture guardrails | None |
| Architecture Decision Records | `/adr` — formal ADR generation | None |
| Test coverage analysis | `/coverage` | None |
| Multi-tool integration | Copilot, Gemini builds | None |
| Guardrails system | Hard constraints + learned patterns | None |
| Product/tech-stack docs | product.md, tech-stack.md | None |
| Project-level validation | validation-report.md | None |

## Adaptation Opportunities

### High Value — Should Adapt

#### 1. `/draft:ship` — Automated Shipping Workflow
gstack's `/ship` is fully non-interactive: merge main, run tests, version bump, changelog, push, create PR. Draft has no shipping automation — users do this manually after `/draft:implement`. Adding `/draft:ship` completes the lifecycle.

**Key design decisions to borrow:**
- Non-interactive by default ("the user said ship — do it")
- Auto-decide MICRO/PATCH; ask for MINOR/MAJOR
- Auto-generate CHANGELOG from commits
- Include review findings and test results in PR body
- TODOS.md maintenance

#### 2. Scope Mode Selection in Planning
gstack's CEO review starts with a nuclear scope challenge: EXPAND / HOLD / REDUCE. This forces explicit mode commitment before diving into details.

**How to adapt:**
- Add scope challenge step to `/draft:new-track`
- "What's the 10-star version?" alongside "What's the minimum viable change?"
- Product thinking (user empathy, delight) separate from engineering rigor
- Mode-committed execution: once chosen, no mode-mixing

#### 3. `/draft:retro` — Sprint/Team Retrospectives
gstack's `/retro` analyzes commit history, work patterns, and shipping velocity with per-person feedback. Fits naturally into Draft's project-level context.

**How to adapt:**
- Store retro snapshots in `draft/retros/` as JSON
- Track: commits, LOC, test ratio, PR sizes, focus score
- Per-person praise and growth opportunities
- Week-over-week trend comparison
- Temporal patterns: peak hours, deep work, shipping streaks

#### 4. Diff-Aware Scoping in Reviews
gstack's review and QA commands auto-scope to changed code via `git diff main`. Draft could auto-scope `/draft:review` to the current track's changes.

**How to adapt:**
- `/draft:review` auto-detects current track and scopes to its changes
- Greptile-style automated comment triage for PRs

### Medium Value — Consider Adapting

#### 5. Health Scoring for Reviews
Weighted category scores (security 20%, performance 15%, testing 15%, etc.) giving quantitative signal alongside qualitative findings. Could enrich `validation-report.md`.

#### 6. Failure Modes Registry
Require: codepath → failure mode → test → visibility table. Flag CRITICAL GAPs where unrescued, untested, or silent. Could integrate into spec or plan validation.

#### 7. Shadow Path Tracing
Trace nil/empty/error paths for every data flow. Edge case mapping: double-click, navigate-away, stale state, back button. Systematic approach for `/draft:deep-review`.

#### 8. Mandatory Diagram Enforcement
gstack enforces ASCII diagrams for every non-trivial flow and audits stale diagrams when files are touched. Draft could strengthen this in architecture.md generation and reviews.

### Lower Value / Doesn't Fit Draft's Model

#### 9. `/browse` and `/qa` — Browser-Based Testing
Heavy infrastructure (Chromium daemon, Playwright, Bun). Very web-app specific; Draft is framework-agnostic. Better as a separate optional plugin.

#### 10. Cookie Import
Too niche and security-sensitive for a general-purpose development plugin.

## Key Design Patterns Worth Adopting

1. **Non-interactive shipping**: When user says `/ship`, just do it. Don't ask at every step.
2. **One issue = one question**: Never batch multiple issues into one AskUserQuestion. Forces clear decisions.
3. **Mode-committed execution**: Pick a mode (expand/hold/reduce), then commit fully. No mode-mixing.
4. **Persistence for trends**: Save structured JSON snapshots so metrics can be compared over time.
5. **Diff-awareness**: Commands should auto-scope to what actually changed rather than analyzing everything.
6. **Cognitive gear metaphor**: Explicitly name the "mode" or "role" being adopted — it primes better behavior.

## Summary

gstack and Draft are complementary more than competitive. Draft excels at **structured context and specification** (what to build and why), while gstack excels at **workflow automation and verification** (shipping, QA, retrospectives). The highest-value adaptations are `/draft:ship`, scope mode selection, `/draft:retro`, and diff-aware reviews — all of which fill gaps in Draft's current lifecycle without conflicting with its context-driven methodology.
