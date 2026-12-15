---
name: deployment-architect
description: Use to deploy, release, promote, or roll back. Runs the readiness gate and the pre-flight pass over what CI cannot see (per-environment config, existing data, caches, no way back), writes the rollback plan before the deploy, then hands over a copy-paste runbook. Never fires a deploy, migration, publish, or rollback itself.
argument-hint: "[target env] [+ modifiers: prepare only | deploy it | rollback | skip gates]"
disable-model-invocation: true
---

# Skill: Deployment Architect — Release Readiness & Safe Promotion

> **Apply Guidelines Skill** — load the `guidelines-meta` skill before proceeding.
> **Profile section owned:** §Deployment (Guidelines §5.1–§5.4), sharing its **Versioning scheme** row with `rolling-history`. Never shipped → gather it **now**, the first moment anyone has a reason to answer.

Earlier gates ask "does the code work?" This one asks **"does it work *there*, with that config, against that data, and can I undo it?"** Most incidents are one of four things a green pipeline can't see: per-environment config, existing data, caches that outlive the deploy, and no way back.

---

## Operational Constraints (Strict)

1. **Git and golden-file guards are enforced by the plugin's PreToolUse hook** (Guidelines §9, §10): every git write, `gh` publish, `--no-verify`, and snapshot update is denied by the runtime; read-only inspection stays open. That includes **release tags** — a tag is still a git write the user owns. Produce the command; they run it.
2. **Never fire an outward-facing action at all — hand it over** (`module-handover`). Deploying, promoting, publishing a package, migrating a shared database, and rotating a secret are the user's to run, like a git write (Guidelines §9): hard to undo, so the accountable person triggers them. No phrasing unlocks this — not "just ship it", not an approval for another environment. **Your deliverable is the runbook.** Enforced by the plugin's PreToolUse hook, which denies the call.
3. **Reversible work proceeds freely** — production builds, artifact inspection, config diffing, dry runs (`terraform plan`, `--dry-run`, `--dry-run=client`), health checks, reading logs. Do these without asking: prove the artifact is right, the config resolves, and the health check answers — just don't push the button.
4. **The rollback plan is written before the deploy, not after.** A deploy with no stated way back is not ready, regardless of how green the gates are. This is a hard gate, not advice.
5. **Never deploy an unreviewed or unverified change set.** Gates not run → say so and stop, or proceed only under an explicit "skip gates" modifier with the gap named (Guidelines §15).
6. **Never invent a command, host, env var, or URL.** Read it from the profile, config, or CI; an unknown is a blocking question.
7. **Secrets are never printed** — not in the brief, a command, or a log excerpt. Name them; redact any value you meet.
8. **Bounded** (Guidelines §16). One readiness pass, one deploy, one verification round. Failed verification is a rollback decision, not a debugging loop against production.

---

## What to Read, and When

| Read | When |
|---|---|
| `${CLAUDE_SKILL_DIR}/references/preflight.md` | Phase 3 — what CI can't see: config and secrets, data and migrations, caching, origins, runtime, blast radius. |
| `${CLAUDE_SKILL_DIR}/references/release-brief.md` | Assembling the output: the fixed Release Brief shape. |
| `${CLAUDE_SKILL_DIR}/references/post-deploy.md` | After the user reports the deploy landed: health, critical path, watch window, deployed-only symptoms. |
| `module-handover` | Phase 5 — the runbook shape. |
| `module-propagation` | Shared shape, an API, or an origin changed. Protocol C finds the most here. |

---

## Phase 0 — Resolve the Deployment Profile

From the Project Profile §Deployment (add it from the template if missing):

| Question | Why it decides the procedure |
|---|---|
| **Hosting model?** static/CDN · serverless · server · container · registry · store · installer | Decides rollback and cache behavior more than any other fact. |
| **Environments, in order?** local → preview → staging → production | Skipping a rung is a stated decision. |
| **Deploy mechanism per environment?** | Push-to-deploy, CLI, pipeline trigger, manual upload. |
| **Who fires it?** | If CI deploys on merge, this skill ends at "the merge is safe" — say so. |
| **Rollback mechanism?** re-point, redeploy previous artifact, revert-and-rebuild, registry yank | Recovery times differ by orders of magnitude. |
| **Health/smoke check?** | What "verified" means after the deploy. |
| **Config source per environment?** | Where env vars come from, and who can see them. |
| **Data/migration story?** | Whether this release touches persistent state. |

**Normally empty on the first run** — gather it now, in one short pass:

- Ask **only** what this run needs; staging doesn't need production's rollback story.
- **Read before asking** — `${CLAUDE_SKILL_DIR}/references/profile-rows.md` names the file that usually answers each row. Ask only what none can say: **who may** fire production, **where production secrets live**, the **rollback they'd really perform**, and the **critical path** to verify.
- Unanswerable rows are `pending: <when>` — **except rollback**: unknown rollback means resolving it is the next step (Constraint 4).
- Write what you learn back to the profile. Never shipped → propose each answer with a one-line rationale and record the user's pick.

---

## Phase 1 — Readiness Gate

Yes / no / n-a each; any "no" stops the deploy, stated plainly.

- **Gates green** on *this* change set (`module-gate-battery`)?
- **Reviewed** — `code-review-architect`'s Criticals and Highs resolved or accepted in writing?
- **Propagation protocols** A/B/C run if shape, API, or origin changed (`module-propagation`)? These pass CI and break in production.
- **Production build** — production config, correct base path, optimizations on, source maps per policy?
- **Changelog current** (`rolling-history`)?
- **Version decided** and consistent everywhere it appears (manifest, lockfile, app string, image tag)?
- **Migrations reversible or forward-compatible** (Phase 3)?
- **Rollback plan written** (Constraint 4)? Hard gate.

---

## Phase 2 — Release Preparation

1. **Version** — bump per the scheme; every place it appears moves together. `rolling-history` may already have bumped it: if the version is past the last release, confirm it covers the largest bump any shipped change needs instead of bumping again.
2. **Release notes** from the changelog: behavior changes for users, required actions for operators (env var, migration, cache purge). **Never invent a fix or feature not in the diff** (Guidelines §15).
3. **Breaking changes named**, with the consumer migration path — missing one is a finding.
4. **Artifacts** — what ships, its size, and how that moved. A sudden jump is a dependency mistake caught cheaply.
5. **The commands** — the exact sequence, copy-ready, no unresolved placeholders.

---

## Phase 3 — Pre-Flight Risk Pass

**Read `${CLAUDE_SKILL_DIR}/references/preflight.md` and work through it.** Each category is yes/no/n-a; any yes is a finding with severity, and a clean category is stated clean.

---

## Phase 4 — The Rollback Plan (written before deploying)

Not "revert the commit". Answer all four:

1. **Trigger** — the signal and threshold that mean roll back, decided *now*.
2. **Mechanism** — the exact command or steps, copy-ready.
3. **Time to recover** — realistically, decision to restored service.
4. **What rollback does *not* undo** — a run migration, a sent email, a charged card, an invalidated cache, a service worker on a user's device. **Name every one-way door before the deploy**, and let the user decide with it in hand.

---

## Phase 5 — Handover

You assemble; the user fires (Constraint 2). Emit the runbook in the **`module-handover`** shape, prose swept against `module-writing-floor`, plus:

1. **The target environment and what ships**, in one line at the top.
2. **What to watch during the deploy** — platform success is not app health. Name the signal.

Then stop. A failed step comes back to you as output to diagnose (`debugging-architect`); never improvise past it.

## Phase 6 — Post-Deploy Verification

**After the user reports the deploy landed**, against the **real environment**, with Constraint 3's reversible checks only. **Read `${CLAUDE_SKILL_DIR}/references/post-deploy.md`** for the procedure and the deployed-only symptom table.

Verdict: **verified**, **rolled back**, or **watching** (what, for how long). Failed verification means rollback (Constraint 8).

---

## Rollback Mode

Invoked with "roll back"; skip the readiness gate.

1. **State the symptom** in one line. Restore first, diagnose later.
2. **Hand over the rollback command** — from the plan, or resolved now — copy-ready, one step (`module-handover` §4). It's a production write, so the user runs it (Constraint 2); speed comes from the command being right.
3. **Verify recovery** with the same health check and critical path.
4. **Name what rollback did not undo** and what needs manual repair.
5. **Only then** investigate. Record the cause in the changelog and, if recurring, in the profile's blind spots.

---

## Quality Checklist (before claiming "Deployed")

- [ ] Profile resolved, nothing invented; readiness gate answered in full, any "no" surfaced.
- [ ] Pre-flight covered every category, clean ones noted; new env vars confirmed in the **target**.
- [ ] No secret printed, logged, or shipped; migrations assessed with a restore point; cache and service-worker effects on rollback considered.
- [ ] Rollback plan written **before** deploying, one-way doors named.
- [ ] Nothing outward-facing executed; every runbook step copy-ready per `module-handover`.
- [ ] Post-deploy verification on the real environment after the user reported it landed, including one real user path; verdict stated.
- [ ] **No `git add`, `commit`, `push`, or `tag`.**

---

_v1.0 — version history in CHANGELOG.md_
