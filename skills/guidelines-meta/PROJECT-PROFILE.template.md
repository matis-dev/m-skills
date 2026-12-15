# Project Profile

> Copy to `.claude/PROJECT-PROFILE.md`. **Don't fill it all at once:** each section is filled by the
> skill that needs it, the first time it does. Half-filled is normal. A lookup table, not documentation.

## How this file gets filled

Every row carries one of five states. **Never leave a row blank or guess a value.**

| State | Meaning | Who resolves it |
|---|---|---|
| a real value | Known and verified | whoever learned it |
| `n-a` | Doesn't apply to this project | anyone, once |
| `TODO` | Needed now, but nobody has answered | ask the user at the next natural pause |
| `pending: <when>` | Not knowable yet — e.g. `pending: first deploy` | the owning skill, when that moment arrives |
| `assumed: <value>` | A working guess, not verified | must be confirmed before anything irreversible depends on it |

**Section ownership** — a skill fills its own section on first use and leaves the others alone. Each owner reads the repo before asking (Guidelines §5.3):

| Section | Owner | Filled when |
|---|---|---|
| Identity, Commands | SessionStart bootstrap | first session — mostly auto-detected |
| Conventions | `implementing-architect` / `testing-architect` | first time code or tests are written |
| Design | `design-architect` | first UI work — **established** if the project has no UI yet |
| Security | `security-architect` | first work touching untrusted input, authorization, or secrets |
| Accessibility | `accessibility-architect` | first interactive surface, or the first a11y gate run |
| Search Visibility | `search-optimization-architect` | first GEO / AI-search / crawlability work |
| Distribution | `marketing-architect` | first time the project needs to be found by people |
| Documentation Targets, Commit Convention | `rolling-history` | first changelog entry |
| Documentation Standards | `documentation-architect` | first doc written, audited, or repaired |
| Product Definition | `product-architect` | first time work is specified or sliced |
| Deployment | `deployment-architect` | first deploy or first "is this ready to ship?" |
| Guardrails, Propagation Sites | any skill — chiefly `debugging-architect` | whenever something is learned the hard way |

**Existing projects:** `/m-skills:onboard` fills every row the repo answers, in every section, in one run. The owners above still fill whatever it leaves `TODO` or `pending`.

**Greenfield projects:** rows start `pending` and get **decided**, not discovered — the first skill to need one proposes it and records it once the user agrees. Never write `assumed:` values silently.

---

## Identity

- **Project:** `<name>` — one line on what it is.
- **Stack:** `<language / framework / runtime>`
- **Package manager:** `<npm | pnpm | yarn | bun | uv | poetry | cargo | go | make | …>`
- **Repo shape:** `<single package | monorepo (workspaces at …) >`

## Packages *(monorepos only — delete this section for a single-package repo)*

*Package rows win over the shared rows below; a change spanning packages takes the **union** of their constraints (Guidelines §5).*

| Package | Path | Stack | Gates that differ | Deploy target | UI? |
|---|---|---|---|---|---|
| `<name>` | `packages/<x>` | `<…>` | `<e.g. adds an a11y gate>` | `<…>` | `<yes/no>` |
| `<name>` | `packages/<y>` | `<…>` | `<inherits shared>` | `n-a — library>` | `<no>` |

Everything below is **repo-wide** unless a package overrides it.

## Commands (role → the command this project actually uses)

> **This table is the gate authority.** Every skill reads these rows first and treats them as the authority
> (Guidelines §5 step 1): one row per role, role in the first cell, command in the second. A blank,
> `n-a`, or `<placeholder>` cell falls through to auto-detection, never to an invented command.

| Role | Command | Notes |
|---|---|---|
| `<lint>` | | |
| `<format>` | | if separate from lint |
| `<typecheck>` | | `n-a` for untyped languages |
| `<test>` | | unit/integration, with coverage if available |
| `<build>` | | the gate that catches what typecheck can't (e.g. AOT/template compilation) |
| `<e2e>` | | `n-a` if none |
| `<visual>` | | golden/screenshot suite, if separate from `<e2e>` |
| `<a11y>` | | `n-a` if none |
| `<audit>` | | dependency advisories |
| `<run>` | | dev server / app entry point + the URL it serves |

**Gate order:** `<lint> → <typecheck> → <test> → <build> → <e2e> → <visual> → <a11y> → <audit>`
Cheap-and-fast first; adjust if this project's order differs.

**Golden / snapshot update command (USER-ONLY — never run by a skill):** `<command>`
**Report location for failed visual diffs:** `<path>`

## Conventions

- **Design system / UI vocabulary:** `<component library, token set, CSS convention>` — survey before proposing custom UI.
- **Styling:** `<utility-CSS | CSS modules | styled-components | …>`; custom CSS allowed when: `<condition>`
- **State / data layer:** `<pattern>`
- **Localized?** `<no | yes — locales: en, …; mechanism: translate('key') | i18next | gettext | …>`
- **Test layers in use:** `<unit: framework | integration: … | e2e: … | visual: … | a11y: …>`
- **Test file placement:** `<next to source as *.spec.ts | tests/ mirror tree | …>`
- **Coverage bar:** `<e.g. 100% branch on new code>`

## Design

- **Does this project have a UI?** `<yes | no — n-a the rest | not yet: pending first screen>`
- **Direction brief:** `<the /* direction … */ block from design-architect §2, verbatim | none yet — establish on first screen>`
- **Structure family in use:** `<from structures.md — e.g. master-detail for app screens, split-column for marketing>` — the next surface picks a different one
- **Palette:** `<anchor hue · paper band (light | dim | dark) · what the accent owns>` — e.g. `copper · light, warm-tinted · the primary action`
- **Type pairing:** `<display / body · tone>` — e.g. `Fraunces / Inter · editorial`
- **Signature-moment convention:** `<what the one authored moment is spent on>` — e.g. `the live figure, never a decorative animation`
- **Design tokens live in:** `<file/path | none yet>`
- **Component vocabulary:** `<library, or the project's own primitives>`
- **Themes shipped:** `<light | dark | both | named themes>`
- **Default visitor mode:** `<Persuade | Operate | Read | Experience>` — per surface, this is just the common case
- **Refuses:** `<the 2–3 defaults this world does not earn>`; **deliberate exceptions to the refuse list:** `<pattern + the brief that earned it>`

## Security

*Ask only what code cannot say: who may reach production data, and which risks were accepted on purpose.*

- **Auth model:** `<session cookie | JWT | OIDC provider | API keys | none yet>`
- **Authorization enforced at:** `<route guard | data-access layer | both>` — if the answer is "the UI", that is the finding.
- **Ownership check helper:** `<path:symbol | none — each handler does its own>`
- **Secrets come from:** `<manager / env source>`; **never** committed. Rotation is user-only.
- **Untrusted input enters at:** `<public endpoints, forms, uploads, webhooks, imports, message queues, third-party responses>`
- **Standard tracked:** `<OWASP Top 10:2025 (default) | 2021 | + API Security Top 10 | + LLM Top 10>`
- **Audit gate:** `<the <audit> command>` — see §Commands; `n-a` if none.
- **Accepted risks:** `<risk — accepted by <who> on <date> — revisit when <condition>>` — an accepted risk with no revisit condition is an ignored one.

## Accessibility

*Ask only for the conformance target, the legal driver, and what anyone has actually tested with.*

- **Conformance target:** `<WCAG 2.2 AA (default) | 2.1 AA | A | AAA on: …>`
- **Legal or contractual driver:** `<named regulation | customer requirement | none stated>` — changes how a claim may be worded, not what gets built.
- **A11y engine + rule tags:** `<engine, tag set>` — must match the `<a11y>` gate command in §Commands.
- **Themes the scan must cover:** `<from §Design — contrast findings appear in exactly one>`
- **Assistive tech actually tested with:** `<screen reader + browser pairs | keyboard-only | none yet>` — this row is what bounds any conformance claim.
- **Component patterns already solved:** `<path:symbol for the project's dialog, menu, tabs — reuse before rebuilding>`
- **Known exemptions:** `<component — why it cannot be fixed — accepted by <who>>` — third-party and unfixable only, never convenience.

## Search Visibility

- **Is this project a public web property?** `<yes | no — n-a the rest>`
- **Production origin:** `<https://…>` — the URL findings are verified against.
- **Rendering mode per route type:** `<static | server-rendered | client-rendered>` — verified by fetching without JS, not from the framework's docs.
- **Crawl policy — retrieval bots:** `<allowed | blocked | per-bot: …>`; **training bots:** `<allowed | blocked>`; decided by `<who>` on `<date>`.
- **`robots.txt` / sitemap generated by:** `<file path or build step>` — edit the source, never the output.
- **Schema emitted:** `<types + where the JSON-LD is generated>` — `n-a` if none.
- **Share previews:** `<og:* and twitter:* emitted by <file or metadata API>; og:image per-route | site-wide default>` — verified in the scraper's fetch, not DevTools.
- **`llms.txt`:** `<shipped from <source> | deliberately skipped — Tier 3>`
- **Engines that matter commercially, in order:** `<AI Overviews | ChatGPT | Perplexity | agents | …>`
- **Prompt set for measurement:** `<path to the versioned file>`; **runs per prompt:** `<n ≥ 7>`; **last baseline:** `<date>`
- **Conversion event AI referrals are judged on:** `<event name>` — sessions are not the metric.
- **Analytics property / channel group:** `<where assistant referrers are separated from generic referral>`
- **Publishing owner:** `<who can actually change page content>` — content findings are worthless if nobody can ship them.

## Distribution

- **Who this is for, specifically:** `<the person and the situation they are in>` — not a demographic.
- **What they do instead today:** `<the manual process, the competitor, or nothing>`
- **Positioning sentence:** `<one line a stranger could repeat back>`
- **Landing surface:** `<the URL or file a stranger actually hits first>`; **last first-screen check:** `<date | never>`
- **Surfaces we own:** `<repo, site, registry listing, newsletter — where we can publish without permission>`
- **Accounts and handles:** `<who holds them>` — `n-a` if none exist yet.
- **Channels in use:** `<community — form permitted — rules last read on <date>>`
- **Channels off-limits:** `<forbids self-promotion | banned | deliberately not used — why>`
- **Launch history:** `<what was posted, where, on what date>` — the row that prevents a community seeing the same post twice. Append, never overwrite.
- **Baseline metrics:** `<metric = value, read from <source>, on <date>>` — attention and adoption both (Constraint 5).
- **Adoption metric that matters most:** `<install, completed setup, week-two use>` — the outcome, not the applause.
- **Attribution:** `<analytics property, or "none — attribution is by asking">`
- **Budget:** `<hours per week, money>` — `n-a` is a legitimate answer, and hours run out before money does.

## Documentation Targets

*A doc that doesn't exist is omitted, not invented. Kickoff and onboard may set the Changelog, Decisions, and README rows; otherwise the Decisions row is set by the first run with a user decision to log — a path, or `n-a — declined`.*

| File | Path | Updated when |
|---|---|---|
| Changelog | `<path>` | every session (Rolling History) |
| Decisions | `<path>` | a user decision in a question round — appended in the file's header format |
| README | `<path>` | setup/scripts/feature-list changes |
| Architecture | `<path>` | structural facts change |
| Deployment | `<path>` | build/ship/runtime/env changes |
| API | `<path>` | integration contract changes |
| Tests | `<path>` | test tooling/strategy changes |

Anything not listed does not exist in this project — don't propose edits to it.

## Documentation Standards

- **Markup flavour:** `<CommonMark | GFM | reStructuredText | AsciiDoc | MDX>`
- **Docs site / generator:** `<none — docs live in the repo | the generator + its build command | pending: first docs site>`
- **Docs build / link check command:** `<command>` — `n-a` if none. Never invented (Guidelines §5 step 3, §15).
- **Primary readers, in order:** `<end users | integrators | contributors | operators>` — the first one is who the README serves.
- **Docstring convention on exported symbols:** `<JSDoc/TSDoc | Google-style | numpydoc | rustdoc | godoc | none — n-a the rest>`
- **Generated reference?** `<no | yes — from <source> by <command>, output at <path>; never hand-edit the output>`
- **Diagram convention:** `<Mermaid in-file | committed SVG | none yet>`
- **Voice:** `<second person, active, imperative headings | …>` — quote a sentence from an existing doc that gets it right.
- **Fixed terminology:** `<term the code uses = term the docs use>` — one name per concept, listed only where the two once disagreed.
- **Deliberately undocumented:** `<internal package, experimental flag, …>` + why, so nobody "fixes" it later.

## Product Definition

- **Where specs live:** `<docs/product/ | the tracker | n-a — this project doesn't write them>`
- **Tracker:** `<GitHub Issues | Jira | Linear | none — slices are handed over in chat>`
- **Priority vocabulary:** `<P0/P1/P2 | Must/Should/Could/Won't | none>`
- **Estimate scale:** `<Fibonacci points | t-shirt | none — n-a>` — `n-a` is a legitimate answer; don't introduce estimating.
- **Acceptance-criteria format:** `<Gherkin Given/When/Then | bullet checklist>` — quote one from an existing ticket.
- **Slice ceiling:** `<one PR | one session | n days>` — what this team actually ships, read from merged PRs, not aspiration.
- **Definition of Done:** `<gates green + review + docs assessed>` — the gates come from §Commands.

## Commit Convention

*Read from the repo's config or `git log`; `pending: first commit` on an empty repo.*

- **Enforced by:** `<commitlint config path | none>`
- **Types allowed:** `<feat, fix, docs, style, refactor, perf, test, chore, ci>`
- **Subject case:** `<sentence-case | lower-case | free>` — quote the rule that the hook enforces.
- **Header limit:** `<n chars>`

## Deployment

*The **Versioning scheme** row is shared with `rolling-history`, which writes it at the first version bump. **Don't fill this at install time:** `pending: first deploy` is correct until a real deploy is on the table.*

- **Hosting model:** `<static/CDN | serverless | long-running server | container/orchestrator | package registry | app store>`
- **Environments, in promotion order:** `<local → preview → staging → production>`
- **Who fires the deploy:** `<the user | CI on merge to main | manual approval gate>`

| Environment | Deploy command / mechanism | URL | Config source |
|---|---|---|---|
| `<staging>` | | | `<where env vars come from>` |
| `<production>` | | | |

- **Rollback mechanism:** `<re-point to previous deployment | redeploy previous artifact | revert + rebuild | registry yank>`
- **Realistic time to recover:** `<minutes>`
- **Health check:** `<endpoint or signal>`
- **Critical user path to verify after deploy:** `<one real path, e.g. log in → open dashboard>`
- **Cache layers:** `<CDN | service worker | app cache | none>` — invalidation is `<automatic | this command>`
- **Migrations:** `<none | tool + command>`; reversible? `<yes/no>`; backup taken by `<mechanism>`
- **Versioning scheme:** `<semver | date | build number>`; version appears in: `<every file that must move together>`; released from: `<tag | release branch | registry>` (`rolling-history` bumps once per release against it)
- **One-way doors** (things a rollback does not undo): `<migrations, outbound email, payments, client-side caches>`

## Guardrails Specific to This Project

*Empty on day one. `debugging-architect` adds what a gate should have caught; `maintenance-architect` records deliberate non-upgrades.*

- **Do not touch:** `<generated dirs, vendored code, migrations, lockfiles, …>`
- **Deliberately held dependencies** (decided once, not re-litigated):
  - `<package>` held at `<version>` because `<reason>`; revisit when `<condition>`
- **Known blind spots** (things a green pipeline does *not* prove):
  - `<e.g. typecheck doesn't cover template bindings — only the build does>`
  - `<e.g. CSP-blocked resources still pass visual snapshots>`
- **Security-sensitive sinks in this codebase:** `<import/deserialization paths, storage, auth boundary, file paths, …>`

## Recurring Propagation Sites

When a shared field / public API / external origin changes, the mirror sites the gates miss in **this** project:

- `<category>` → `<paths>`
- `<category>` → `<paths>`

_(Empty on day one. Add a line each time a change lands somewhere the gates didn't catch.)_
