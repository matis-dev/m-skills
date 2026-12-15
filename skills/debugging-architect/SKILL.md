---
name: debugging-architect
description: Use when something is broken, failing, flaky, or slow and the cause is not yet known. Reproduce, narrow, then one falsifiable hypothesis at a time under a three-hypothesis ceiling; regression test before the fix; a guard so it cannot recur silently. Produces a fixed-shape Diagnosis. Production incidents restore service first.
argument-hint: "[symptom or failing test] [+ modifiers: production | flaky | prepare only]"
disable-model-invocation: true
---

# Skill: Debugging Architect — Diagnosis Without the Spiral

> **Apply Guidelines Skill** — load the `guidelines-meta` skill before proceeding.
> **Profile section owned:** §Guardrails → Known blind spots (Guidelines §5): every root cause a green pipeline missed goes there.

The failure this prevents is being wrong *repeatedly and confidently* — five changes at once, leaving the code harder to reason about than before.

---

## Operational Constraints (Strict)

1. **Reproduce before you theorise.** Unreproducible means unverifiable — that is the finding; pivot to §Unreproducible.
2. **Change one thing at a time**, predicting the result *before* running. Two simultaneous changes make a pass uninterpretable.
3. **Hard pass ceiling (Guidelines §16).** Three hypotheses tested and disproved → **stop**; no fourth. State what's ruled out, name the assumption most likely wrong, and ask one diagnostic question. Three "still broken" turns mean the *frame* is wrong.
4. **Never fix by weakening.** A deleted assertion, loosened tolerance, added skip, widened mock, or `try/catch` around the symptom is the bug plus concealment (Testing Architect constraint 3).
5. **No speculative fixes.** If you can't say *why* the change makes the symptom impossible, you haven't found the cause.
6. **Revert your own probes.** Tag every probe with one session prefix (`[DEBUG-a4f2]`) so removal is one grep; remove them all, or call out any kept on purpose.
7. **Production first, diagnosis second.** Users affected → `deployment-architect`'s Rollback Mode runs *first*.
8. **Git and golden-file guards are yours to hold** (Guidelines §9, §10): this edition ships no hooks, so nothing denies the call. Run no git write, `gh` publish, `--no-verify`, or snapshot update; read-only inspection stays open. `git bisect` is a branch-moving operation and a git write like the rest — surface the command for the user, or use a read-only equivalent.

---

## What to Read, and When

| Read | When |
|---|---|
| `${CLAUDE_SKILL_DIR}/references/flaky.md` | Intermittent: you are proving a *rate*, not a state. |
| `${CLAUDE_SKILL_DIR}/references/slow.md` | Slowness, or "make it faster": moving a measured number. |
| `${CLAUDE_SKILL_DIR}/references/unreproducible.md` | It can't be reproduced: ship instrumentation, not a guess. |
| `${CLAUDE_SKILL_DIR}/references/diagnosis-format.md` | Writing up the result. |
| `module-gate-battery` | Gates after the fix; §3 when a test passes but the feature is broken. |
| `module-propagation` | The fix touches shared shape, a public API, or an origin. |
| `module-findings` | Stating confidence in a root cause. |

---

## Phase 1 — Establish the Symptom

Answer before touching code:

| Question | Why it matters |
|---|---|
| **What exactly happens, and what was expected?** | Get the actual output, error, or value. |
| **Smallest input that triggers it?** | Reduction *is* diagnosis. |
| **When did it last work? What changed since?** | Code, dependency, data, config, environment, clock, or a service you don't own. |
| **Deterministic or intermittent?** | Intermittent means state, ordering, timing, or concurrency (§Flaky). |
| **Where does it *not* happen?** | Local-pass, CI-fail is a diagnosis: environment, not logic. |

**Get the real error text** — the stack trace, assertion, actual value. A paraphrase has lost the detail.

**Several symptoms, or a question spanning subsystems?** List the questions with the evidence that would answer each, and finish only when each is marked **answered**, **partial**, or **unresolved**.

**Exit: one red command** — a test, script, curl, or CLI run you have **already run** and shown, that is:

- **Red on this bug** — the real code path, failing on the user's exact symptom, so it can go green once fixed.
- **Deterministic** — or, for an intermittent bug, a pinned reproduction rate (§Flaky).
- **Fast and unattended.**

Theorising before it exists is the spiral starting. **Reproduces only by hand** (clicks, a device, a third-party UI)? The written steps, run once with the result shown, are the red check; scripting them is the first Phase 2 cut. Nothing reproduces after a real attempt → §Unreproducible, listing what you tried.

---

## Phase 2 — Narrow Before Hypothesising

Cut the search space before theorising — bisection beats inspiration. **Bisect along the cheapest axis:**

- **Time** — which commit introduced it? `git bisect` is the tool; **surface the commands, don't run them** (§8). A `git log` over the suspect paths is often enough.
- **Code path** — does the failure survive when a layer is removed? Call the unit directly, bypass the framework, stub the collaborator.
- **Data** — does it fail for all inputs or one shape? Empty, boundary, unicode, very large, null, pre-migration rows.
- **Environment** — local vs. CI vs. deployed. Runtime version, env vars, timezone, locale, filesystem case-sensitivity, network egress.
- **Config** — does it fail with defaults? A wrong flag is a common and invisible cause.

**Minimise as you narrow:** cut inputs, callers, config, data, and steps one at a time, rerunning the red command, until removing anything turns it green. That repro becomes Phase 5's regression test.

**Ask the layer question early:** *your code*, *your usage of a dependency*, *the dependency*, or *the environment*? Each has a different fix and owner.

---

## Phase 3 — One Hypothesis at a Time

**Rank first, then test one.** List 3–5 candidate mechanisms, most likely first, and show the user — they often re-rank in one line ("we changed #3 yesterday"). Proceed on your ranking if they're away. Per pass, write **before** running:

```
Hypothesis: <the specific mechanism you believe causes this>
Prediction:  if true, <this exact observable> will happen
Test:        <the single change or probe that discriminates>
```

Rules:
- **Falsifiable predictions only:** "the value will be `undefined` at line 42", not "it'll probably work better".
- **Record every disproved hypothesis** — the ruled-out list is what makes a handover possible.
- **Confidence gate** (`module-findings` §2): *proven*, or only *consistent with the evidence*? Below ~80, label it a theory.
- **Count the passes.** Three disproved → stop (Constraint 3).

**Check known blind spots first** (the profile's §Guardrails): a stale template binding type-check can't see, a test double missing a method, config present in one environment only, a cache serving a previous build.

---

## Phase 4 — Prove the Cause

Before fixing, close the loop both ways:

1. **Explain the whole symptom.** Unexplained residue means the real cause is adjacent.
2. **Toggle the cause; the symptom must follow.** That's proof, not correlation.
3. **Explain the "why now"** — what exposed old code? Code that looks wrong on purpose: check the file the profile's **Decisions** row names first.

---

## Phase 5 — Fix It Once

1. **Write the failing test first** (`testing-architect`) from the minimal repro, and read its failure before the fix — it must fail for the *right reason*. **If no seam reproduces the real pattern** (a single-caller unit test for a two-caller bug), say so and record the missing seam in Phase 6.
2. **Fix the cause, not the symptom — at the boundary that produces it.** Fix the producer of the bad value before adding downstream repairs, then grep its consumers for the same rule reinterpreted elsewhere, and check sibling paths that do the same job (the other adapters, handlers, importers) for the same failure, grouping what you find by root cause; a fix in one caller while the shared code stays broken is a mitigation. If the honest fix is large, let the user choose a labelled mitigation (real fix as follow-up) or the proper fix now.
3. **Smallest change that removes the cause** (Guidelines §2, §3); no refactoring because you were there.
4. **Check propagation** — shared shape, public API, or origin touched → run the `module-propagation` protocol.
5. **Run the gates** per the `module-gate-battery` skill, once as a batch.
6. **Remove your probes** (§6).

---

## Phase 6 — Make It Impossible to Recur Silently

- **The regression test stays**, named for the behaviour, not the ticket.
- **No seam could hold it, or a gate should have caught it** → one line in the profile's §Guardrails → Known blind spots: what would test or check it next time.
- **The class can recur elsewhere** → §Recurring Propagation Sites.
- **Production incident** → hand the guard to `deployment-architect` as a pre-flight check.
- **A wrong plan assumption** → say so, as feedback for `planning-architect`.

Close with the picker (Guidelines §17 rule 3): `Review the fix → code-review-architect` first, `Guard the release → deployment-architect` when it was a production incident, `Stop here`.

---

## Quality Checklist Before Claiming "Fixed"

- [ ] One red command run and shown first (or by-hand steps run once, or reported unreproduced); repro minimised.
- [ ] Hypotheses ranked and shown; one variable and a falsifiable prediction per pass; stopped at three.
- [ ] Root cause explains the **whole** symptom and toggles it; unproven causes labelled.
- [ ] Failing test first, failing for the right reason; fix addresses the cause, mitigations labelled; nothing weakened.
- [ ] Propagation run where needed; `[DEBUG-…]` grep returns nothing; blind spots written to the profile.
- [ ] **No `git add`, `commit`, `push`, or `bisect`** — commands surfaced for the user.

---

_v1.0 — version history in CHANGELOG.md_
