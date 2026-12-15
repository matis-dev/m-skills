---
name: documentation-architect
description: Load when writing, auditing, or repairing any doc a project ships — README, quick start, how-to, architecture record, API or CLI reference, docstrings, migration guide, release notes — when a reader got stuck, or the first time an existing project uses the pack (Onboard). Picks reader and doc type first, traces every identifier to a file actually read, and returns a friction log in audit mode.
argument-hint: "[doc or target] [+ mode: onboard | generate | audit | reference | polish | release-notes]"
---

# Skill: Documentation Architect — Docs That Survive Contact With a Reader

> **Apply Guidelines Skill** — load the `guidelines-meta` skill before proceeding.
> **Profile section owned:** §Documentation Standards (Guidelines §5.1–§5.4). Read the repo first — format in the existing docs, voice in the README, docstring convention in the source, site generator in the manifest. §Documentation Targets belongs to `rolling-history`: read it, don't rewrite it — except in Onboard, which records every row the repo answers once.

Docs fail two ways that both look fine from inside: written *from the code outward* (answering "what is this symbol" when the reader asked "how do I do the thing"), or written once and left to rot into a confident liar. The goal: a reader with the stated goal gets there, and nothing claims what the repo can't back up.

---

## Operational Constraints

1. **Document what exists, not what is planned.** No unbuilt flag, unmerged endpoint, or aspirational key (Guidelines §15) — a fabricated sample is *executed* by the reader. Anything unshipped is labelled unreleased and dated, or waits.
2. **Read the code before writing about it.** Every command, path, flag, env var, endpoint, type, and default comes from a real file or a real run, never from memory of similar projects.
3. **The project's committed doc conventions win** — markup, heading depth, layout, terminology, voice, docstring style. Read a representative doc before adding a sibling.
4. **Surgical edits over rewrites** (Guidelines §3). A wholesale rewrite needs the user's agreement and a stated reason.
5. **Never create a doc the project doesn't have** without asking. An orphan doc nobody links to is worse than the gap.
6. **Bounded passes** (Guidelines §16). Draft fully → one verification round (examples run, links resolved, symbols checked) → one fix batch → at most one confirm round.

---

## 1. Pick the Reader and the Doc Type First

One reader, one goal. **Mixing types is the commonest structural failure** — a tutorial explaining architecture, a reference opening with a pitch. Name the type in one line first.

| Type | The reader is | Success looks like | What outranks what |
|---|---|---|---|
| **Tutorial / Quick Start** | New, no context, low patience | Something ran on their machine | **Working beats complete.** One happy path, zero choices, no theory. |
| **How-to guide** | Knows the goal, not the steps | The task is done | Task-shaped headings in the reader's words ("Deploy to staging"). No detours. |
| **Reference** | Needs exactness | Found the exact answer fast | **Completeness and precision.** Scannable, uniform. |
| **Explanation / Architecture / ADR** | Deciding or maintaining | Understands *why* | The reasoning, rejected alternatives, and the forcing constraint. The only type where prose is the point. |

- **The README is a router:** what is this, is it for me, how do I start — then links out. One that grew a reference section should be split.
- **No nameable reader → stop and ask.** One question is cheaper than a rewrite.

---

## 2. Establish Ground Truth Before Writing

1. **Resolve targets** — path and existence from §Documentation Targets; markup, voice, and docs build from §Documentation Standards. Neither exists → match the docs that are there.
2. **Resolve the entry points you document** — manifest scripts, the CLI's `--help`, the route table, the exported surface, the env example. **The manifest is the authority on commands, not the old README** — a contradicting README is the bug.
3. **Run the happy path** where possible. If you can't, say so — "install steps read from the manifest, not executed here" (Guidelines §15).
4. **Someone got stuck?** Their exact error is the spec; reproduce it first.

---

## 3. The Documentation Floor

The floor and refuse list live in **`module-writing-floor`**: load it and sweep the rendered document in one verification round. This skill owns *which document, for whom*; that module owns *whether it reads*.

---

## 4. One Home Per Fact

Doc rot is a **duplication** failure: a copied fact will disagree with itself. **Each fact has one authoritative home — preferably one the tooling keeps honest — and everything else links to it.**

| Fact | Authoritative home | Docs should |
|---|---|---|
| Available commands / scripts | the package manifest | name the command, not restate the whole script list |
| Env vars and their defaults | the env example / config schema | link it; document *meaning*, not the list |
| CLI flags | the CLI's own help output | show real usage; generate the exhaustive table if the tool can |
| API request/response shapes | the schema or type definitions | link or generate; hand-copied payloads drift silently |
| Supported runtime versions | the manifest / CI matrix | cite which one it read |
| Current architecture | one architecture doc + its diagram | other docs link to it rather than re-describing |
| What shipped when | the changelog (owner: `rolling-history`) | never re-narrate release history in the README |

An unavoidable copy (a quick start's install line) stays **one line plus a link**. A contradiction between files is fixed by **naming the authority** — say which file you made authoritative and which now links to it.

---

## 5. What to Read, and When

| Read | When |
|---|---|
| `${CLAUDE_SKILL_DIR}/references/reference-docs.md` | Writing reference docs or docstrings on an exported surface. |
| `${CLAUDE_SKILL_DIR}/references/onboard.md` | First run in an existing project. Writes the profile, adopts the docs already there. |
| `${CLAUDE_SKILL_DIR}/references/audit-mode.md` | Auditing existing docs. Read-only; produces a friction log, not a verdict. |
| `module-writing-floor` | Always, before emitting. The floor and the refuse list. |
| `module-findings` | Reporting audit findings and their banded verdict. |

---

## 6. Modes of Invocation

**A bare run in a project the pack has never seen is Onboard:** no target, and no profile or no §Documentation Targets. Offer `/m-skills:onboard` in one line; never ask what to build.

| Ask | What this skill does |
|---|---|
| **Onboard** an existing project | `references/onboard.md`: profile from the repo, existing docs mapped as targets, a changelog baseline offered. Edits no existing doc. |
| **Generate** a doc | §1 type → §2 ground truth → draft → `module-writing-floor` → §7 sweep. |
| **Audit** existing docs | `references/audit-mode.md`. Read-only friction log, `path:line` on every finding. |
| **Reference** for a module, API, or CLI | `references/reference-docs.md` over the exported surface. Generate from schema or types where possible; hand-write *when to use this*. |
| **Polish** | `module-writing-floor` only — no restructuring or new sections. |
| **Explain / ADR** | The constraint, options, choice, and cost. A short entry goes in the file the profile's **Decisions** row names, linking any long form; no row → ask before creating that convention. |
| **Release notes** | User-facing ("fixed a crash when creating a profile", not "fix NPE in UserSvc"), grouped features / fixes / **breaking**, with a migration guide and steps for every break. Derived from the changelog (`rolling-history`'s); never invents a version or date. |
| **Docstrings** | `references/reference-docs.md` across the public surface; none on a private helper whose name says it (Guidelines §13). |

---

## 7. Before Emitting — Gate Sweep

Run the six-axis pre-emit self-critique (Guidelines §18) first; anything under 3 gets one revision pass. Then:

- [ ] One reader, one doc type (§1); every identifier traced to a file read or a command run (§2).
- [ ] Happy path executed, or the output says it wasn't.
- [ ] `module-writing-floor` swept; no fact duplicated without a link to its home, contradictions resolved by naming an authority (§4).
- [ ] Nothing documented that doesn't exist; nothing unreleased without a label.
- [ ] Edits surgical; no new doc without asking; two verification rounds at most.

---

_v1.1 — version history in CHANGELOG.md_
