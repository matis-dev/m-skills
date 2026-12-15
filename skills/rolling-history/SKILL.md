---
name: rolling-history
description: Use at the end of a session to update the changelog and produce a commit brief as text. Assesses whether README, architecture, deployment, API, or test docs need a surgical edit and hands the writing to documentation-architect. Runs after gates pass and visual diffs are approved. Never executes git.
argument-hint: "[what shipped, if not obvious from the diff] [+ modifiers: skip gates]"
disable-model-invocation: true

---

# Skill: Rolling History (Continuous Documentation)

> **Apply Guidelines Skill** — load the `guidelines-meta` skill before proceeding.
> **Profile section owned:** §Documentation Targets and §Commit Convention (Guidelines §5), plus §Deployment's **Versioning scheme** row, shared with `deployment-architect`. Kickoff and onboard may set the §Documentation Targets rows for Changelog, Decisions, and README; the **Decisions** row is also shared with `brainstorming-planner` and `planning-architect`. §Documentation Standards belongs to `documentation-architect`. Fill yours per **Guidelines §5.1–§5.4**; with no changelog or commit history to infer from, ask which convention to adopt.

**Run only after** the gates passed **and** the user reviewed any failed visual baselines. Record what **shipped**, never what's in flight.

---

## Step 0 — Resolve Targets

From the profile's **Documentation Targets** table, note the changelog path and which other docs exist. From **Commit Convention**, note the allowed types, subject case, and header limit — and the config file that enforces them. From §Deployment's **Versioning scheme** row, note the scheme, every file the version appears in, and where releases are cut from.

No profile → find the changelog (`CHANGELOG.md`, `docs/`), read the convention from commitlint/husky config or `git log --oneline -20`, and **match what the repo does**. No changelog → ask before creating one; a row marked `n-a — declined` means skip Step 2 without asking again. A project with docs but no profile → say in one line that `/m-skills:onboard` adopts them once.

> **One changelog** — the project's canonical file. Never a second at an easier path.

---

## Step 1 — Analyze the Context (Content-First)

- **Diff scan** — `git diff HEAD` (uncommitted) or `git diff HEAD~1` (last commit), read-only; note what was added, modified, removed.
- **The "why"** — from session context or the code. Genuinely obscure → **ask** (Guidelines §15).

---

## Step 2 — Update the Changelog

**Match the file's structure exactly** — read it first and mirror its baseline section, tables, diagram, and headings.

**Baseline sync** (if it has a current-state section): delete bullets for removed features, add concise ones for added features or hidden logic, bump any `last synced <date>`. The baseline describes the current app, not its history. Update an architecture diagram whose core relationships changed.

**Append the entry** in the file's format (table row, dated section, or `Unreleased` bullet), where its entries already go:
- **Date** and **type** (the commit convention's vocabulary).
- **Title**, then the **technical depth** a future maintainer needs — operators, migrations, validation rules, decisions.
- **One line of business value.**
- **Affected components**, in the file's markup.

**Bump the version — once per release, never once per session.** The **Versioning scheme** row decides: filled → use it; `n-a` → skip silently. Missing, `TODO`, or `pending` → fall back to the manifest's `version` field (none, or `"private": true` → skip silently): find every file carrying that version string, ask once for the scheme and where releases are cut, and write the row — `n-a` if the answer is that the project does not version.
1. **What this change needs:** a breaking change → major, `feat` → minor, `fix` or `perf` → patch, anything else → none.
2. **The last released version:** read it, read-only, from where the row says releases are cut (a tag, a release branch, a registry), else from the newest git tag. Unknown → ask once and record it in the row.
3. **The version still equals it** → move every file the row lists together, and turn the changelog's `Unreleased` heading into that version and today's date in the file's own heading format. **Already past it** (an earlier session bumped) → raise it only when this change needs a bigger bump than the one applied (4.6.0 plus a breaking change → 5.0.0), retitling the heading to match; otherwise leave it and add the entry under that heading. Never bump twice for one release. Other schemes (date, build number) follow the same once-per-release rule.

---

## Step 3 — Assess Broader Doc Impact

For each other doc the profile lists, judge whether this session shifts what it *claims*. **Most sessions touch none.**

| Doc | Reaches it when |
|---|---|
| **README** | Setup, feature list, scripts, or usage changed — a new env var, command, or run step. |
| **Architecture** | A structural fact changed — layer, service, data flow, a relationship the diagram no longer matches. |
| **Deployment** | Build, ship, or runtime changed — build step, headers, env config, hosting, a migration to run. |
| **API / contract** | Endpoint, parameter, payload, auth, cache or offline behavior changed. |
| **Tests** | Test **tooling or strategy** changed — layer, command, coverage bar, helper, scan scope. |

- **One-line verdict per doc:** the specific edit, or `no change`. All `no change` → one line.
- **Duplicated or multi-language docs:** the edit reaches **every** copy.
- **Never rewrite wholesale**; the user confirms scope.
- **This skill gives the verdict; `documentation-architect` writes the prose** for any doc other than the changelog, which stays here.
- Docs the profile doesn't list don't exist here.
- **Decisions safety net.** A choice the user made this session that is not yet in the file the profile's **Decisions** row names — an implementing *Ask Before* stop, a debugging fix choice, a deployment pick — is appended in that file's format. This skill checks that file; it does not own it. Row absent or `n-a — declined` → skip.

---

## Step 4 — Generate the Commit Brief

Display in chat. **Never run any git command.**

- **Suggested commit message**, valid against the project's convention: only allowed types, **subject case exactly as the config enforces** (verify before showing), header within the limit, scope only if the project uses scopes.
- **Version line** — `Version: 4.5.0 → 4.6.0 (feat)`, or `Version: stays 4.6.0 — already bumped since 4.5.0`; omitted when the project has no version.
- **Detailed summary** — 3–5 bullets on the technical "how".
- **Command to copy** — render the `git commit -m "…"` line in a fenced block per `module-handover` §4. Do **not** execute it.

*Example shape (substitute the project's actual rules):*
> Convention: `<type>: <Sentence case subject>`, types `feat|fix|docs|style|refactor|perf|test|chore|ci`, ≤ 160 chars.
> ✅ `feat: Add offline retry to the sync queue`
> ❌ `feat: add offline retry to the sync queue` — first letter after the colon must be capital under this project's rule.

---

## Guardrails

- **Git and golden-file guards are yours to hold** (Guidelines §9, §10): this edition ships no hooks, so nothing denies the call. Run no git write, `gh` publish, `--no-verify`, or snapshot update; read-only inspection stays open. This skill produces commit text; the user runs the command.
- **Never invent history** — unclear purpose → ask (Guidelines §15).
- **Never pad the doc-impact assessment**, and never create a doc the project doesn't have without asking.
- **Match the file's format** rather than improving it mid-session.
- **Sweep the changelog entry and the commit brief against `module-writing-floor`** before showing either.

---

_v2.0 — version history in CHANGELOG.md_
