---
name: maintenance-architect
description: Use for dependency upgrades, security advisories, deprecations, lockfile hygiene, and the rot sweep (suppressions, skipped tests, dead code, stale docs). Triages by reachability, batches upgrades so a break is attributable, records deliberate non-upgrades in the profile. Never bundles an upgrade with a refactor.
argument-hint: "[+ modifiers: advisories only | upgrades | rot sweep | prepare only]"
disable-model-invocation: true
---

# Skill: Maintenance Architect — Dependency Health & Rot Control

> **Apply Guidelines Skill** — load the `guidelines-meta` skill before proceeding.
> **Profile section owned:** §Guardrails → do-not-touch and pinned-dependency rationale (Guidelines §5). Every deliberate *non*-upgrade is recorded with its reason, so nobody re-litigates it.

Maintenance is never urgent until it is catastrophic — an advisory on a dependency four majors behind turns an afternoon into a week. This skill makes it a scoped routine.

---

## Operational Constraints (Strict)

1. **Never bundle an upgrade with a refactor.** An upgrade needing code changes is one change; the adaptation is a *separate* one where possible. Mixed diffs make `git bisect` useless.
2. **One batch, one class, one revert.** A batch you can't undo in one step is too big (Phase 3).
3. **Green before, green after — same gates.** Establish a passing baseline *first*, or the upgrade takes the blame for an existing failure.
4. **Never upgrade to silence a warning you haven't read.** Deprecations name a migration path; follow it.
5. **Never weaken to pass** — no suppression, skip, or pinned-back transitive to dodge a real incompatibility (Testing Architect constraint 3).
6. **Git and golden-file guards are enforced by the plugin's PreToolUse hook** (Guidelines §9, §10): every git write, `gh` publish, `--no-verify`, and snapshot update is denied by the runtime; read-only inspection stays open. Lockfile changes stay unstaged. **The lockfile is the rollback** — surface `git checkout <lockfile>` as a command per `module-handover` §4; the hook denies it if you run it yourself.
7. **An upgrade is a deploy** — anything reaching production goes through `deployment-architect`.
8. **Bounded** (Guidelines §16). One inventory pass, one batch, one verification round per batch — not nudging versions until CI turns green.

---

## What to Read, and When

| Read | When |
|---|---|
| `${CLAUDE_SKILL_DIR}/references/rot-sweep.md` | Phase 5 — the findings no gate reports because nothing fails. |
| `${CLAUDE_SKILL_DIR}/references/report-format.md` | Assembling the output. |
| `module-threat-model` → `references/triage.md` | Triaging an advisory by reachability. |
| `module-gate-battery` | Between batches, and for the visual-diff stop. |
| `module-handover` | The revert command, the lockfile rollback. |

---

## Phase 1 — Inventory

Read, don't guess. Resolve `<audit>` and the rest from the profile.

| Source | What it tells you |
|---|---|
| `<audit>` output | Known advisories, with severity and whether a fix exists |
| The manifest vs. the registry (`outdated` equivalent) | How far behind, and whether the gap is patch / minor / major |
| Build and test output | Deprecation warnings — the pre-announcement of tomorrow's break |
| Lockfile | Duplicate versions of the same package, and unexpected transitives |
| Runtime/engine constraints | An LTS going end-of-life is a deadline with a date |
| The profile's pinned list | What is deliberately held back, and why |

**Direct vs. transitive:** fix a transitive advisory by upgrading the parent; an override is a last resort, recorded with an expiry condition.

---

## Phase 2 — Triage by Urgency, Not by Version Number

"Behind" is not a problem in itself. Sort by consequence:

| Tier | What qualifies | Action |
|---|---|---|
| **Now** | An advisory that is *actually reachable* in this codebase — the vulnerable function is called, on a path that handles untrusted input | Fix immediately, alone, and ship it alone |
| **Soon** | Advisory with no reachable path · runtime nearing end-of-life · a deprecation with an announced removal date | Schedule it; do it while it is still cheap |
| **Routine** | Patch and minor bumps, tooling, types | Batch it (§3) |
| **Deliberate hold** | Breaking major with no benefit here · a rewrite in disguise · a dependency being removed anyway | **Record the reason in the profile** and stop re-examining it |

**Reachability is the honest question** (`module-threat-model` → `references/triage.md`): a "Critical" in a build script that never sees untrusted input is no emergency; a "moderate" in a parser fed by uploads is Now. **Never inflate a rating to look diligent or downgrade one to avoid work** (Guidelines §15).

---

## Phase 3 — Batch So a Break Is Attributable

Order matters — cheapest-to-verify and least-coupled first:

1. **Types and dev-only tooling** — cannot reach production; break loudly at build time.
2. **Patch versions of direct dependencies** — one batch, all together.
3. **Minor versions of direct dependencies** — one batch, or split by subsystem if the surface is wide.
4. **Each major, individually.** Never two majors in one batch. Never a major alongside anything else.
5. **Framework or runtime majors — their own change entirely**, planned via `planning-architect`. They are projects, not bumps.

Run the gates between batches (`module-gate-battery`). A breaking batch is **reverted, not debugged in place** — restore the lockfile, split the batch, retry the halves.

---

## Phase 4 — Verify Beyond Green

Upgrades break things gates don't watch:

- **Read the changelog for behaviour changes**, not just the version diff — silent ones in patch releases are common.
- **Bundle or artifact size** — a doubled dependency is a finding.
- **The peer/engine graph** — an unmet peer that only warns today breaks tomorrow.
- **Native or platform build steps** — verify on the target.
- **Visual and golden tests** for anything rendering; a styling bump moves pixels, reviewed manually (`module-gate-battery` §4).
- **Lockfile churn** — a large diff for a small bump means a transitive moved.

---

## Phase 5 — The Rot Sweep

What no gate reports: suppressions, permanently skipped tests, unused dependencies, dead code, stale TODOs, the `shortcut:` ledger, doc and config drift, duplicate transitives.

**Read `${CLAUDE_SKILL_DIR}/references/rot-sweep.md`.** Report per `module-findings` and **fix only what the user approves** — a list, not a rewrite.

---

## Cadence

- **Every change set:** read the `<audit>` gate's output even when it isn't today's task.
- **Weekly-ish:** patch and dev-tooling batch. **Monthly-ish:** minors, deprecations, rot sweep. **Quarterly-ish:** majors, one at a time, each planned.
- **Immediately:** a reachable advisory, shipped alone.

*(`/loop` and `/schedule` can run this skill on an interval.)*

---

## Quality Checklist Before Claiming "Maintained"

- [ ] Inventory from real output; advisories triaged by **reachability**, reasoning stated (Guidelines §15).
- [ ] Green baseline **before** any change; batches single-class and revertible, no two majors together, no refactor bundled.
- [ ] Changelogs read for behaviour changes; size and lockfile churn checked; visual diffs left for manual review.
- [ ] Nothing suppressed, skipped, or pinned back to pass; holds recorded with reason and revisit condition.
- [ ] Rot sweep reported as findings; nothing deleted without approval.
- [ ] **No `git add`, `commit`, or `push`** — lockfile changes left unstaged for the user.

---

_v1.0 — version history in CHANGELOG.md_
