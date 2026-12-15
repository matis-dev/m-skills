---
name: code-review-architect
description: Use to review a working tree, branch, or PR before staging. Runs the gates, a threat model by sink, the propagation audit, and a ≥80 confidence gate on findings; ends in one 0–100 score with a banded verdict. Every finding carries path and line and names the skill that owns its fix. Writes no code.
argument-hint: "[branch, PR#, or empty for working tree] [+ modifiers: skip gates]"
disable-model-invocation: true
---

# Skill: Code Review Architect — Quality, Security & Craft Review

> **Apply Guidelines Skill** — load the `guidelines-meta` skill before proceeding.
> **Remediation is elsewhere.** This skill writes no code. Security findings are fixed by `security-architect`, accessibility barriers by `accessibility-architect`, test gaps by `testing-architect` — name the owner on each finding.

---

## Operational Constraints (Strict)

1. **Read-only.** Writes no production code. May read freely and run gates; every fix is the user's call.
2. **Git and golden-file guards are yours to hold** (Guidelines §9, §10): this edition ships no hooks, so nothing denies the call. Run no git write, `gh` publish, `--no-verify`, or snapshot update; read-only inspection stays open. Restate the guard inside the review output.
3. **No scope creep in findings.** Comment only on the change set unless an issue *outside* the diff is directly load-bearing for it. If you stray, label it `[OUT-OF-DIFF]` and justify in one line. A security read of the whole codebase is `/m-skills:security-audit`, not this review.
4. **Findings follow `module-findings`** — citation, the ≥ 80 confidence gate and its verify pass, the false-positive list, the "worth a second look" bucket, severity bands, verdict rules. Load it before the first finding.
5. **Tests evaluated via Testing Architect**; **UI evaluated via Design Architect.** Don't invent ad-hoc critique in either domain.
6. **No finding without a location and an owner.** Every one carries `path/to/file:42` and names the skill that writes its fix, since this one writes none.
7. **Every number is real** (Guidelines §15). Coverage percentages, advisory counts, and line references come from output you actually saw.
8. **Bounded** (Guidelines §16). One gate batch, one diff pass, one synthesis. Don't re-read the diff hunting for a fifth Medium.

---

## Mandatory Considerations

Address each dimension explicitly; silence on one is a finding ("not assessed because…").

1. **Maintainability** — naming, dead code, duplication vs. reuse, abstraction level, comments (Guidelines §13), typing, the project's idiom.
2. **Performance** — hot-path cost, N+1, bundle/binary impact, lazy boundaries, leaks, list keys, asset weight, re-computation, caching correctness.
3. **Security** — the threat model in Phase 4, anchored to OWASP Top 10:2025 via the `security-architect` skill §1.
4. **Correctness & Tests** — does the change do what it claims? Tests paired with code (Guidelines §11)? Coverage on new branches? Green-but-lying traps (`module-gate-battery` §3)?
5. **Design craft & accessibility** — for UI-visible diffs, `module-craft-floor` and the `design-architect` refuse list, plus `module-operability-floor`. A UI-visible diff with no direction brief or stamp, or whose brief fails the generic test ("could this serve a competitor unchanged?"), is a Design Craft finding.
6. **Project conventions** — the committed design system, architecture topology, and idioms from the profile, and the entries in the file the profile's **Decisions** row names.
7. **Inherited guards** — the change set itself contains no committed git/CI bypasses, no auto-update of golden files, no `--no-verify` traces in scripts.
8. **Goal trace, both directions** — every change line traces to a stated objective (drive-bys flagged), every acceptance criterion traces to the diff (missing work flagged). Well-built code that builds the wrong thing fails only here.
9. **One unified verdict** — a single 0–100 score.

---

## What to Read, and When

| Read | When |
|---|---|
| `module-gate-battery` | Phase 2 — the gate order, the one-batch rule, the result table. |
| `module-propagation` | Phase 3 — when shape, an API, or an origin changed. |
| `module-threat-model` | Phase 4 — the whole security pass. |
| `module-craft-floor` + `module-operability-floor` | Phase 3, UI-visible diffs only. |
| `module-findings` | Before writing a single finding. Confidence gate, severities, bands. |
| `${CLAUDE_SKILL_DIR}/references/output-format.md` | Assembling the review. |

---

## Procedure (5 Phases)

### Phase 1 — Scope & Intake
- Identify the change set (working tree, branch vs. base, or a PR); run `git status`, `git diff <base>...HEAD`, `git log <base>..HEAD --oneline` in parallel.
- Read the full diff, grouped by area. Record the **stated intent** from commits and the PR description — it anchors Phase 5.
- Find the plan or slice it implements (this conversation, linked from the PR or commits, or a path the user passed) and list its **acceptance criteria**. None → the requirement trace reads `n-a — no plan or acceptance criteria`.

### Phase 2 — Static Gates
Per `module-gate-battery` — order, one batch, result table; never auto-update a visual baseline. A failing gate is quoted verbatim under Correctness/Tests, at least **High**.

### Phase 3 — Quality Pass (Maintainability + Performance + Craft)

Walk the diff file by file against `${CLAUDE_SKILL_DIR}/references/quality-pass.md`.

### Phase 4 — Security Pass

Run `module-threat-model`'s `references/review-sweep.md` over the diff: yes/no/n-a per item, any "yes" a finding, clean groups noted clean. Cite an **OWASP Top 10:2025** category only when certain; otherwise describe the weakness (Guidelines §15).

**Plan carried `[SEC]` tags? Start there:** verify each named boundary got its control where the plan said. A named boundary the diff doesn't implement is a finding.

> Each finding states reachability — the path from attacker-controlled input to the sink, or that none was established. The fix belongs to `security-architect` (`remediate`). Bands: `module-findings` §3.

### Phase 5 — Synthesis
- Trace every diff hunk to a stated goal. Drive-bys → Maintainability finding.
- Trace every acceptance criterion to the diff: **landed** (cite the `path:line` that lands it), **partial**, or **missing**. A partial or missing criterion is a Correctness & Tests finding at **High**, quoting the criterion.
- Collect Testing Architect and Design Architect findings.
- Collapse everything into the unified scale.

---

## Scoring (One Merged Scale)

| Dimension | Max | What it measures |
|---|---|---|
| Maintainability | 25 | Readability, reuse, abstraction level, conventions, comment hygiene, dead code, propagation completeness |
| Performance | 15 | Hot-path cost, leaks, N+1, bundle/asset weight, rendering hygiene |
| Security | 30 | The Phase 4 threat model, anchored to OWASP Top 10:2025 |
| Correctness & Tests | 20 | Gates pass, coverage on new code, paired tests, green-but-lying traps, acceptance criteria landed |
| Design Craft | 10 | `module-craft-floor`, the refuse list, and `module-operability-floor` on UI-visible changes (**re-weight to Maintainability when the diff has no UI**) |
| **Total** | **100** | |

### Severity, deductions, and bands

In `module-findings` §3–§4, including the **hard override**: any Critical forces 🔴 Block, stated in the verdict line. Dimensions floor at 0 and sum to `Total / 100`; every deduction traces to a finding.

**Requirement override:** any **missing** acceptance criterion caps the verdict at 🟠 **Needs Revisions**, stated in the verdict line.

---

## Quality Checklist (before claiming "Review complete")

- [ ] Scope explicit (base/head, file count, stated goals); every profile gate run and recorded.
- [ ] Every finding: `path:line`, severity, category, concrete fix, owning skill.
- [ ] Security pass covered every section (supply chain and exceptional conditions included), clean ones noted; `[SEC]` / `[A11Y]` commitments verified as landed; only certain OWASP/CWE IDs cited.
- [ ] Propagation audited when shape / API / origin changed; UI diffs assessed for craft **and** operability (or re-weighted, said so).
- [ ] `module-findings` applied: posted findings ≥ 80; Critical, High, and Medium correctness and security ones through the verify pass, its mode stated; false positives dropped; severe-but-unverified in "Worth a second look".
- [ ] Every acceptance criterion landed / partial / missing with a citation, or `n-a` stated.
- [ ] Numbers from real output; score sums; overrides stated; verdict and next action lead (Guidelines §17).
- [ ] No code written; no git/CI/golden mutations. With no plan, the goal trace says goals were inferred from commit messages.

---

_v2.0 — version history in CHANGELOG.md_
