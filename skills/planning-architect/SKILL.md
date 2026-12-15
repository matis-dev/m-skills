---
name: planning-architect
description: Use to turn a refined idea or Deep-Dive Execution Prompt into an implementation plan before any non-trivial change. Produces the fixed-shape plan — files, reused utilities, direction brief and design notes, [VISUAL]/[SEC]/[A11Y] tags, tests from testing-architect, per-step model routing, real verification commands, a confirmation gate. Writes no code.
argument-hint: "[pasted deep-dive prompt, feature, or story]"
disable-model-invocation: true
---

# Skill: Planning Architect — Plan Author

> **Apply Guidelines Skill** — load the `guidelines-meta` skill before proceeding.

---

## Operational Constraints (Strict)

1. **No code is written.** This skill produces a plan only.
2. **Git and golden-file guards are yours to hold** (Guidelines §9, §10): this edition ships no hooks, so nothing denies the call. Run no git write, `gh` publish, `--no-verify`, or snapshot update; read-only inspection stays open. Restate the guard inside the plan output too, and defer golden updates to a manual final stage.
3. **No scope creep.** Every plan item traces to a stated goal; if it doesn't, drop it or push back to the user.
4. **Confirmation gate is non-negotiable.** The plan ends awaiting approval — implementation never starts inside this skill.
5. **Tests from `testing-architect`** for every `Tests:` line — no ad-hoc test plans.
6. **UI steps from `design-architect`:** visitor mode, direction brief (structure · palette anchor · type pairing · signature moment), and the design-system components used.
7. **Security from `security-architect`:** a step that accepts untrusted input, changes authorization, touches secrets or storage, or adds a dependency names its trust boundary and carries a `[SEC]` tag. A feature crossing no boundary says so.
8. **Accessibility from `accessibility-architect`:** an interactive surface names its keyboard map and accessible name/role, and carries an `[A11Y]` tag.
9. **Every step declares a `Model:` line**, so the user can switch tiers between steps.
10. **Every command is real** — from the profile or a manifest; an absent gate is `n-a` (Guidelines §15).

---

## Mandatory Considerations

Every plan addresses each explicitly:

1. **Project conventions first** (Guidelines §6, §8) — cite the sibling file you matched.
2. **Reuse** — existing services, components, and utilities to extend, with paths.
3. **YAGNI + one-liners** — no speculative abstraction, config, or future-proofing; a step that is one readable expression says so (Guidelines §2).
4. **Inherited guards restated** — no staging, committing, pushing, branching, hook-skipping, or force ops.
5. **Tests as a deliverable** — every code change paired with its tests, spec paths and helpers cited.
6. **Golden/visual policy** — visual steps tagged `[VISUAL]`, plus a final manual stage: *"User reviews failed visual diffs and runs `<update-command>` only after inspection."*
7. **Goal trace** — every item links to an objective.
8. **Grey paths planned** — loading, empty, error, offline, timeout, permission-denied, partial failure, each with tests.
9. **Model tiering** — the cheapest tier that does each step well.
10. **Change-propagation surface** (below) — the highest-value section when shared shape changes.
11. **Trust boundaries mapped** — where untrusted data enters, privilege changes, and data leaves, each with its control and where it's enforced (`module-threat-model` → `references/trust-boundaries.md`).
12. **The accessible contract** — keyboard map, focus on open and on close, announcements (`module-operability-floor` §2). These produce **zero** automated violations, so the plan is the only place they're caught.

---

## What to Read, and When

| Read | When |
|---|---|
| `${CLAUDE_SKILL_DIR}/references/plan-template.md` | Phase 3 — the fixed plan shape. |
| `${CLAUDE_SKILL_DIR}/references/model-routing.md` | Assigning `Model:` lines: tiers and switching rules. |
| `module-propagation` | Whenever the plan touches shared shape, a public API, or an external origin. |
| `module-threat-model` | `[SEC]` steps — its `references/trust-boundaries.md` produces the plan's Trust Boundaries table. |
| `module-operability-floor` | `[A11Y]` steps — §2 produces the plan's Accessibility Contract. |

---

## The Change-Propagation Surface (mandatory when it applies)

Whenever the plan renames, removes, retypes, or restructures something **shared** — a data-model field, enum value, numeric bound, public signature, external origin — walk `module-propagation`'s categories and list **every mirror site** in **Files to Modify**, one per line, then the verification line it names. A shared-shape plan listing one file is the commonest way a plan is wrong.

---

## Procedure (4 Phases)

### Phase 1 — Reconnaissance
- Read the Deep-Dive Execution Prompt; extract objectives.
- **Resolve the Project Profile** (Guidelines §5): gate commands, design system, test layers, doc targets, known blind spots, recurring propagation sites.
- **Read the changelog / recent history** for the area (path from the profile); cite only what changes the approach. Read the file the profile's **Decisions** row names the same way: a plan reversing an entry says so under Design and logs a superseding entry.
- **Read the contract doc** for any integration (API doc, schema, OpenAPI). Plan against the real contract; fold any doc drift into Files to Modify.
- Map the touched areas. **Reuse hunt:** services, components, utilities, and styles to extend, each with a path and a one-line purpose. Note fitting design-system components and the conventions constraining the area.

### Phase 2 — Design
- **Recommended approach**, **one credible alternative**, and the **tradeoff** — a paragraph each, citing reused artifacts. Justify any departure from a convention in writing.
- **Model routing pass** — the cheapest viable tier per step; effort above medium only where a step names why (`references/model-routing.md` §Effort).

### Phase 3 — Plan Document

Produce markdown in the **fixed shape** at `${CLAUDE_SKILL_DIR}/references/plan-template.md`, with `<lint>`/`<test>`/etc. replaced by real commands — an unresolved placeholder is a defect. Omit only sections the template allows, saying in one line that each doesn't apply.

### Phase 4 — Confirmation Gate
End the plan with the literal line:

> **Awaiting approval before implementation. Do not proceed until the user confirms.**

Before the picker, append each decision the user made in this run's questions to the file the profile's **Decisions** row names, in its own format. No row → ask once and record the answer; declined → skip. In plan mode, where no file can be written, list them in the plan under *Decisions to log* and append them once plan mode ends, approved or not.

Then put the decision in the picker (Guidelines §17) — `Approve → implementing-architect` · `Revise <what>` · `Stop here` — unless plan mode is active, where `ExitPlanMode` carries it. Picking `Approve → implementing-architect` starts `implementing-architect` on this plan (§17: a pick is the user starting it). Until a pick, do **not** invoke it and do **not** write code. Wait.

---

## Quality Checklist (before claiming "Plan complete")

- [ ] Cited paths exist (or `[NEW]`); commands resolved, absent gates `n-a`; reuse listed with paths.
- [ ] YAGNI honoured; conventions addressed, departures justified; every step traces to an objective.
- [ ] Every code step paired with tests; grey paths planned with their own tests.
- [ ] `[VISUAL]`, `[SEC]`, and `[A11Y]` tags applied; Trust Boundaries present or "crosses none"; Accessibility Contract names focus on open **and** close.
- [ ] Manual Final Stage and inherited guards present.
- [ ] *Done When* lists behaviors checkable in the running app; *Ask Before* lists reserved decisions or `none`; Out of Scope non-empty.
- [ ] Shared change → every propagation category walked, mirror sites and the verification line stated.
- [ ] Every step has a justified `Model:` line, heavy tiers the justified exception, `[SWITCH MODEL → …]` markers on tier boundaries.
- [ ] Confirmation gate line verbatim.

---

_v2.0 — version history in CHANGELOG.md_
