---
name: search-optimization-architect
description: Use for GEO, AEO, and AI-search work — an AI-visibility audit, retrieval-shaped content, llms.txt or schema decisions, crawl and rendering diagnosis, Open Graph share previews, a citation dashboard. Sorts every tactic by evidence tier (load-bearing, plausible, theater), verifies against fetched bytes, measures with repeated runs. Never promises a ranking, citation, or lift.
argument-hint: "[URL, page, site, or topic] [+ mode: audit | brief | technical | entity | measure]"
disable-model-invocation: true
---

# Skill: Search Optimization Architect — Retrieval, Extraction, Citation

> **Apply Guidelines Skill** — load the `guidelines-meta` skill before proceeding.
> **Writing floor:** content this skill emits follows `module-writing-floor`; it owns *what makes it retrievable*, that module *how it reads*.
> **Design floor:** a restructured page still passes `module-craft-floor` — one that reads as machine feed has failed its human reader.
> **Profile section owned:** §Search Visibility (Guidelines §5.1–§5.4). Read the repo and live site first: rendering mode in the framework config and `view-source`, policy in `robots.txt`, schema in the emitted JSON-LD, the sitemap at its declared path, analytics in the tag config.

**Two failures this prevents:**

1. **A page written for a reader who never arrives.** A retrieval pipeline fetches the first HTML response, chunks it, embeds, retrieves a handful, and synthesizes. Anything that depends on the rest of the page — a pronoun resolved upstream, a definition in the hero, a number in a chart, JS-rendered text — is gone from the chunk. Most "AI SEO" content fails here silently while ranking fine in classic search.
2. **A checklist sold as causal.** Much of the GEO market has no demonstrated effect on discoverability. Spending on it starves the few things that move retrieval and makes the program unfalsifiable. Telling them apart is this skill's core service (§2).

---

## Operational Constraints

1. **Never promise a citation, a ranking, or a lift** (`module-evidence` §3). No projected percentage, no "you'll appear in ChatGPT within N weeks", no traffic model: engines are stochastic and the causal evidence is thin (`references/evidence-base.md`). State the mechanism and the metric that would show it moved (Guidelines §15).
2. **Every tactic carries its evidence tier** from §2 — `load-bearing`, `plausible`, or `theater` — stated inline whenever you recommend it. A recommendation without a tier is unfinished. Asked for a `theater` tactic, say so in one line, price it honestly, and do it if they still want it. Share-preview findings (Open Graph, card tags) carry `share-surface` instead: they are judged on whether the link card renders, not on AI visibility, and are never skipped for moving no citation (`references/technical-readiness.md` §6).
3. **Measure the fetched bytes, not the rendered page.** Verify every technical finding against what a non-JavaScript client receives — `curl` the URL, read the raw HTML and status code. DevTools shows the browser's page, not the crawler's.
4. **Never repeat a figure from the evidence base without re-checking it** (`module-evidence` §4) — it is dated evidence about a market that moves quarterly. Attribute it to its study, not "research shows".
5. **The human reader outranks the retriever.** No keyword stuffing (measured negative), filler answer blocks, or FAQ dumps. Content not worth reading loses what earns citations.
6. **No cloaking.** One payload for `GPTBot` and another for browsers violates every major engine's policy. Server-render for everyone or no one.
7. **Bounded verification** (Guidelines §16). One fetch-and-audit pass → one fix batch → at most one confirm pass. Re-running prompts until a favourable answer appears is sampling bias; `references/measurement.md` handles it properly.

---

## 1. Resolve the Engine Target First

There is no "AI search", only engines with different retrieval substrates. Name the target in one line first.

| Engine | Retrieval substrate | What actually moves it |
|---|---|---|
| **Google AI Overviews / AI Mode** | Google's own index; cited sources are overwhelmingly already-ranking pages | Classic SEO is the substrate. Rank in the top 20 for the fan-out sub-queries, not just the head term. |
| **ChatGPT search** | Live fetch + a strong pull toward encyclopedic and high-authority reference domains | Off-site entity presence. It names brands rarely; being *the* referenced source for a concept beats being a well-optimized vendor page. |
| **Perplexity** | Live fetch, broad domain spread, cites primary sources and named authorities readily | The most winnable surface for a brand page with original data. Freshness and primary-source framing matter. |
| **Claude / Gemini in-product** | Live fetch, plus connectors and user-supplied context | Clean server-rendered HTML and stable URLs. Little to optimize beyond retrievability. |
| **Autonomous agents** | Direct fetch of a specific URL, often no search step at all | Machine-readable state: real HTTP status codes, stable URLs, structured product/pricing data, no interstitials, no JS-gated content. |

**Cross-engine overlap is low** — one 2026 index of 680M citations reported ~11% domain overlap between ChatGPT and Perplexity (`references/evidence-base.md`). "All of them" is five programs sharing one content base.

---

## 2. The Evidence Ladder

Sort every tactic into a tier before it enters a plan, and say which.

### Tier 1 — Load-bearing (a mechanism you can verify, and a failure that is total)

Binary: fail one and nothing downstream compensates.

- **The first HTTP response contains the content.** AI crawlers make one request with no rendering step; client-rendered content is absent. The highest-value, cheapest finding (`references/technical-readiness.md` §1).
- **The crawler is allowed in.** A `robots.txt` block, often inherited from boilerplate or a bot-mitigation vendor, is the second commonest total failure.
- **Position in the document.** Earlier placement outperforms most rewrites (`references/evidence-base.md`): the answer goes high in the DOM, not after the narrative.
- **Coverage of the fan-out set.** Engines split one prompt into many sub-queries (`references/entity-authority.md` §1); the head term is a small part of the surface.
- **Being cited off-site.** For engines that lean on reference and community domains, third-party presence beats anything in your HTML.

### Tier 2 — Plausible (a real mechanism, modest or context-dependent evidence)

Worth doing and measuring, not promising.

- Self-contained chunks and atomic answers (`references/retrieval-content.md`) — the mechanism matches how chunkers work; the effect size is unestablished.
- Statistics, quotations, named sources, and dates in the body. The GEO paper's large quotation gain was measured **with the source already supplied to the generator** — re-ranking, not discoverability (`references/evidence-base.md`).
- Real freshness: `dateModified` with substantive updates.
- Schema/JSON-LD **for what it demonstrably does** — rich results, entity disambiguation, product and pricing data for agents (`references/technical-readiness.md` §4).
- Author and organization evidence a human would accept: named, verifiable authors, primary sources, disclosed method.

### Tier 3 — Theater (no demonstrated causal effect on AI visibility)

Only when free; never billed as levers.

- **`llms.txt` as a ranking or citation signal.** No major provider uses it; crawler interest is negligible (`references/evidence-base.md`). Its narrower real use is in `references/technical-readiness.md` §5.
- **JSON-LD as a citation lever.** The best controlled study found no significant uplift. Ship schema for Tier-2 reasons.
- **Open Graph and card tags as a ranking or citation signal.** They build the link card — ship them for that, under `share-surface` (Constraint 2).
- **Keyword stuffing, keyword density, entity-count targets** — null to negative.
- **One-size "AI SEO" packages** across engines whose citation logic barely overlaps (§1).
- **Prompt-injection or invisible text.** Ineffective and a policy risk; refuse.

> **In a client conversation:** lead with Tier-1 failures priced as bugs, put Tier 2 in the plan with a measurement, and list Tier 3 as "cheap, doing it, not counting on it" — that keeps the program falsifiable.

---

## 3. What to Read, and When

| Read | When |
|---|---|
| `${CLAUDE_SKILL_DIR}/references/technical-readiness.md` | `technical`, `audit`, "why aren't we cited". Rendering, crawl policy, sitemaps, schema, `llms.txt`, share previews. |
| `${CLAUDE_SKILL_DIR}/references/retrieval-content.md` | `brief`, or restructuring a page. Island test, atomic answer, chunks, comparisons. |
| `${CLAUDE_SKILL_DIR}/references/entity-authority.md` | `entity`, or prioritising a plan. Fan-out mapping, off-site presence, original data, E-E-A-T. |
| `${CLAUDE_SKILL_DIR}/references/measurement.md` | `measure`, or before any number reaches a dashboard. Prompt sets, clean runs, the six metrics, lost-prompt labels. |
| `${CLAUDE_SKILL_DIR}/references/evidence-base.md` | **Before repeating any figure from this skill.** Dated, per `module-evidence` §4. |

A Tier-1 failure stops the run for that page.

---

## 4. The Refuse List

- **Projected citation gains, or scores with no published method** ("AI readiness: 73/100"). A composite score ships with its formula.
- **Hidden text, prompt injection, instructions addressed to models**; **cloaking** (Constraint 6).
- **Fabricated schema** — ratings, reviews, authors, FAQs not on the page.
- **Mass-generated long-tail "answer" pages**, and **FAQ blocks that hold keywords** instead of answering.
- **Astroturfed posts** on platforms engines cite — refuse, with the detection risk in one line.
- **"Optimized for all AI platforms"** — name the engines (§1).
- **Content no human would finish** (Constraint 5); **a tactic without its tier** (Constraint 2).

---

## 5. Modes of Invocation

| Ask | What this skill does |
|---|---|
| **Audit** a page or site | Non-JS fetch (`technical-readiness.md` §1), reading share tags in the same pass (§6) → Tier-1 checks, stopping there if one fails (the share-preview result still ships) → island test on real chunks (`retrieval-content.md`) → rest of `technical-readiness.md` → coverage gaps (`entity-authority.md`). Findings per `module-findings` with `url:element` and tier. Read-only. |
| **Brief** | Fan-out map (`entity-authority.md` §1) → target sub-questions → atomic answer → question headings → the specifics and sources the page must carry. Sweep `module-writing-floor`. |
| **Technical** | `technical-readiness.md` end to end against fetched bytes; a ranked fix list with the failing evidence for each. |
| **Entity** / authority | `entity-authority.md`: fan-out coverage, off-site surfaces, entity consistency, an original-data proposal. |
| **Measure** | `measurement.md`: prompt set, run protocol, metrics, instrumentation, dashboard line. Baseline only; never back-fills. |
| **"Why aren't we cited?"** | Tier order, stop at the first total failure: fetchable? → allowed? → in the bytes? → ranking for the fan-out set? → present off-site? |

---

## 6. Before Emitting — Gate Sweep

Run the six-axis pre-emit self-critique (Guidelines §18) first; anything under 3 gets one revision pass. Then:

- [ ] Engine named; every recommendation carries its tier; report leads with any Tier-1 failure (§1, §2).
- [ ] Technical claims verified against fetched bytes; no projected lift or invented score; quoted figures re-verified and attributed (Constraints 1, 3, 4).
- [ ] Content still worth a human's read (Constraint 5).
- [ ] Public web property: `og:title`, `og:description`, `og:image`, `og:url`, `twitter:card` checked in the scraper-fetched head per route type, and the `og:image` URL fetched (`references/technical-readiness.md` §6).
- [ ] Measurement specifies runs per prompt and reports a spread (`references/measurement.md` §1); two verification rounds at most.

---

_v1.1 — version history in CHANGELOG.md_
