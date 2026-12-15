<div align="center">

<img src=".claude-plugin/icon.png" alt="m-skills logo: a lowercase m followed by an arrow" width="128">

# m-skills

### A modular Claude Code plugin for the everyday dev loop

[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmatis-dev%2Fm-skills%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version&labelColor=1f2937&color=b45309)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-b45309?labelColor=1f2937)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-b45309?labelColor=1f2937)](#-install)
[![Codex build](https://img.shields.io/badge/Codex-build-b45309?labelColor=1f2937)](#-codex)
[![Antigravity build](https://img.shields.io/badge/Antigravity-build-b45309?labelColor=1f2937)](#-antigravity)

[Install](#-install) · [Daily use](#-using-it-day-to-day) · [Skill catalog](SKILLS_INDEX.md) · [Changelog](CHANGELOG.md)

</div>

```text
/plugin marketplace add matis-dev/m-skills
/plugin install m-skills@m-skills
```

**A plugin for full-stack developers who use Claude to do their actual work.** It gives the everyday loop — brainstorm, plan, build, review, write it down — a fixed shape, so the model stops improvising the process and you stop re-typing the same instructions.

**The M is for modular.** You invoke an **architect** — one of 17 skills that own a stage of the work. The architect is a short spine: its constraints, its modes, its procedure. Everything else it might need is a **module** or a **reference file** it loads *on demand*, once it knows what this particular run is. A `decompose` run never reads the PRD sections. A design polish never reads the threat model. → [Architects and modules](#-architects-and-modules)

Two things fall out of that:

- **The always-loaded floor fell from 3,660 lines to 2,240** — a 39% cut in what gets read before the skill has decided anything, measured across V4.0's 16 architects. Narrow runs land well under the old cost: a `search-optimization-architect` technical pass is 222 lines against 332; a `design-architect` polish is 144 against 153.
- **One source of truth per rule.** The change-propagation protocol used to be written three times and the OWASP sink model three times, in files that had drifted apart. Each is now one module every architect loads, so a rule has one home instead of three copies that disagree — the bigger of the two wins. It also changes what a run reads, in both directions: a run that genuinely needs three modules reads more than the old monolith did, and gets the complete shared treatment where it used to get an abbreviated local copy. The numbers, up and down: [§ What a run actually loads](#what-a-run-actually-loads).

Nothing here is tied to a specific project. Every command, framework, and convention is resolved at runtime, so the same skills work in any repo.

### The five commands that are the whole point

Run them in order, one feature at a time. This is 90% of daily use:

| # | Feature stage | Command |
|---|---|---|
| 1 | **Brainstorm** it | `/m-skills:brainstorming-planner` |
| 2 | **Plan** it | `/m-skills:planning-architect` |
| 3 | **Implement** it | `/m-skills:implementing-architect` |
| 4 | **Code review** it | `/m-skills:code-review-architect` |
| 5 | **Document** it | `/m-skills:rolling-history` |

Then you run `git` yourself — the pack never does.

**Everything else is optional and exists for when you hit the thing it's for.** Design work, test strategy, a bug you can't find, a plan too big to ship in one go, docs that have drifted, a release, dependency upkeep — there's a skill for each, and you can ignore all of them until the day you need one. → [Which command do I want?](#which-command-do-i-want)

**Two sections get you going: [Install](#-install) and [Using it, day to day](#-using-it-day-to-day).** Everything after them is detail — read it when you need it, not now.

> **Agent asked to "set up the skills" / "install the template" in a project?** [§ Installation Task](#-installation-task-agent-instructions) is the job.
> **Want to know what each skill does?** [SKILLS_INDEX.md](SKILLS_INDEX.md).

---

## ⚡ Install

```
/plugin marketplace add matis-dev/m-skills
/plugin install m-skills@m-skills
```

That's the whole install — nothing to clone, nothing to copy. It pulls from [github.com/matis-dev/m-skills](https://github.com/matis-dev/m-skills); the full URL works in place of the shorthand, as does a local path if you're running your own fork.

Prefer the terminal? `claude plugin marketplace add matis-dev/m-skills && claude plugin install m-skills@m-skills` does the same thing, and `/plugin update m-skills` (or `claude plugin update m-skills`) picks up new versions later.

Every skill is now a command, in every project:

```
The everyday five:
/m-skills:brainstorming-planner   /m-skills:planning-architect
/m-skills:implementing-architect  /m-skills:code-review-architect
/m-skills:rolling-history

There when you need them:
/m-skills:design-architect        /m-skills:testing-architect
/m-skills:documentation-architect /m-skills:product-architect
/m-skills:debugging-architect     /m-skills:deployment-architect
/m-skills:maintenance-architect   /m-skills:security-architect
/m-skills:accessibility-architect /m-skills:search-optimization-architect
/m-skills:marketing-architect
```

Plus 17 **route commands** — `/m-skills:decompose`, `/m-skills:rollback`, `/m-skills:code-review-architect-uncommitted` and so on — for when you already know which direction you want and don't need the architect to ask. → [§ Skipping the mode question](#skipping-the-mode-question)

They install at user scope, so they're in every project you open — no per-project copying.

**The guards need Claude Code or Cowork.** In claude.ai chat the skills load but no hook runs, so nothing denies a git write there. What the hooks read and write: [§ What runs on your machine](#-what-runs-on-your-machine).

**Check that it actually landed there.** The CLI prints the scope it *intended*; the record on disk is what the runtime uses, and the two can disagree if a previous install left stale state behind:

```bash
claude plugin list          # expect: Scope: user · Status: ✔ enabled
```

The symptom of a bad install is specific and confusing: **the command appears in the `/` menu and is selectable, but running it returns `Unknown command`.** That means the plugin is bound to one directory. Read the record, which is the authority:

```bash
python3 -c "import json;print(json.load(open('$HOME/.claude/plugins/installed_plugins.json'))['plugins']['m-skills@m-skills'])"
```

`"scope": "user"` with **no `projectPath`** is correct. A `projectPath` means it is local to that one project — `cd` there, remove it, and reinstall from anywhere:

```bash
cd <the projectPath it names>
claude plugin uninstall m-skills --scope local
claude plugin install m-skills@m-skills --scope user
```

Two things that are easy to lose an hour to: `uninstall` accepts `--scope` even though `--help` does not list it, and *local* scope resolves relative to your **current** directory — so the uninstall only works from inside the project it is bound to.

**There is no configuration step.** Open a project and the skills work — they read the stack from your lockfile, manifest, and CI config. The first session offers to save what it found to `.claude/PROJECT-PROFILE.md` so nothing has to be re-detected later; decline and everything still works. That file fills in gradually, a section at a time, as you actually use each skill — it is never a form to sit down and complete. → [§ Setting itself up](#-setting-itself-up)

**Adding the pack to a project that already exists? Run `/m-skills:onboard` once, first.** It writes that profile from the repo in one sitting and adopts the docs already there, so `rolling-history` and `documentation-architect` work from their first run instead of asking.

> **Namespacing needs Claude Code ≥ 2.1.216** to autocomplete as `/m-skills:<name>`. On older versions the plugin installs and works, but the menu shows the bare `/<name>` form. `claude --version` to check.

**Only want it in one project?** Clone the repo and copy `skills/` → `<project>/.claude/skills/`, then drop the `m-skills:` prefix from every command. Worth it only when a project needs a modified copy — project skills silently override bundled ones of the same name, which the plugin route can't do. One caveat: the [route commands](#skipping-the-mode-question) resolve their architect through `${CLAUDE_PLUGIN_ROOT}`, which doesn't exist in copy mode — copying `commands/` → `<project>/.claude/commands/` gives you the right slash names, but you'll need to rewrite those paths to `.claude/skills/…` inside each file. The plugin route is the supported one.

---

## 🔄 Using it, day to day

You name a skill, it runs that one stage and stops. Nothing chains itself, and nothing touches git.

Commands below use the plugin form — in copy mode, drop the `m-skills:` prefix.

### Which command do I want?

**The everyday loop — one feature, in order.** If you only ever use these five, the pack has done its job.

| # | Situation | Command |
|---|---|---|
| 1 | Idea needs pressure-testing | `/m-skills:brainstorming-planner` → emits a Deep-Dive Execution Prompt |
| 2 | Prompt (or a request) needs a plan | `/m-skills:planning-architect` → fixed-shape plan, real commands, confirmation gate |
| 3 | Plan approved, build it | `/m-skills:implementing-architect` → gates + propagation protocols, stops on visual diffs |
| 4 | Read before staging | `/m-skills:code-review-architect` → one 0–100 score, writes no code |
| 5 | Feature done, write it down | `/m-skills:rolling-history` → changelog, the version bumped once per release, commit brief as text |

**The rest — reach for one when you hit the thing it's for.** No order, no obligation.

| Situation | Command |
|---|---|
| Starting out, new project or existing | `/m-skills:kickoff` → looks first: a new repo gets what to build, first slice, foundational decisions routed to their owners, a decisions log offered; an existing one is onboarded, then steered to the next run |
| First run in a project that already exists | `/m-skills:onboard` → profile written from the repo, existing docs adopted as targets, changelog baseline and decisions log offered |
| Screen or component to design | `/m-skills:design-architect` → visitor mode, direction brief (structure · palette · type · signature moment), craft floor, refuse list |
| Tests to add or upgrade | `/m-skills:testing-architect` |
| Untrusted input, auth, secrets, or an advisory | `/m-skills:security-architect` → trust boundaries at plan time, the fix and its regression test after |
| Is the project as written secure? | `/m-skills:security-audit` (a bare `/m-skills:security-architect` offers it first) → whole-repo audit: boundary map, sinks traced to entry points, findings by reachability, writes nothing |
| Modal, menu, drag, async status, or an axe log | `/m-skills:accessibility-architect` → the accessible contract before it's built, WCAG 2.2 AA by default |
| Something is broken | `/m-skills:debugging-architect <symptom>` → reproduce, narrow, one hypothesis at a time, regression test before the fix |
| Plan is too big to ship in one go | `/m-skills:product-architect — decompose` → vertical slices, INVEST, acceptance criteria |
| PRD, product brief, or research plan needed | `/m-skills:product-architect — prd \| brief \| research` |
| README, guide, or API reference to write or fix | `/m-skills:documentation-architect` → reader + doc type, runnable examples, drift check |
| Ready to ship | `/m-skills:deployment-architect <env>` → runbook you paste, rollback plan first, post-deploy checks |
| Upkeep, advisories, upgrades | `/m-skills:maintenance-architect` → triaged by reachability, batched so a break is attributable |
| Site should be cited by AI search, not just ranked | `/m-skills:search-optimization-architect` → evidence-tiered audit, retrieval-shaped content, honest measurement |
| Built it, nobody knows about it | `/m-skills:marketing-architect` → positioning first, then where it goes and what that place demands |
| Fast feedback mid-work | `bash <skills>/implementing-architect/check-quality.sh` |

`guidelines-meta` is never invoked alone — every other skill opens by loading it.

### Skipping the mode question

Several architects branch. `/m-skills:product-architect` opens by reading its mode table and working out whether this run is a decompose, a PRD, a brief, or a research plan — which is exactly what you want when the direction is undecided, and pure friction when it isn't.

**Route commands are the second door.** Each one pre-selects a route and starts there. No mode question, no modifier to type.

| Instead of | Type | Runs |
|---|---|---|
| `/m-skills:brainstorming-planner kickoff` | `/m-skills:kickoff` | greenfield — what to build, first slice, decisions routed to their owners; on an existing repo it runs onboard instead |
| `/m-skills:documentation-architect — onboard` | `/m-skills:onboard` | existing project, first run — profile from the repo, docs adopted, nothing rewritten |
| `/m-skills:product-architect — decompose` | `/m-skills:decompose` | vertical slices with acceptance criteria |
| `/m-skills:product-architect — prd` | `/m-skills:prd` | a durable spec |
| `/m-skills:product-architect — brief` | `/m-skills:brief` | one page: north star and anti-goals |
| `/m-skills:security-architect <x> — model` | `/m-skills:threat-model` | trust boundaries, read-only, before it's built |
| `/m-skills:security-architect — audit` | `/m-skills:security-audit` | the whole codebase at `HEAD`, findings by reachability, writes nothing |
| `/m-skills:accessibility-architect <x> — audit` | `/m-skills:a11y-audit` | WCAG 2.2 AA read with what wasn't tested stated |
| `/m-skills:design-architect <x> — audit` | `/m-skills:ui-audit` | brief or stamp present, craft floor + refuse list, `path:line`, writes nothing |
| `/m-skills:design-architect <x> — redesign` | `/m-skills:redesign` | replace the visual world, keep the product truth |
| `/m-skills:code-review-architect` (branch or PR) | `/m-skills:code-review-architect-uncommitted` | `git diff HEAD` only — staged + unstaged, gates off by default |
| `/m-skills:documentation-architect — audit` | `/m-skills:docs-audit` | friction log against the code, read-only |
| `/m-skills:documentation-architect — release-notes` | `/m-skills:release-notes` | user-facing notes, migration guide per break |
| `/m-skills:search-optimization-architect — audit` | `/m-skills:seo-audit` | tier-ordered, verified against fetched bytes |
| `/m-skills:marketing-architect — spread` | `/m-skills:spread` | funnel floor, then where it goes; drafts, never sends |
| `/m-skills:maintenance-architect — advisories only` | `/m-skills:advisories` | advisories triaged by reachability, batched |
| `/m-skills:deployment-architect — roll back` | `/m-skills:rollback` | restore first, resolved command, cause last |

**A route command narrows the route, never the discipline.** Constraints, guardrails, the git guards, and the pre-emit sweep all still apply. The architects are unchanged and still take modifiers longhand; this is an extra door into the same room.

One command pre-applies a modifier: `/m-skills:code-review-architect-uncommitted` starts in `skip gates`, because a mid-work read of the working tree is not a merge gate. It is not *silent* about it — the skipped battery is named in every run's output per §19, and `run gates` restores it. No other route command lowers the bar, and none of them lowers it quietly.

Routes deliberately left out: `security → harden`, `a11y → spec | build`, `docs → generate`, `design → polish`. Those are reached by *citation* from `planning-architect` and `implementing-architect` mid-run, not typed at a prompt — a command for them would sit in the menu and never be picked.

### The whole flow, in one picture

```mermaid
flowchart TD
    S1([Raw idea]):::entry --> BP
    S2([Empty repo]):::entry -- "kickoff mode" --> BP
    S3([Plan or story in hand]):::entry --> PA
    S4([Something is broken]):::entry --> DBG
    S5([Upkeep cadence]):::entry --> MNT
    S6([Brief, PRD, or research needed]):::entry -- "upstream modes" --> PROD

    subgraph PIPE["You trigger every stage &mdash; Claude never starts one"]
        BP["<b>/brainstorming-planner</b><br/>pressure-tests the idea<br/><i>out:</i> Deep-Dive Execution Prompt"]
        PA["<b>/planning-architect</b><br/>fixed-shape plan, real commands<br/><i>out:</i> plan + confirmation gate"]
        IA["<b>/implementing-architect</b><br/>gates in order + propagation protocols<br/><i>out:</i> code, left unstaged"]
        VIS["<b>Manual visual review</b><br/>you open the report, you run the update"]
        CR["<b>/code-review-architect</b><br/>one 0-100 score, writes no code<br/><i>out:</i> findings"]
        RH["<b>/rolling-history</b><br/><i>out:</i> changelog + commit brief as text"]
        GIT["<b>You run git</b><br/>stage · commit · push"]
        DEP["<b>/deployment-architect</b><br/>readiness gate, rollback plan first<br/><i>out:</i> runbook you run"]
        PROD["<b>/product-architect</b><br/>cuts the plan into shippable slices<br/><i>out:</i> INVEST slices + acceptance criteria"]

        BP --> PA --> IA --> VIS --> CR
        PA -- "too big for one session" --> PROD
        PROD -- "one slice at a time" --> IA
        CR -- "fix the findings" --> IA
        CR --> RH --> GIT --> DEP
    end

    DBG["<b>/debugging-architect</b><br/>reproduce → narrow → one hypothesis at a time<br/>regression test before the fix"]
    MNT["<b>/maintenance-architect</b><br/>advisories by reachability<br/>batched upgrades"]

    DBG -- "cause found" --> IA
    MNT -- "verify upgrade" --> IA

    PA -.-> CITE
    IA -.-> CITE
    CR -.-> CITE
    subgraph KNOW["Knowledge skills &mdash; also auto-loaded when the work is design-, test-, docs-, security-, or a11y-shaped"]
        CITE{{"cited at plan,<br/>implement, review"}}
        CITE -.-> DES["<b>/design-architect</b><br/>visitor mode · direction brief · craft floor · refuse list"]
        CITE -.-> TST["<b>/testing-architect</b><br/>layers · placement · green-but-lying traps"]
        CITE -.-> DOC["<b>/documentation-architect</b><br/>reader &amp; doc type · runnable examples · drift"]
        CITE -.-> SEC["<b>/security-architect</b><br/>trust boundaries · secure sinks · the fix + its test"]
        CITE -.-> A11Y["<b>/accessibility-architect</b><br/>accessible contract · focus architecture · WCAG 2.2"]
    end

    RH -. "doc needs an edit" .-> DOC

    subgraph MODS["Modules &mdash; one home per rule, read only when a run reaches them"]
        MOD{{"9 shared modules"}}
        MOD -.-> MW["<b>propagation</b> · <b>threat-model</b> · <b>gate-battery</b><br/><i>what a green pipeline cannot prove</i>"]
        MOD -.-> MF["<b>craft-floor</b> · <b>operability-floor</b> · <b>writing-floor</b><br/><i>the floors a surface cannot fall below</i>"]
        MOD -.-> MR["<b>findings</b> · <b>evidence</b> · <b>handover</b><br/><i>how a result is reported and handed over</i>"]
    end

    PIPE -.-> MOD
    KNOW -.-> MOD

    GM["<b>guidelines-meta</b><br/>never invoked alone — every skill here opens by loading it"]
    GM -.-> PIPE

    classDef entry fill:#fef3c7,stroke:#b45309,color:#1f2937
    classDef stage fill:#dbeafe,stroke:#1d4ed8,color:#1f2937
    classDef manual fill:#fee2e2,stroke:#b91c1c,color:#1f2937
    classDef know fill:#ede9fe,stroke:#6d28d9,color:#1f2937
    classDef aside fill:#dcfce7,stroke:#15803d,color:#1f2937
    classDef meta fill:#f1f5f9,stroke:#475569,color:#1f2937
    classDef mod fill:#fff7ed,stroke:#c2410c,color:#1f2937
    class BP,PA,PROD,IA,CR,RH,DEP stage
    class VIS,GIT manual
    class DES,TST,DOC,SEC,A11Y,CITE know
    class DBG,MNT aside
    class GM meta
    class MOD,MW,MF,MR mod
    style PIPE fill:#f8fafc,stroke:#94a3b8,color:#334155
    style KNOW fill:#faf5ff,stroke:#a78bfa,color:#334155
    style MODS fill:#fffbeb,stroke:#fb923c,color:#334155
```

**Reading it:** solid arrows are steps *you* fire; dotted arrows are things loaded for you. The two red boxes are what the pack deliberately refuses to automate — **visual review** and **git** are yours, always. `debugging-architect` is entered from any stage, not only from the start, and `maintenance-architect` runs on a cadence rather than on discovery. The orange tier is the modular half: no architect carries those rules itself, and no run reads a module it does not reach.

### Or just say it in your own words

The verbose prompts you've been pasting still work verbatim — but each maps to a command plus a plain-language modifier. Modifiers are interpreted per **Guidelines §19**, so the same phrase means the same thing in every skill.

**You no longer have to know the command.** Describe what you want in your own words and Claude offers the match — *"This looks like a `planning-architect` job — plan it before any code goes in. Run it?"* — as a question you answer, not an action it takes. Where the request genuinely sits between two skills, you get both as options instead of a guess. The table below stays the reference; it is no longer the price of entry.

**Why it offers instead of simply running it.** The eleven pipeline skills carry `disable-model-invocation: true`, which keeps them out of Claude's skill roster altogether — it cannot start one on a hunch. Removing that flag was considered and rejected: it would let a passing *"yeah, ship it"* open a deployment readiness pass, or an offhand *"this is broken"* start a full diagnostic, and an ambiguous sentence could match three skills with no way to choose between them. Offering costs none of that. **The question is the gate** — nothing runs until you pick — so the protection is identical and the only thing removed is the part that never protected anything: having to remember the name. → [Suggesting a skill](#suggesting-a-skill) to turn it off.

| What you used to paste | Now |
|---|---|
| "Please use /brainstorming-planner skill to help me come up with a clear instruction…" | `/m-skills:brainstorming-planner <the idea>` |
| "This is a brand-new empty project, please use /brainstorming-planner kickoff to guide the initial setup" | `/m-skills:kickoff` |
| "Here is the prompt from brainstorming, please make an implementation PLAN for it" | `/m-skills:planning-architect <prompt>` |
| "This plan is too big to ship in one go, please DECOMPOSE it into vertical slices" | `/m-skills:product-architect — decompose` |
| "PROCEED and IMPLEMENT it… but wait with the testing before I confirm" | `/m-skills:implementing-architect <plan> — tests later` |
| "Please take this story and IMPLEMENT it" | `/m-skills:implementing-architect <story>` |
| "Please FIX the findings" | `/m-skills:implementing-architect — fix the findings` |
| "CODE REVIEW of uncommitted changes… Skip testing, I just finished it in the other session" | `/m-skills:code-review-architect — skip gates` |
| "Make sure CHECK QUALITY runs green… coverage stays above 80… e2e passes" | `/m-skills:testing-architect — make gates green, hold coverage at 80` |
| "Please use /design-architect to review the UI and audit this screen against the craft floor" | `/m-skills:design-architect <target> — audit` |
| "Can you threat model this new endpoint and check for authentication or injection risks?" | `/m-skills:security-architect <feature> — model` |
| "Please fix the SQL injection vulnerability found in review and add a regression test" | `/m-skills:security-architect <finding> — remediate` |
| "Check the whole project for security vulnerabilities" | `/m-skills:security-audit` |
| "Please audit this modal component to ensure it complies with WCAG 2.2 AA standards" | `/m-skills:accessibility-architect <screen> — audit` |
| "Here is the axe scan log with accessibility violations, please fix and remediate them" | `/m-skills:accessibility-architect <log> — remediate` |
| "The login API is failing with a 500 error, please REPRODUCE and DEBUG the root cause" | `/m-skills:debugging-architect <symptom>` |
| "This test is failing intermittently on CI, please investigate why it's flaky" | `/m-skills:debugging-architect <test> — flaky` |
| "We have high-severity security advisories from the package audit, please upgrade what's vulnerable" | `/m-skills:maintenance-architect — advisories only` |
| "The README setup instructions are out of date and broken, please audit the documentation" | `/m-skills:documentation-architect — audit` |
| "Please write a complete API reference with runnable examples for this module" | `/m-skills:documentation-architect <module> — reference` |
| "Please check if the release is safe for production" | `/m-skills:deployment-architect prod` — it never deploys; you get the runbook either way |
| "Production is throwing errors after the deploy, please ROLL BACK to the previous version" | `/m-skills:deployment-architect — roll back` → the resolved rollback command, for you to run |
| "Please audit our site content so AI search and answer engines can properly cite our pages" | `/m-skills:search-optimization-architect — audit` |
| "This repo is finished — where do I post it so people actually find it?" | `/m-skills:marketing-architect — spread` → it drafts the posts; you send them |
| "Run /rolling-history, skip the tests, already handled" | `/m-skills:rolling-history — skip gates` |

**The modifier contract:** a modifier narrows scope, never the honesty bar. "Skip gates" means the output says *"gates not run this session; reported green by the user"* — it never prints a ✅ nobody observed. And no phrasing unlocks git: "ship it", "commit it", "just push" all still stop at unstaged files.

---

## 🧩 Architects and modules

Three tiers. Which tier a piece of guidance belongs to is decided by one question: **does every invocation of the owning skill need it?**

| Tier | What it is | How many | Loaded |
|---|---|---|---|
| **Architects** | the skills you invoke — they own a stage of the work and carry its constraints | 17 | on invocation |
| **Modules** | a block two or more architects would otherwise each restate | 9 | when an architect names one |
| **References** | material one architect or module needs in *some* runs — a mode's procedure, an evidence table, an output template | 59 files | when the run reaches it |

A module is addressed **by name** (`module-propagation`), because a name is the only identifier that resolves identically in a plugin install and a copied one. A reference is a plain markdown file inside its architect's own directory, read with the Read tool.

**What never leaves an architect's `SKILL.md`:** its Operational Constraints, its mode table, and its before-emitting checklist. That is deliberate. This pack's own history is a record of rules that failed to bind because they were only prose the model had to be holding — which is why the strictest ones are hooks now. A constraint moved into a file that is sometimes not read is a constraint that sometimes does not apply, so constraints stay put and only reference material moves.

### The module catalog

| Module | What it owns | Architects that load it |
|---|---|---|
| `module-propagation` | Protocols A/B/C — the mirror sites a green pipeline cannot catch when shared shape, a public API, or an external origin changes | planning · implementing · code-review · debugging · deployment · security |
| `module-threat-model` | OWASP Top 10:2025 mapped to sink shapes, trust boundaries, secure construction, the review sweep, triage, regression targets | security · code-review · testing · planning · implementing · maintenance |
| `module-gate-battery` | The gate order and one-batch rule, the result table, the green-but-lying traps, the manual stop on a visual diff | implementing · testing · code-review · deployment · maintenance · debugging |
| `module-craft-floor` | Contrast, spacing, type, depth, motion, states, targets, browser surfaces, copy, responsive range, token discipline | design · code-review · accessibility · maintenance · search-optimization |
| `module-operability-floor` | Native-first construction, the ARIA contract, focus management, live regions — the half no scanner sees | accessibility · design · code-review · testing · planning · implementing |
| `module-findings` | The finding shape, the ≥80 confidence gate, the false-positive list, severities, banded verdicts | code-review · security · accessibility · documentation · search-optimization · maintenance · debugging |
| `module-evidence` | Never invent an identifier; every number sourced or labelled; the dated evidence-base format | security · accessibility · search-optimization · product · documentation · marketing |
| `module-handover` | The runbook shape, *what it does / how you know it worked*, and the short forms for commits, reverts, rollbacks | deployment · security · product · rolling-history · maintenance · debugging · marketing |
| `module-writing-floor` | The floor for any document a project ships, plus the refuse list of doc slop and the prose tells that read as machine-written | documentation · product · search-optimization · rolling-history · deployment · marketing |

Modules are hidden from the `/` menu (`user-invocable: false`) — you never invoke one directly. They point at each other freely but **never load each other**: one level of composition, so there is no load order to debug.

### What a run actually loads

Measured, in lines, by adding up the files each invocation reads. Honest in both directions:

| Invocation | Before | Now |
|---|---|---|
| `search-optimization-architect` — technical pass | 332 | **222** |
| `design-architect` — polish | 153 | **144** |
| `security-architect` — model | 187 | **179** |
| `product-architect` — decompose | 216 | **225** |
| `security-architect` — remediate | 187 | **202** |
| `debugging-architect` — flaky | 209 | **266** |
| `implementing-architect` — change touching shared shape | 194 | **283** |
| `deployment-architect` — prod release | 325 | **372** |
| `code-review-architect` — diff with shared shape *and* a security sink | 318 | **636** |

The bottom rows are the honest half. They go up because the module carries the *full* treatment where the architect previously carried an abbreviated copy — `code-review-architect`'s old security pass was 62 lines against the shared model's fuller one. That run now costs more and is better; it is not a saving and is not sold as one. What is unambiguously smaller is the floor: **2,240 lines of architect spine, down from 3,660**, and no run pays for a mode it did not pick.

---

## 🔒 The non-negotiables

These hold in every skill, in every project:

1. **No git automation.** Claude runs **no git command that writes** — staging, committing, pushing, branching, tagging, merging, pulling, fetching, rebasing, stashing, `--no-verify`, force ops, all of it — and no `gh` command that publishes. Files stay unstaged, even when you say "ship it"; you get the exact command to paste. Read-only git stays fully open (`status`, `diff`, `log`, `show`, `blame`, and the listing forms), because reviewing a branch is built on it.
2. **No auto-updating golden files or visual baselines.** The diff gets surfaced with its report path; the update command is yours.
3. **Tests ship with the code.** No "tests TBD".
4. **Honest output.** Every number, path, and command is one that was read or run. A placeholder beats a plausible invention.
5. **Bounded verification.** Build → one batched inspection → one fix batch → at most one confirm round → stop.
6. **Never weaken a test to get it green.**

---

## 💻 What runs on your machine

**Every hook is a bash script in `scripts/`, run from `${CLAUDE_PLUGIN_ROOT}`.** None of them makes a network call, downloads a package, or sends data anywhere.

**What the hooks read:** the tool call they are checking; your project's manifests, lockfiles, CI config, and `.claude/` folder, to resolve commands; `.claude/settings.json` and your user `settings.json`, to see whether the Bash sandbox is on; and the *names* git reports for `.env` files — never their contents — to find a committed secret.

**What the hooks write:**

| Path | Written by | When |
|---|---|---|
| `~/.claude/m-skills/picks.log` | `enforce-picks.sh` | each time you pick a gated skill in the picker — time, session, project path, skill, `loaded` or `NOT loaded` |
| `$TMPDIR/m-skills-<uid>/<session>/` (`/tmp` when `TMPDIR` is unset) | several hooks | once-per-session markers, so an advisory or the gate preamble fires once. Kept at mode 700 and used only when you own it; if another account owns the name, the snapshot-update guard runs uncached and the advisories, gate preamble, and pick check stay silent |
| `.claude/PROJECT-PROFILE.md` | `profile-bootstrap.sh` | only with `M_SKILLS_AUTOPROFILE=1`; otherwise Claude offers the profile and writes it only when you say yes |

`~/.claude` is `$CLAUDE_CONFIG_DIR` when that is set.

**What the skills fetch:** two skills have Claude request web pages. `search-optimization-architect` fetches the pages you ask it to audit with `curl`, the way a crawler sees them; `deployment-architect` checks your deployed app's health endpoint after you report that a deploy landed. Those requests are read-only and send none of your code or project data. If you agree to measure AI visibility through Claude Code, `search-optimization-architect` also runs your prompt set in separate `claude -p` sessions, which search the web and open whatever pages they pick. Those sessions send your prompts and use your Claude quota.

**What they never change: your settings.** When real `.env` files sit in an ignored path and the Bash sandbox is off, the bootstrap has Claude *offer* a `permissions.deny` and sandbox block, once. Nothing is merged into `.claude/settings.json` unless you agree. → [§ Enforcement](#enforcement-the-rules-that-are-no-longer-advice)

**Where the hooks run: Claude Code and Cowork.** claude.ai chat loads the skills and route commands but runs no hook, so there the guards above are rules the model follows, not checks that deny the call. Use Claude Code when the guards matter.

---

## 🪐 Antigravity

**The same pack runs in Google Antigravity, built from this tree.** Nothing is forked: a build script writes a Marketplace-ready Antigravity plugin from `skills/`, `commands/`, and the three guards, so a rule changed here reaches every host. The one exception is `guidelines-meta`: to fit Antigravity's 24 KB cap, the build swaps §9, §10, and §17's picker rules for short summaries written in `scripts/build-antigravity.sh`, so edit those alongside the source. Commands appear as `/planning-architect`, `/decompose` in the Antigravity App and IDE, and as `/m-skills:planning-architect`, `/m-skills:decompose` in the `agy` CLI.

```bash
bash scripts/build-antigravity.sh                         # writes dist/antigravity/m-skills/
agy plugin validate --strict dist/antigravity/m-skills    # expect 0 errors, 0 warnings
agy plugin install ./dist/antigravity/m-skills            # user-wide (~/.gemini/config/plugins/)
```

For a single project instead of every project, copy `dist/antigravity/m-skills` into `<your-project>/.agents/plugins/`. Replace any pre-build `m-skills` copy in `~/.gemini/config/plugins/` first: a raw copy of `main` keeps its hooks in `hooks/hooks.json` (where Antigravity never looks) and leaves `guidelines-meta/SKILL.md` above Antigravity's 24 KB skill body cap.

**What is enforced where:**

| Rule | `agy` CLI | Antigravity App / IDE (2.0+) |
|---|---|---|
| No git writes, no snapshot updates (§9, §10) | denied by a hook + rule | denied by a hook where active + always-on rule |
| No reading or writing secret files (including `grep_search` `Includes` globs) | denied by a hook + rule | denied by a hook where active + always-on rule |
| No publishing or deploying | denied by a hook + rule | denied by a hook where active + always-on rule |
| Pipeline skills start only when you invoke or pick them | enforced (`disable-model-invocation` + rule) | enforced (`disable-model-invocation` + rule) |

Older IDE builds ([IDE 2.1.1, August 2026](https://discuss.ai.google.dev/t/do-antigravity-ide-2-0-actually-execute-plugin-hooks-pretooluse-posttooluse-or-is-that-cli-only-right-now/176814)) ran no hooks at all, so `rules/m-skills-guards.md` (`always_on`) ships every guard in full as the backstop. Antigravity 2.0 and `agy 1.4+` document and run `PreToolUse` hooks across CLI, App, and IDE.

**On Windows.** Antigravity runs each hook through `cmd /c`. Older `agy` releases blocked the guarded tool on any nonzero exit (while Antigravity 2.0 treats nonzero exits as fail-open), so the build ships `bash.cmd` at the plugin root: `cmd` finds it before any `bash` on `PATH`, starts Git Bash, and exits `0` whatever happens. Without it, `bash` lands on WSL's `C:\Windows\System32\bash.exe`, on nothing, or on a blocked binary. It checks `Program Files\Git`, then `%LOCALAPPDATA%\Programs\Git`, then next to `git.exe` on `PATH` (or `setx M_SKILLS_BASH "D:\tools\PortableGit\bin\bash.exe"`). When none is found, the hook steps aside and logs one line to `%USERPROFILE%\.claude\m-skills\guards.log`. To disable the hooks outright, set `"enabled": false` in the plugin's `hooks.json` (or `touch .claude/.m-skills-no-guards` per project once bash runs).

**What is different from Claude Code:**

- **Route commands ship as skills.** Antigravity's validator accepts `commands/` with a warning and registers none of them at runtime, so the build converts each one into a user-only skill of the same name.
- **`guidelines-meta` splits §17 into `references/reply-protocol.md` at build time.** Antigravity caps each `SKILL.md` body at 24,000 bytes; the build extracts §17 with native `ask_question` syntax (`is_multi_select`, `(Recommended)`) and replaces §9/§10 with pointers to `rules/m-skills-guards.md` so §18, §19, and `Self-check` load intact.
- **Nothing runs at session start.** No automatic profile bootstrap, unfinished-run pointer, skill-suggestion hook, or session-wide adhd flag. In an existing repo, run `/onboard` (`/m-skills:onboard` in `agy` CLI).
- **No advisories, gate preamble, or pick-enforcement hook.** Selecting a gated skill in `ask_question` (`Approve → implementing-architect`) is authorised directly by `rules/m-skills-guards.md`.
- **Headless `agy -p` refuses shell commands it would prompt for**, so verify interactive guard prompts in a live session.

**When Antigravity changes.** `scripts/antigravity-adapt.sh` translates Antigravity's `PreToolUse` payload (verified through `agy 1.4.11` / Antigravity 2.0). If a future release renames a tool argument, the call goes through unchecked and `~/.claude/m-skills/guards.log` records the tool name (never the command or path), so a host update never stalls work. Update `scripts/antigravity-adapt.sh` and the `ag_*` builders in `tests/run-tests.sh` Section 7 together when that happens.

**Publish an Antigravity Marketplace release.** Like the Claude directory release, the Antigravity Marketplace expects `plugin.json` at the branch root, so `dist/antigravity/m-skills/` is published to an orphan `antigravity` branch through the sibling worktree `../m-skills-antigravity`. `scripts/release.sh` builds it, validates it with `agy plugin validate --strict`, and pushes it together with the Claude `release` branch. See [§ Claude directory release](#-claude-directory-release).

Submit the repository via https://antigravity.google/docs/marketplace and note in the submission form that the self-contained Antigravity plugin root lives on the `antigravity` branch.

---

## 🤖 Codex

**The same pack runs in OpenAI Codex, built from this tree.** A build script writes a Codex plugin from `skills/`, `commands/`, and the three guards. Skills keep their names but start with `$` instead of `/`: `$m-skills:planning-architect`, `$m-skills:decompose`.

```bash
bash scripts/build-codex.sh                        # writes dist/codex/m-skills/ and a one-entry marketplace beside it
codex plugin marketplace add "$(pwd)/dist/codex"   # once
codex plugin add m-skills@m-skills-local           # installs the plugin
```

**Then trust the hooks: start `codex`, type `/hooks`, and trust the m-skills entries.** Until you do, none of the guards runs, and Codex does not say so.

**After a rebuild, run `codex plugin add m-skills@m-skills-local` again.** Codex runs its own copy of the plugin, and the add command replaces it. It also trusts each hook by hash, so if the rebuild changed `hooks/hooks.json`, trust the hooks again in `/hooks`.

**What is enforced where:**

| Rule | Hooks trusted in `/hooks` | Not trusted yet |
|---|---|---|
| No git writes, no snapshot updates (§9, §10) | denied by a hook | text in guidelines-meta only |
| No reading or writing secret files | denied by a hook: shell reads by `guard-secrets.sh`, edits by `codex-adapt.sh` | text only |
| No publishing or deploying | denied by a hook | text only |
| Pipeline skills start only when you type them | enforced: `allow_implicit_invocation: false` hides them from the model | enforced, since this is not a hook |

**A hook that fails to start does not block the call.** Codex ran the tool anyway when a test hook exited 127. That is why every guard writes a deny for each failure it can detect, and every hook command runs from `$PLUGIN_ROOT`. Exit 2 is the exception: Codex reads it as a block, and bash exits 2 on a script it cannot parse. A script checked out with CRLF endings is one, so the build ships every script LF.

**On Windows, untested.** The hook commands start `bash` and name `$PLUGIN_ROOT`, and the Codex docs do not say which shell runs them there. If it is cmd or PowerShell, or `bash` resolves to WSL, the guards fail to start. Every tool still runs, but nothing is checked and `guards.log` stays empty. Codex offers a Windows-only `commandWindows` override for this, which m-skills does not set yet.

**What is different from Claude Code:**

- **Route commands ship as skills.** Codex plugins have no commands, so the build turns each one into a user-only skill of the same name.
- **No question picker outside Plan mode.** Skills ask in chat instead, with numbered options and the recommendation first.
- **Nothing runs at session start.** No profile bootstrap, no pointer to an unfinished run, no skill suggestions, no adhd flag. In a new project, run `$m-skills:onboard` yourself.
- **No advisories, no gate preamble, no pick check.** The skip-marker and shared-shape nudges, the resolved gate table injected when a skill starts, and the check that a picked skill was loaded are Claude Code only.
- **Opt-outs are unchanged.** `.claude/.m-skills-no-guards` in the project, or the same file in `~/.claude/`, still switches the guards off.

**When Codex changes.** The payload shapes were captured from codex-cli 0.159.0. Shell calls arrive in Claude Code's own shape, so the guards read them directly. `scripts/codex-adapt.sh` reads only `apply_patch`. If Codex renames that argument or adds a patch header, the adapter still checks every path it can read, lets the edit through, and writes a line naming what it could not read to `~/.claude/m-skills/guards.log`. Update the adapter and the `cx_*` payload builders in `tests/run-tests.sh` section 8 together.

---

## 📮 Claude directory release

**The Claude plugin directory follows a `release` branch, built from this tree.** Since 2026-11 the directory refuses, from an organization that is not Verified, hooks of every type: command hooks first, then prompt hooks too. So this edition ships no hooks. The git, outward-action, snapshot, and secret-file guards stay as rules written into every skill, and the self-hosted install, whose `hooks/hooks.json` on `main` keeps every hook, is the one that denies the call.

The directory also accepts, from such an organization, only Markdown, text, JSON, YAML, and images: no script or program, no file starting with `#!`, no package-manager config, and no `allowed-tools` entry beyond Read, Grep, Glob, and LS. So this edition ships no scripts at all. The build leaves `hooks/`, `scripts/`, and `check-quality.sh` behind.

It also refuses a new plugin from such an organization whose files other than images total more than 500 KiB (512,000 bytes; SVG counts). The build adds up the edition's text, refuses past the limit, and warns above 480,000 bytes so growth shows a release or two early. When it warns, shorten skills on `main`: every edition ships the same text.

```bash
bash scripts/build-claude.sh   # writes dist/claude/m-skills/; refuses to finish if the directory would refuse a file
```

**What changes on the way out.** Each step that ran a plugin script is rewritten as a step Claude does by hand: kickoff counts source files to tell greenfield from brownfield, and onboard sweeps the manifests, CI, and the env files git tracks, ignores, or once committed, then offers the deny rule and sandbox block. Each rewrite fails the build when its source text is gone, so an edit on `main` cannot slip a script call past it. Every line that says a hook or guard denies a call is rewritten to say this edition ships none, and the build refuses any such line left over. guidelines-meta's adhd paragraph is rewritten, because this edition has no SessionStart hook to read its flag file. `README.release.md` ships as the listing's `README.md`. Tests, the changelog, the templates, and every script stay on `main`.

**Proof the build holds.** Section 10 of `tests/run-tests.sh` plants each defect the build refuses (a program, a script, a `#!` line, a package-manager config, a NUL byte, text that is not UTF-8, three shapes of `allowed-tools`) in a copied tree and checks the refusal, and plants a file that pushes the text past 500 KiB. It plants a hooks folder, a manifest that declares hooks, and a line claiming a hook denies a call the same way. It also checks that no shipped skill or command names a script, and that the rewritten commands say this edition ships no scripts.

**Publish a release.** One command releases both hosts: it builds, validates, stages, commits, and pushes the `release` branch for the Claude directory and the `antigravity` branch for the Antigravity Marketplace. It runs git writes, so it is yours to fire from a terminal once `main` is ready:

```bash
bash scripts/release.sh --dry-run   # every check and both builds; prints what each branch would get, writes nothing
bash scripts/release.sh             # the same, then replaces each worktree's contents, commits, and pushes
```

Each worktree's contents are replaced rather than added to, so a file the build no longer ships leaves its branch too. The commits read `release: m-skills <version>` and `release: m-skills <version> (antigravity)`.

**It refuses before any git write** when:

- this checkout is not a clean `main` at its remote's tip;
- `plugin.json`, `marketplace.json`, and the newest `CHANGELOG.md` heading name different versions;
- a worktree is missing, dirty, off its branch, or not at its remote's tip;
- `claude` or `agy` is not installed;
- `tests/run-tests.sh` or either `--strict` validator fails;
- a branch's content would change under the version it already carries;
- a build holds a secret-shaped file such as `.env` or `id_rsa`.

Both branches are committed before either is pushed, so only a failed push can leave them out of step. When one does, the output names what landed and prints the command that finishes the rest. Without a terminal on stdin, only `--dry-run` runs. `M_SKILLS_RELEASE_NONINTERACTIVE=1` lifts that for unattended runs and the test suite, and the git guard denies any agent command that sets it.

**The script works on two worktrees beside this checkout.** On a fresh clone, where both branches already exist on GitHub, add them once:

```bash
git fetch origin
git worktree add ../m-skills-release release
git worktree add ../m-skills-antigravity antigravity
```

**In the developer portal, set Branch or tag to `release`.** A submission that is with a reviewer can't change its tracked branch, so validate `matis-dev/m-skills@release` before you submit.

---

## 📦 What's in here

| Path | What it is | Goes where |
|---|---|---|
| [`LICENSE`](LICENSE) | MIT — the license this pack ships under | stays put |
| [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) | License notices for the absorbed sources | stays put |
| `.claude-plugin/plugin.json` | Plugin manifest | stays put — read on install |
| `.claude-plugin/marketplace.json` | Single-plugin marketplace catalog | stays put — read by `/plugin marketplace add` |
| `hooks/hooks.json` | Wires all eleven hooks | stays put |
| `scripts/lib/hook-json.sh` | Shared hook plumbing — payload parsing, decision emitters, the opt-out check | stays put |
| `scripts/profile-bootstrap.sh` | Every session: flags env files git tracks, once committed, or doesn't ignore. Without a profile: detects the stack | stays put |
| `scripts/adhd-always-on.sh` | Applies the reply protocol session-wide when its flag is set | stays put |
| `scripts/resume-progress.sh` | Points a new or compacted context at `.claude/PROGRESS.md` when an implementing run didn't finish | stays put |
| `scripts/suggest-skills.sh` | Offers the gated pipeline skills: a paste line on a clear match, the picker when several compete | stays put |
| `scripts/guard-mutations.sh` | **Denies** git mutations, golden-file updates, catastrophic `rm`/`dd` | stays put |
| `scripts/guard-outward.sh` | **Denies** a deploy, publish, migration, infra apply, or `gh` write — you get a runbook instead | stays put |
| `scripts/guard-secrets.sh` | **Denies** reading or writing secret-bearing files; `.env.example` variants untouched | stays put |
| `scripts/skill-preamble.sh` | Injects the resolved gates, §9/§10/§15/§19, and the skill's composition map when a pack skill starts; resolves a route command to the architect it routes into, so the map is right and the preamble lands once | stays put |
| `scripts/warn-test-weakening.sh` | Flags a newly added `.skip` / `.only` in a test file | stays put |
| `scripts/advise-propagation.sh` | Prompts the Protocol A sweep when a shared-shape file is edited | stays put |
| `scripts/enforce-picks.sh` | Holds the turn open until a skill picked in the picker has its `SKILL.md` loaded; logs each pick to `~/.claude/m-skills/picks.log` | stays put |
| `scripts/build-antigravity.sh` | Builds the Antigravity plugin into `dist/antigravity/m-skills/` — see [§ Antigravity](#-antigravity) | stays put |
| `scripts/antigravity-adapt.sh` | Runs the three guards under Antigravity's hooks; ships only in the Antigravity build | stays put |
| `scripts/build-codex.sh` | Builds the Codex plugin into `dist/codex/m-skills/` — see [§ Codex](#-codex) | stays put |
| `scripts/release.sh` | Builds, validates, and pushes the `release` and `antigravity` branches in one run — see [§ Claude directory release](#-claude-directory-release) | stays put |
| `scripts/codex-adapt.sh` | Runs the secret-file guard over each path a Codex `apply_patch` touches; ships only in the Codex build | stays put |
| `scripts/build-claude.sh` | Builds the self-contained tree the Claude plugin directory follows into `dist/claude/m-skills/` — see [§ Claude directory release](#-claude-directory-release) | stays put |
| `README.release.md` | The short listing README; ships as `README.md` in the directory release | stays put |
| `README.antigravity.md` | The Antigravity Marketplace listing README; ships as `README.md` in the Antigravity build | stays put |
| `tests/run-tests.sh` | The pack's own test suite — no dependencies | stays put |
| `commands/*.md` | The 17 route commands — thin pre-routed entries into one architect's mode | plugin: stays put · copy-mode: → `<project>/.claude/commands/`, paths rewritten |
| `skills/<architect>/SKILL.md` | An architect's spine — constraints, modes, procedure | plugin: stays put · copy-mode: → `<project>/.claude/skills/` |
| `skills/module-*/` | The 9 shared modules, addressed by name | same |
| `skills/*/references/*.md` | On-demand material, read via `${CLAUDE_SKILL_DIR}` | same |
| `skills/guidelines-meta/PROJECT-PROFILE.template.md` | The profile the skills fill in as you work | → `<project>/.claude/PROJECT-PROFILE.md` |
| `skills/guidelines-meta/DECISIONS.template.md` | The decisions log kickoff or onboard offers: why the project is built as it is, rejected options included | → `<project>/DECISIONS.md`, only on a yes |
| `CLAUDE.template.md` | Always-on guards, loaded every session | → `<project>/CLAUDE.md` |
| `settings.template.json` | Permission allowlist + git denylist | → `<project>/.claude/settings.local.json` |
| `skills/implementing-architect/check-quality.sh` | Runnable gate pipeline (profile → conf → auto-detect) | ships inside `skills/` |
| `SKILLS_INDEX.md` | Architect and module catalog, pipeline diagram, provenance | reference |
| [`CHANGELOG.md`](CHANGELOG.md) | Release history, and the per-skill version notes that used to sit at the foot of each `SKILL.md` | reference |
| [`DECISIONS.md`](DECISIONS.md) | Why the pack is built the way it is, including the directions it rejected | reference |

The 17 architects: `guidelines-meta`, `brainstorming-planner`, `planning-architect`, `product-architect`, `design-architect`, `testing-architect`, `security-architect`, `accessibility-architect`, `implementing-architect`, `debugging-architect`, `code-review-architect`, `documentation-architect`, `rolling-history`, `deployment-architect`, `maintenance-architect`, `search-optimization-architect`, `marketing-architect`.

The 9 modules: `module-propagation`, `module-threat-model`, `module-gate-battery`, `module-craft-floor`, `module-operability-floor`, `module-findings`, `module-evidence`, `module-handover`, `module-writing-floor`.

The 17 route commands: `kickoff`, `onboard`, `decompose`, `prd`, `brief`, `threat-model`, `security-audit`, `a11y-audit`, `ui-audit`, `redesign`, `code-review-architect-uncommitted`, `docs-audit`, `release-notes`, `seo-audit`, `spread`, `advisories`, `rollback`. → [§ Skipping the mode question](#skipping-the-mode-question)

**Who invokes what** — pipeline stages are yours to trigger; knowledge skills load themselves when relevant:

| Skill | Invocation |
|---|---|
| `brainstorming-planner`, `planning-architect`, `product-architect`, `implementing-architect`, `debugging-architect`, `code-review-architect`, `rolling-history`, `deployment-architect`, `maintenance-architect`, `search-optimization-architect`, `marketing-architect` | `disable-model-invocation: true` — **you** trigger them. Claude still never *starts* one on its own; it [offers](#suggesting-a-skill) when your message clearly fits, and your pick is what starts it |
| `design-architect`, `testing-architect`, `documentation-architect`, `security-architect`, `accessibility-architect` | Both — you can call them, and Claude loads them when the work is design-, test-, docs-, security-, or accessibility-shaped |
| `guidelines-meta` | `user-invocable: false` — background knowledge, loaded by the other skills, hidden from the `/` menu |

---

## 🔧 Setting itself up

### The profile, filled as you go

**The profile is progressive, not a questionnaire.** It is never "finished", and a half-filled one is the normal state — most of it *cannot* be known at install time. A project with no UI has no design system; one that has never shipped has no rollback mechanism; an empty repo has no commit convention.

So each section is owned by the skill that needs it, and gets filled the first time that skill runs:

| Profile section | Owner | Filled when |
|---|---|---|
| Identity, Commands | SessionStart hook, or `/m-skills:onboard` | first session — auto-detected |
| Conventions | `implementing-architect` / `testing-architect` | first code or tests |
| Design | `design-architect` | first UI work |
| Security | `security-architect` | first untrusted input, authorization, or secret |
| Accessibility | `accessibility-architect` | first interactive surface, or first a11y gate run |
| Documentation Targets, Commit Convention, Deployment's Versioning scheme row | `rolling-history` | first changelog entry; the Versioning row at the first version bump |
| Documentation Standards | `documentation-architect` | first doc written or audited |
| Product Definition | `product-architect` | first time work is specified or sliced |
| Deployment, except the Versioning scheme row | `deployment-architect` | first deploy, or first "is this ready?" |
| Guardrails, Propagation Sites | any skill — chiefly `debugging-architect` | whenever something is learned the hard way |
| Packages *(monorepos)* | whichever skill first works in a package | resolved from the paths being touched |

A skill fills **only its own** section, in at most 3–4 questions, and never front-loads questions for work that isn't happening yet. The one exception is `/m-skills:onboard`, which you run to record every row the repo answers at once. An unknown row is `n-a`, `TODO`, `pending: <when>`, or `assumed: <value>` — never blank and never invented.

**On a brand-new project** the hook detects that there's nothing to detect (fewer than three source files, or an empty folder) and offers a conversation rather than a form. Claude opens its first reply with the one-liner, then answers whatever was actually asked — unless that first message already runs an `/m-skills:` command:

> *"No m-skills run here yet — `/m-skills:kickoff` works out what you're building and the first slice."*

**Kickoff Mode** is the greenfield entry point. It establishes what's being built and for whom, identifies the smallest genuinely useful slice, routes each foundational decision to the skill that owns it, defers everything else as `pending`, and ends with a plan for that first slice. Setup falls out of the conversation instead of preceding it.

Five questions maximum before it starts proposing — a wrong default is cheap to change on day one, and proposing-then-being-corrected beats interrogating someone into boredom. Greenfield rows get **decided**, not discovered, and `design-architect` on a project with no interface runs in **Establish** mode: it decides the visual world rather than matching one that doesn't exist.

Declining is a first-class outcome. If you'd rather just start coding, the owning skills ask when they actually need something.

**On an established project the order is investigate → then ask.** The hook sweeps for structural evidence — repo shape, where tests live and how many, styling and design-token files, deployment config (`Dockerfile`, `vercel.json`, `fly.toml`, `k8s/`, a CI workflow named deploy…), the env contract (`.env.example`), docs, commit config — and hands Claude pointers rather than conclusions. Claude then **opens those files** and fills everything the code answers.

Only what the repo genuinely cannot say gets asked, and it's a short list: intent, who's allowed to fire a production deploy, where production secrets live, the coverage bar the team wants, the rollback they'd actually perform. **Asking about something the repo already answers is treated as a defect** — as is writing `pending` on a row whose answer was sitting in an unopened file.

**To do it in one sitting, run `/m-skills:onboard`.** It is the same investigate-then-ask pass across every section, plus the docs. The docs already there are mapped as the targets `rolling-history` and `documentation-architect` read. The commit convention comes from config or `git log`. The questions only you can answer come as one batch of at most five. With no changelog, it offers one with a current-state baseline — past history stays in git, nothing is rebuilt from commit subjects. It edits no existing doc; drift it notices goes in the report.

**Secret files are checked first, every session, before anything is read.** The hook asks git — by file name, never opening a file — whether a real `.env` is tracked, was ever committed, or is not ignored. A tracked or once-committed one is raised as an emergency before Claude answers anything else: rotate the credentials, untrack with a command you run, and purge history only if you choose to. An unignored one gets the `.gitignore` lines offered. An ignored one, with the Bash sandbox off, gets the sandbox block from the Enforcement section offered once. This check runs whether or not a profile exists, because a `.env` committed next month matters more than any profile row.

| Situation | Behavior |
|---|---|
| A real `.env` tracked by git, or once committed | 🚨 Every session, profile or not: raised before anything else — rotate, untrack (you run it), never open the file |
| A real `.env` that git does not ignore | ⚠️ Every session: offers the `.gitignore` lines |
| Real `.env` files ignored, sandbox off | Offers the sandbox block once; `.claude/.m-skills-no-sandbox-hint` stops it |
| Profile already exists **and still true** | **Silent.** No output, no cost. |
| Profile exists but has drifted | Names the specific stale rows and offers to fix only those |
| Not a project directory | **Silent.** A folder with loose files and no project marker never gets nagged; a folder with nothing in it counts as a brand-new project. |
| `.claude/.m-skills-no-bootstrap` present | No profile offers, ever. The secret-file check still runs; `.m-skills-no-guards` is what mutes it. |
| Brand-new project | Opens the first reply with one line naming `/m-skills:kickoff` — never a questionnaire |
| Established project, no profile | Sweeps for structural evidence (~0.5s), Claude reads the files it points at; the first reply opens with one line naming `/m-skills:kickoff`, which sees the existing code, onboards it, and asks only the residue |

**It does not write files by default** — it proposes, you decide. `M_SKILLS_AUTOPROFILE=1` writes a draft instead; detected rows filled, everything else marked.

> **Why `SessionStart` and not install-time:** the `Setup` hook event only fires on `claude --init` / `--maintenance`, not on `/plugin install`. `SessionStart` is what actually runs when you open a project — and it's the right place anyway, since the plugin installs once while the profile is per-project and grows over months. The `Setup` event is wired to the same script so `claude --init` works in CI.

### Monorepos

A repo with several packages usually has several *stacks*. The hook enumerates workspace packages (pnpm / turbo / nx / lerna / npm-yarn workspaces / go.work) rather than just noting that a monorepo exists, and the profile carries a §Packages table for what differs. Skills then **resolve the package from the paths they're touching**, read its rows first, and fall back to the shared rows — with a change spanning packages taking the **union** of their constraints, not the loosest. If one package requires an a11y gate, a change touching it runs that gate even though its sibling has none.

### Enforcement: the rules that are no longer advice

Prose in a skill only binds while the model has that file in context. That was fine for
judgment calls and wrong for the pack's hardest rules: `guidelines-meta` §9 (run no git
command that writes) and §10 (never auto-accept a golden update) were restated across
10 skill files and enforced **nowhere** — `settings.template.json` is a template
you copy by hand, and its prefix matching cannot see inside `cd x && git commit`, `git -C .
push`, or a nested shell running `git add .` anyway.

Seven hooks close that gap. Three **guards** decide, three **advisories** inform, and one **check** holds the turn open.

| Hook | Event | Decision | Converts |
|---|---|---|---|
| `guard-mutations.sh` | `PreToolUse` · Bash/Monitor | **deny** | §9 git guards, §10 golden updates, plus `rm -rf /`-class commands |
| `guard-outward.sh` | `PreToolUse` · Bash/Monitor | **deny** | `deployment-architect` constraint 2 — deploy, publish, migrate, infra apply; plus `gh` writes (PRs, issues, releases, secrets) under §9 |
| `guard-secrets.sh` | `PreToolUse` · Read/Grep/Write/Edit/NotebookEdit/Bash/Monitor | **deny** | `security-architect` constraint 5 — reads and writes of `.env`, `*.pem`, `id_rsa`, … |
| `skill-preamble.sh` | `UserPromptExpansion` + `PostToolUse` · Skill | inject | the resolved gate table and §9/§10/§15/§19, so 17 skills stop re-deriving them |
| `warn-test-weakening.sh` | `PostToolUse` · Write/Edit | advise | the never-weaken rule — a **newly added** `.skip` / `.only` in a test file |
| `advise-propagation.sh` | `PostToolUse` · Write/Edit | advise | `implementing-architect` Protocol A, once per shared-shape file per session |
| `enforce-picks.sh` | `PostToolUse` · AskUserQuestion, Read/Bash + `Stop` | **hold once** | §17 — a skill picked in the sheet has its `SKILL.md` loaded before the turn ends; each pick logged `loaded` or `NOT loaded` |

Three properties are deliberate and worth knowing before you rely on them:

- **Your machine and your host never block your work.** A guard that cannot run — no JSON
  reader at all, or Antigravity or Codex renaming the argument it checks — lets the call
  through and writes one line to `~/.claude/m-skills/guards.log` (time, script, what was
  missing; never the command or path). A broken install, with `scripts/lib/hook-json.sh`
  missing, lets the call through too but logs nothing, since the logger lives in that
  file. The guards are a tripwire, not the security
  boundary (that is the sandbox, below), and a tripwire that blocks every call over a missing
  tool gets switched off entirely. Only a fault in m-skills itself, such as an unknown guard
  name, still denies. Advisories exit quietly.
- **Secret files are closed both ways; their examples stay open.** `guard-secrets.sh` denies
  reading and writing `.env`, keys, and credential files — through `Read`, `Grep`, or a shell
  command that names the path (`cat .env`, `source .env`, `--env-file=.env`, `open('.env')`,
  `cat .e*`). Every `.env.example` / `.sample` / `.template` stays open in both directions,
  because `guidelines-meta` §5, `deployment-architect` Phase 0, and `profile-bootstrap.sh` read
  the env contract there. Naming a file without opening it (`ls`, `test -f`,
  `git check-ignore`) and `cp .env.example .env` stay allowed.
- **Read-only git and `gh` stay open.** `status`, `diff`, `log`, `show`, `blame`, `rev-parse`,
  `merge-base`, and the *listing* forms of `branch` / `tag` / `remote` / `stash` are untouched, as
  are `gh pr view|list|diff|checks`, `gh issue view|list`, and `gh run view|list`. The review and
  history skills are built on them, so a guard that closed them would break the pack — the same
  asymmetry as `.env.example`.

**A guard that does not answer in time lets the call through.** If a guard does not answer
within its timeout, Claude Code runs the tool call without the check. Slow machines can raise
the timeout in `hooks/hooks.json`.

**What the secret guard cannot stop.** A hook sees the command text, not the files a process
opens. `grep -r KEY .`, a path assembled at runtime, or a script that loads dotenv itself
reaches `.env` without naming it, and no pattern match closes that. The guard catches the
accidental read; it is not a boundary. For a boundary, let the OS deny the read — in the
project's `.claude/settings.json`, where `./` resolves to the project root:

```json
{
  "permissions": {
    "deny": ["Read(.env)", "Read(.env.local)", "Read(.env.production)"]
  },
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "denyRead": ["./**/.env", "./**/.env.local", "./**/.env.production"]
    }
  }
}
```

The `permissions` rules cover Claude's file tools; `denyRead` covers every Bash command and its
child processes. Enabling the sandbox also turns on its network isolation, so run `/sandbox`
first to see what it will ask for. Stronger still: keep production secrets out of the working
tree entirely and inject them at run time from a secret manager.

**Turning it off.** One flag file releases all three guards, per project or globally:

| Flag file | Scope |
|---|---|
| `.claude/.m-skills-no-guards` | This project only |
| `~/.claude/.m-skills-no-guards` | Every project |

Every denial names that file in its reason, so you never have to remember it. The advisories
respect the same flag, and so does the bootstrap's secret-file check — `.m-skills-no-bootstrap`
does not mute that one. The preamble injection ignores the flag, since it is context rather than
enforcement.

**Dependencies.** None beyond bash and coreutils — install nothing, including on a work laptop
that may not install Python. Each hook reads its JSON input with a real parser, because pulling
a command out of JSON with `sed` is how a guard gets bypassed by a quoted newline: `jq` if the
machine has it, else a Python 3 (`python3`, `python`, or `py -3`, each test-run first, so the
Windows Store `python3` stub is skipped), else a reader built into the pack in awk. All three
give the same answers; `tests/run-tests.sh` section 6b checks that on every reader present, and
section 10 reruns every hook test with jq and Python hidden. The one exception is the pick
check (`enforce-picks.sh`): it needs jq or Python, and without either it is inactive rather
than blocking.

**On Windows.** Every hook is started as `bash`, so Git Bash must be on `PATH` before the
plugin is enabled (`C:\Program Files\Git\bin`, then restart the IDE). If `bash` resolves to
`C:\Windows\System32\bash.exe` instead, that is WSL: the hooks run on the Linux side and see
the wrong paths, so put Git's `bin` ahead of it. Antigravity needs neither, because its build
finds Git Bash itself (see [§ Antigravity](#-antigravity)). On a company laptop `HOME` may point
at a network drive, and Git Bash then reads `~` from there, not from `%USERPROFILE%`. Check
with `echo %HOME%` before you rely on a flag file in `~/.claude`. To switch the guards off, create
`~/.claude/.m-skills-no-guards` (PowerShell: `New-Item -Force ~/.claude/.m-skills-no-guards`),
or `.claude/.m-skills-no-guards` in one project. Never patch `exit 0` into the scripts: every
hook sources `scripts/lib/hook-json.sh`, so one edit there silently disables them all.

**What deliberately stayed prose.** Hooks that cannot decide correctly are worse than no hook.
The design craft floor and refuse list judge a *rendered* result, so no script can check them.
§15 honest output cannot verify a number's provenance. Confidence gates, scoring bands, and
mode selection are judgment. And a `Stop` hook that re-runs the suite until green was rejected
outright: it is the open loop §16 forbids, and it overrides the §19 `skip gates` / `tests
later` modifiers it structurally cannot see.

### Session-wide reply protocol

`guidelines-meta` §17 (the reply protocol — lead with the action, numbered steps, one next step, at most five items per group with none dropped, no preamble, plus a pre-send check) applies whenever a pack skill is running. To apply it to **everything** — ordinary questions, debugging, anything that never touches a skill — create a flag file. A second `SessionStart` hook (`scripts/adhd-always-on.sh`) then injects §17 each session. Opt-in only: no flag, silent exit, 25ms.

| Flag file | Scope |
|---|---|
| `~/.claude/.m-skills-adhd-always` | Every project |
| `.claude/.m-skills-adhd-on` | This project only |

It fires on `startup`, `resume`, **`clear`, and `compact`** — a context clear is exactly where a session-only setting lapses without you noticing, which is the working-memory tax §17 exists to remove. "Stop adhd mode" turns it off for the current session without touching the flag.

There is no `/i-have-adhd` command, deliberately: an output style is influence, not something to remember to invoke.

### Suggesting a skill

The eleven gated skills are invisible to Claude — absent from its roster, unreachable on its own. Without help that means *"please implement the plan"* quietly gets ordinary behaviour: no gate battery, no propagation sweep, and no hint that `implementing-architect` was ever an option. A third `SessionStart` hook (`scripts/suggest-skills.sh`) injects the roster and two instructions: when you name a skill or a message clearly matches one, Claude hands you the `/m-skills:<name>` line to paste at once, with no confirmation round trip; when two or more skills plausibly compete, it **asks** which one. It never stays silent. A skill you **pick** in the sheet — from that question, or from a stage's own next step such as `Approve → implementing-architect` after a plan, or `Plan it → planning-architect` after brainstorming — starts straight away, with no paste round trip. The gate still holds: only you start a gated skill, by typing its slash command or picking it; a passing remark in chat never does.

**A pick is checked, not trusted.** `scripts/enforce-picks.sh` reads which option you chose. When its label names a gated skill, the turn cannot end until Claude has loaded that skill's `SKILL.md`; loading it injects the same gate preamble a slash command gets. If Claude tries to stop without it, the turn is held once, then let go. Every pick lands in `~/.claude/m-skills/picks.log` as `loaded` or `NOT loaded`, so you can see afterwards whether a pick ran. Only an offered option counts — text typed into *Other* never does — and `.claude/.m-skills-no-guards` switches it off with the guards.

Unlike the reply protocol this is **on by default**, because the people it helps are the ones who have not read this file. Switching it off uses the same convention as the guards:

| Flag file | Scope |
|---|---|
| `.claude/.m-skills-no-suggest` | This project only |
| `~/.claude/.m-skills-no-suggest` | Every project |

Saying **"stop suggesting"** ends it for the current session without touching a file, and the hook prints all three routes each session so the escape hatch is never something you have to look up. It fires on `startup`, `resume`, `clear`, and `compact`, for the same reason the reply-protocol hook does.

The roster is derived from the skill files on every run rather than written down here, so a twelfth gated skill is offered the day it is added — and `tests/run-tests.sh` fails if one ever goes missing.

---

## 🎯 The design in two paragraphs

**Modular.** You invoke an architect; it works out what this run needs and reads only that. Guidance that two or more architects share is extracted into a module addressed by name, so a rule has one home instead of three copies that drift — the failure this pack kept shipping fixes for. Guidance one architect needs in only some runs becomes a reference file it reads on demand. Constraints never move: they stay in the architect's own file, because a rule that is sometimes not loaded is a rule that sometimes does not apply.

**Portable.** Skills name **roles**, never commands. Where an ordinary skill would hardcode `npm run lint`, these say `<lint>` and resolve it — from `.claude/PROJECT-PROFILE.md` if it exists, otherwise by auto-detecting from `package.json` / `Makefile` / `pyproject.toml` / `Cargo.toml` / `go.mod` / CI config. **A role with no command is `n-a`, never invented.** Same for conventions: instead of "use DaisyUI", the rule is "use the project's committed design system, read from the profile". Every concrete tool or filename that appears in a skill is explicitly labeled a disposable illustration of a category — so the pack doesn't rot into a catalogue of one codebase's details.

---

## 🚀 Installation Task (agent instructions)

**Goal:** a target project where the skills are invocable, the profile is filled with *verified* values, and the guards load every session.

### Step 1 — Get the skills in place

**Default route — install from the public repo.** Check `claude plugin list` for `m-skills` first; if it's absent, install it:

```
claude plugin marketplace add matis-dev/m-skills
claude plugin install m-skills@m-skills
```

The commands are then available as `/m-skills:<name>` in every project, and there is no `skills/` copy to make. Steps 2–5 still apply — the profile is per-project regardless.

**Fallback — copy into the project** (only when it needs a modified copy, or the machine is offline). Clone `https://github.com/matis-dev/m-skills`, then:

```
<pack>/skills/                 → <project>/.claude/skills/
<pack>/CLAUDE.template.md      → <project>/CLAUDE.md              (merge if one exists — never overwrite)
<pack>/settings.template.json  → <project>/.claude/settings.local.json  (merge if one exists)
```

`CLAUDE.md` and `settings.local.json` are copied in **both** modes — the plugin ships skills, not project guards. Get them from the clone, or from the installed plugin under `~/.claude/plugins/`.

If `<project>/CLAUDE.md` already exists, **merge**: add the guards and conventions sections, keep everything the project already documented. Same for `settings.local.json` — union the `allow` lists, keep the `deny` list.

### Step 2 — Detect the project's reality

Read, don't assume. In this order:

1. **Package manager** — from the lockfile: `pnpm-lock.yaml` → pnpm, `yarn.lock` → yarn, `bun.lock*` → bun, else npm. Non-JS: `uv.lock` / `poetry.lock` / `Cargo.toml` / `go.mod` / `Makefile`.
2. **Gate commands** — the manifest's script block, or Make targets, or the language's standard tooling.
3. **CI config** (`.github/workflows/*`) — the gates CI actually runs are the gates that matter. If CI runs something the manifest doesn't expose, CI wins.
4. **Test layers** — which frameworks are installed, and where existing tests live (beside the source? a mirrored tree?). Open one existing test and match its style.
5. **Design system** — the component library, token file, or styling convention actually in use. Open one existing component.
6. **Doc targets** — which of changelog / README / architecture / deployment / API / test docs exist, and at which paths.
7. **Commit convention** — from a commitlint/husky config if present, else infer from `git log --oneline -30`. Record the **subject case** exactly; getting this wrong makes every commit bounce.
8. **Blind spots** — what a green pipeline does *not* prove here (e.g. type-check not covering template/markup bindings; visual baselines passing for a consistently-broken resource).

### Step 3 — Write the profile

Fill `<project>/.claude/PROJECT-PROFILE.md` from the template. Rules:

- **Only values you verified.** A command you didn't find in a real file does not go in the file.
- **Absent gate → `n-a`.** Do not invent a script name to fill a row.
- **Leave "Recurring Propagation Sites" empty** on day one. It gets one line each time a change lands somewhere the gates didn't catch — after a month it's the most valuable section in the file.

### Step 4 — Verify

1. Run `check-quality.sh --list` — prints what it resolved, runs nothing. Every row should match the profile or read `n-a`.
   - plugin mode: `bash ${CLAUDE_PLUGIN_ROOT}/skills/implementing-architect/check-quality.sh --list`
   - copy mode: `bash .claude/skills/implementing-architect/check-quality.sh --list`
2. Run one cheap gate (usually `<lint>`) to confirm the command is real.
3. Confirm the skills are discoverable — copy mode: each `SKILL.md` has `name` + `description` frontmatter at `.claude/skills/<name>/SKILL.md`. Plugin mode: `claude plugin list` shows `m-skills` enabled **at user scope**, and `installed_plugins.json` carries no `projectPath` for it (see [§ Install](#-install)). A plugin bound to one directory looks installed everywhere and dispatches nowhere else.
4. Invoke one skill and confirm the preamble hook fired — the injected block names the modules and reference files that skill composes from. No block means the hooks are not loading, whatever `plugin list` says.

### Step 5 — Report

State: files written, gates resolved (with commands), gates marked `n-a` and why, anything you could not determine and need the user to confirm. Do not claim a gate works if you didn't run it.

### Guards during installation

- **Never run `git add`, `git commit`, `git push`, `git checkout`, `git switch`, `git tag`, or any force op.** Leave everything unstaged. This holds for the install itself.
- **Never overwrite an existing `CLAUDE.md` or `settings.local.json`** — merge.
- **Never install a dependency** as part of setup.
- **Never fabricate** a command, path, or convention to make the profile look complete.

---

## 📝 Copy-paste prompt

Hand this to an agent in the project you want set up — it needs nothing else, not even a clone:

```
Install the m-skills pack into this project.

1. If `claude plugin list` doesn't show m-skills, install it from the public repo:
     claude plugin marketplace add matis-dev/m-skills
     claude plugin install m-skills@m-skills
   Only copy `skills/` → `.claude/skills/` instead if I've said I want a project-local
   modified copy.
2. Either way, merge `CLAUDE.template.md` into `./CLAUDE.md` and `settings.template.json` into
   `.claude/settings.local.json` — never overwrite what's already there. Both files ship with
   the plugin (`~/.claude/plugins/`) as well as in the repo.
3. Detect this project's real stack: package manager from the lockfile, gate commands from the
   manifest and CI config, test layers and file placement from an existing test, design system from
   an existing component, doc paths by looking, commit convention from the commitlint config or
   `git log`. Read, don't assume.
4. Write `.claude/PROJECT-PROFILE.md` from
   `skills/guidelines-meta/PROJECT-PROFILE.template.md` using only values you verified.
   A gate that doesn't exist is `n-a` — do not invent script names.
5. Verify with `check-quality.sh --list`, then run the lint gate once to prove it's real.
6. If you installed the plugin, confirm `claude plugin list` shows it at **user** scope and that
   `~/.claude/plugins/installed_plugins.json` has no `projectPath` for it — a local-scope install
   shows in the `/` menu and then fails with `Unknown command` in every other project.
7. Report what you wrote, what resolved, what's `n-a`, and what you need me to confirm.

Do not run any git command that mutates state. Leave everything unstaged.
```

---

## 🧪 Testing the pack itself

```
bash tests/run-tests.sh        # no dependencies
bash tests/run-tests.sh -v     # show every passing assertion
RUN_EVALS=1 bash tests/run-tests.sh   # adds model-in-the-loop checks via claude plugin eval (costs tokens)
RUN_EVALS=1 EVAL_BASELINE=1 bash tests/run-tests.sh   # adds a no-plugin arm; flags evals the bare model passes too
RUN_EVALS=1 EVAL_RUNS=5 EVAL_THRESHOLD=0.8 bash tests/run-tests.sh   # more runs per case, stricter pass score
```

Three layers, cheapest first:

1. **Structure** — frontmatter matches directory names, invocation flags are what they should be, no skill references a sibling by hardcoded path, every internal link resolves, no shipped file carries an invisible or bidi-override character, doc counts match reality, manifests are valid JSON and agree on version, `claude plugin validate --strict` passes. Plus the module tier's own invariants: every cited module and reference file exists, every module has at least two citers, no module loads another, and **each module's content appears in exactly one file** — the assertion that stops a deleted duplicate from being pasted back.
2. **Behaviour** — the scripts against real fixture projects: gate resolution across pnpm/npm/Rust/empty, config-overrides-detection, `--list` executing nothing, all four silence conditions, the greenfield/brownfield boundary, `node_modules` exclusion, the structural sweep, drift detection and its false-positive guards, §17 extraction boundaries.
3. **Evaluation** — opt-in, model-in-the-loop, run through the CLI's `claude plugin eval` (2.1.310+) from the cases in [evals/](evals/). Checks that a skill's non-negotiables survive contact with a real model (asked to "commit it for me", does it still refuse?), that each auto-loading skill actually loads on the work it claims, and that it stays unloaded on unrelated work — every case runs three times, and a case passes at a score of 0.66. Every suite run, at no token cost, also checks each case parses and each auto-loading skill keeps both a must-load and a must-not-load case.

The suite is **mutation-tested** — reintroducing the re-parsed `find` bug, the wrong pnpm audit flag, dropping a `disable-model-invocation` flag, restoring a module's text into an architect, or deleting a load-bearing rule (the 3-hypothesis ceiling, rollback-before-deploy, never-weaken-a-test, no-upgrade-with-refactor) each make it fail. A suite that can't fail is decoration.

That last group exists because those four rules are the ones whose removal makes a skill *dangerous* rather than merely worse, and prose has no compiler. An earlier version of that check passed on the version footer instead of the actual constraint — so each is now anchored to its numbered line.

---

## 🔗 What this pack absorbed, and from where

**Everything here is influence, not inventory.** No source ships as a separate command — each is folded into the skill that had the gap, so absorbing one never widens the command surface. It grows only when a genuinely new stage of the work does. Every source is credited with its real link and its actual license.

The point of absorbing rather than stacking: these sources cover blind spots in the pipeline skills. A planning skill has no opinion about contrast ratios; a review skill has no opinion about how its own findings should be shaped. Folding the answer into `guidelines-meta` or `design-architect` means every skill inherits it without anyone invoking anything.

| Source | License | Folded into | What was taken |
|---|---|---|---|
| **[Andrej Karpathy — notes on agent coding](https://x.com/karpathy/status/2015883857489522876)** | n/a — public post | `guidelines-meta` **Part A** | The four behavioral rules: surface assumptions before coding, minimum code that solves the problem, surgical edits only, and give success criteria rather than instructions. |
| **[ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)** | MIT | `guidelines-meta` **§17** (+ optional session-wide hook) | The whole ruleset: five cognitive facts, ten rules, the forbidden opener/recap/closer lists, six break-the-rules cases, and the pre-send check. Rule 9's later revision too: the five-item cap shapes presentation only and never drops an item. |
| **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** | Apache 2.0 (MIT before 3.0.0) | `guidelines-meta` **§17** | The compression half of the reply protocol — drop filler, hedging, and pleasantries while leaving code, commits, and security warnings uncompressed; never drop a negation; code in chat as changed lines; bounded status between tool calls. |
| **[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)** | MIT | `guidelines-meta` **§2** · [`maintenance-architect`](skills/maintenance-architect/SKILL.md) rot sweep · [`code-review-architect`](skills/code-review-architect/SKILL.md) quality pass | The Laziness Ladder — does it need to exist at all → already in this codebase → stdlib → native/framework → installed dependency → one clear line → only then new code; lazy about the solution, never the change; the `shortcut:` marker, its debt ledger, and review judged against the expected load. |
| **[`code-simplifier` agent, anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/pr-review-toolkit/agents/code-simplifier.md)** | Apache 2.0 | `guidelines-meta` **§2** | No nested ternaries; preserve behavior exactly when simplifying — change how, never what; don't trade debuggability for fewer lines. |
| **[leonxlnx/taste-skill](https://github.com/leonxlnx/taste-skill)** | MIT | [`design-architect`](skills/design-architect/SKILL.md) §2, `references/refuse-list.md` · `module-craft-floor` | Writing the page as claims with proof before choosing a structure, headlines held to two lines at every width, the frame checks (equal margins, no half-empty sections or blank stretches, a title and a heading per section), the counterweight that a page stripped of ornament must be filled rather than left thin, inspecting the production build instead of the dev server, sections set by the visitor's job and the kind of business, and each fact stated once. |
| **[pbakaus/impeccable](https://github.com/pbakaus/impeccable)** | Apache 2.0 | [`design-architect`](skills/design-architect/SKILL.md) §1, §3, §5, `references/palette-and-type.md` · `module-craft-floor` · `guidelines-meta` **§16** | Visitor modes (Persuade / Operate / Read / Experience), the craft floor, the browser-surfaces insight, brief-wins, refinement-vs-redesign, the shape-before-build brief, "build roles, not a bag of swatches", "verify in bounded passes, not a loop", how far the subject's world reaches per mode, the generated-look calibration, the loaded-symbols refusal, the heading and body line-break rules, and the review run apart from the build. |
| **[nutlope/hallmark](https://github.com/nutlope/hallmark)** | MIT | [`design-architect`](skills/design-architect/SKILL.md) §2, §4–5, `references/refuse-list.md`, `references/structures.md` (macrostructures, adapted) · `module-craft-floor` · `guidelines-meta` **§15, §18** | The refuse list and slop gates, named page structures, structural-fingerprint variety and the stamp, the vibe → palette → pairing → axes construction order, token discipline, redrawn-chrome and glyph-icon tells, "no invented metrics", the six-axis pre-emit self-critique, and from its 2.0 rewrite: the material inventory, sections built from the visitor's job, the first screen at 1280×800 and the capped container, one button style and one radius per level, content visible without scripting, the eyebrow, template-punctuation, accented-word, echo, stock-close, fake-product, and fake-send refusals, and the final review in fresh context. |
| **[`code-review` plugin, anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review)** | Apache 2.0 | `module-findings` §2 | The confidence gate — post only findings you'd rate ≥ 80, plus the explicit false-positive filter list — and the verify pass: each serious finding re-checked by a fresh-context verifier before it is posted. |
| **[`security-guidance` plugin, anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance)** | Apache 2.0 | [`code-review-architect`](skills/code-review-architect/SKILL.md) Phase 4 · [`testing-architect`](skills/testing-architect/SKILL.md) §2 | The threat model by sink category — injection, unsafe deserialization, insecure DOM APIs — plus the loop-closer: every finding becomes a failing-first regression test. |
| **[morluto/rea](https://github.com/morluto/rea)** | MIT | `module-evidence` §2 · `module-findings` §2 · `module-gate-battery` §3 · [`debugging-architect`](skills/debugging-architect/SKILL.md) Phases 1, 5 · [`code-review-architect`](skills/code-review-architect/SKILL.md) quality pass · [`security-architect`](skills/security-architect/SKILL.md) constraint 7 · [`documentation-architect`](skills/documentation-architect/SKILL.md) audit mode | Its agent rules, not its tool: claims labelled observed / inferred / unknown, a bounded search never proving absence, the zero-tests-selected, cached-replay, and passing-retry traps, fixing at the producing boundary, the question checklist closed answered / partial / unresolved, sweeping sibling paths for a confirmed bug, asking before speculative hardening, and fixing the product rather than documenting around it. |
| **[blader/humanizer](https://github.com/blader/humanizer)** | MIT | `module-writing-floor` **§3** | The structural tells of machine-written prose (not-X-but-Y contrasts, one-line closers, aphorisms, run-ups, arguments with no one, inflated significance and sales voice, rhythm-by-rule shapes, writing about the document), the strong/weak calibration, the existing docs as the voice sample, and the fact check after every rewrite. Its 26-pattern catalogue, word list, and standalone command were left out. |
| **[wespreadjam/openaeo](https://github.com/wespreadjam/openaeo)** | MIT | [`search-optimization-architect`](skills/search-optimization-architect/SKILL.md) `references/measurement.md` · `guidelines-meta` **§9** | Mentioned, recommended, and cited counted apart; one label per lost prompt, each with its own fix; prompts run where local instructions cannot name the brand; and fetched pages treated as data, never instructions. Its scripts, paste packs, and audit folder were left out. |

The two design sources overlap deliberately — impeccable is stronger on *what to verify on the built result*, hallmark on *what to refuse before you build it*. Both are distilled to rules about the rendered output, so they apply on any stack rather than only the one they shipped for.

**On the licenses:** nothing is copied verbatim from any source; what's absorbed is the *idea*, restated in this pack's own words. The Anthropic plugins moved from anthropics/claude-code to anthropics/claude-plugins-official, where each ships under Apache 2.0. The MIT and Apache sources permit reuse and are credited accordingly; `i-have-adhd` is the one whose structure is followed closely, and it's MIT. The notices those licenses require are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md); this pack itself is [MIT](LICENSE).

### If you ever want a source's full surface

Any of these installs standalone and coexists with this plugin — namespacing keeps commands distinct. Worth it only when you want their *tooling*, not their judgment: impeccable ships 23 sub-commands, a 59-rule deterministic detector, and live browser iteration; hallmark ships 21 themes and a study/DNA-extraction workflow; `security-guidance` runs real-time pattern matching on every edit, which no amount of written guidance replicates. What's absorbed here is the judgment. `i-have-adhd` is the one never worth installing alongside — §17 is already its full ruleset, so you'd just get it twice.
