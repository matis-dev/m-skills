---
name: security-architect
description: Load when planning a feature that takes untrusted input or changes authorization, when writing an auth check, query, upload handler, or error path, when an advisory arrives, when a review finding needs a fix, or when the existing codebase should be audited for vulnerabilities. Models trust boundaries, hardens the sink as it is written, remediates with a regression test, triages by reachability, audits the project read-only. OWASP Top 10:2025.
argument-hint: "[feature, file, finding, advisory, or nothing for the whole project] [+ mode: model | harden | remediate | triage | audit]"
---

# Skill: Security Architect — Threat Modelling, Secure Construction, Remediation

> **Apply Guidelines Skill** — load the `guidelines-meta` skill before proceeding.
> **Test floor:** every fix ships with a test per `testing-architect` §2. This skill owns *what the attack is*; that one owns *how the test is built*.
> **Profile section owned:** §Security (Guidelines §5.1–§5.4). Read the repo first — auth model in the middleware or guard layer, the authorization seam where data access happens, the secret contract in the env example, the audit gate in CI.

Security that arrives as a review comment arrives too late: the ownership check has nowhere to live, the query was concatenated, and the fix is an unscheduled refactor. Every threat category is cheapest at plan time, affordable at write time, expensive at review. This skill moves it left, and writes the fix when it didn't.

---

## Operational Constraints

1. **Never invent an OWASP category or a CWE number** (`module-evidence` §1) — a fabricated ID gets quoted into tickets, compliance documents, and customer email. Not certain → **describe the weakness precisely and omit the number**. Re-verify anything from `references/evidence-base.md` before repeating it.
2. **Reachability before severity.** State the path from attacker-controlled input to the vulnerable sink, or that you couldn't establish one. This forbids both performing urgency over an unreachable `Critical` and waving away a reachable `Low`.
3. **Never fix by weakening.** No disabled validator, broadened CORS origin, widened permission, scanner suppression, or loosened type to clear a finding; a wrong check gets fixed. A suppression needs an inline comment naming who accepted the risk and when it's revisited, recorded in §Security's accepted-risks row.
4. **A fix without a regression test is not a fix.** The test asserts the *attack fails*, and fails against the unpatched code (`testing-architect` §2).
5. **Never write a real secret into a tracked file — including in an example — and never read one into context.** Placeholders only. Variable names come from the env example or the code that reads them; a value that matters is the user's to check. The plugin's secret-file guard enforces both directions. If a real credential is found in the working tree or history, stop, report it, and state plainly that rotation is required and that removing the line does not undo the exposure. Rotation is the user's action; never attempt it.
6. **Never perform an outward-facing or destructive action — hand it over** per `module-handover`. Rotating a key, revoking a session, changing a production access rule, or filing a public advisory are the user's to run, named per environment, and enforced by the plugin's outward guard. This skill writes code; it does not operate the system.
7. **Bounded verification** (Guidelines §16). One model or fix pass → one verification → one fix batch → stop. Hardening a speculative edge case outside the mapped boundaries is proposed with its failure mode, likelihood, and cost, and built only on the user's yes — never a reason to weaken a required control (constraint 3).

---

## Modes

| Mode | Fires at | Produces |
|---|---|---|
| **`model`** | **Planning** — the point of this skill | Trust-boundary map, the categories in play, and the per-step `[SEC]` note `planning-architect` carries. Read-only. |
| **`harden`** | **Implementation**, while the sink is written | The secure-by-default shape for this sink, first time. |
| **`remediate`** | A confirmed finding | The fix **plus** its regression test; the category and, only when certain, the CWE. |
| **`triage`** | An advisory or reported vulnerability | Reachability, blast radius, and fix now / next batch / accept with a revisit condition. The upgrade goes to `maintenance-architect`. |
| **`audit`** | **An existing codebase** | `references/audit.md`: boundary map, every sink traced to an entry point, findings by reachability, what wasn't covered. Read-only; findings go to `remediate`. |

Infer the mode from what was handed over: a plan or feature → `model`; a file being written → `harden`; a located finding → `remediate`; a CVE or advisory → `triage`; a path, "check the project", or existing code with "audit", "check", or "scan" → `audit` of that scope, never `model` (which is for what isn't built). Don't ask.

**Nothing handed over** (a bare invocation, no feature, finding, or advisory under discussion) → ask in the picker (Guidelines §17), one sheet:

| Option | Runs |
|---|---|
| **Audit the whole project (Recommended)** | `audit` of the repository at `HEAD` — no second question |
| Audit one part | `audit`, scoped — second sheet: which part, `multiSelect`, the likeliest areas the repo suggests (directories or modules holding entry points) |
| Threat-model a planned feature | `model` — second sheet: which feature, candidates from open plans and the conversation |
| Fix a finding or triage an advisory | `remediate` or `triage`, by what is picked — second sheet: which one, candidates from the last review or audit and the project's advisory scan |

Before asking, run `git status --porcelain`. **Uncommitted changes present** → the second option becomes **Audit my uncommitted changes (N files)** — `audit` scoped to `git diff HEAD` plus untracked files, no second question — and the last two rows merge into **Something else**, whose second sheet offers threat-model, fix a finding, or triage an advisory.

Ask the second sheet only when its answer is not already in context, and never a third. `harden` is not offered: implementation cites it mid-run, nobody types it.

---

## 1. The Model

Categories, boundary questions, secure construction, the review sweep, triage, and regression targets live in **`module-threat-model`** — one copy, shared with `code-review-architect` and `testing-architect`. Read the section this run needs:

| This mode | Reads |
|---|---|
| `model` | its `references/trust-boundaries.md`, plus §1 for the categories actually in play |
| `harden` | its `references/secure-construction.md`, for the sink being written |
| `remediate` | its §1 to name the category · `references/secure-construction.md` for the correct shape · `references/regression-targets.md` for the test |
| `triage` | its `references/triage.md` — reachability and blast radius |
| `audit` | `${CLAUDE_SKILL_DIR}/references/audit.md`, which walks its `references/trust-boundaries.md`, §1, `references/review-sweep.md`, and `references/triage.md` in order |

---

## 2. What to Read, and When

| Read | When |
|---|---|
| `module-threat-model` | Every mode — see the table above for which section. |
| `module-propagation` | `harden` / `remediate` on an external origin or configuration (A02, A03): run its Protocol C. |
| `${CLAUDE_SKILL_DIR}/references/evidence-base.md` | Before repeating any figure or standard version. Dated. |
| `${CLAUDE_SKILL_DIR}/references/not-covered.md` | API, LLM or agentic security, infrastructure, or compliance — named rather than faked. |

---

## 3. Before Emitting — Gate Sweep

Run the six-axis pre-emit self-critique (Guidelines §18) first; anything under 3 gets one revision pass. Then:

- [ ] Every cited category and CWE certain, else described; every finding states reachability (Constraints 1, 2).
- [ ] No fix weakens a check; every fix has a regression test failing on unpatched code; no secret written or read (Constraints 3–5).
- [ ] `model`: all three trust-boundary questions answered, "crosses no boundary" stated where true.
- [ ] Every security decision fails **closed** and logs its failure (A10).
- [ ] `audit`: nothing written; scope, commit, search patterns, and what wasn't covered stated; the project never called secure, nothing claimed as compliance.
- [ ] One fix batch (Guidelines §16).

---

_v1.1 — version history in CHANGELOG.md_
