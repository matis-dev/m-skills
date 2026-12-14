# Reference: Measurement

*`search-optimization-architect` reference. Read for `measure`, and before any number reaches a dashboard.*

## Measurement

### 1. The Discipline That Makes the Numbers Real

Generative answers are stochastic. Published stability measurements put run-to-run overlap far below what a single check would imply (`evidence-base.md`), which means **one prompt run once is not data.** The protocol:

1. **Fix the prompt set** — 20–30 prompts that never name the brand, versioned in a file, changed only deliberately. Prompts that name it test accuracy; keep them in a separate set. Changing the set silently is how every GEO dashboard becomes meaningless.
2. **Repeat each prompt ≥7–8 times per engine per cycle**, fresh session, no personalization, locale held constant. Fewer runs measure noise.
   Running them through Claude Code, use a separate clean process per run: `cd "$(mktemp -d)" && claude -p "<prompt>" --safe-mode --allowedTools "WebSearch,WebFetch"`. A subagent, or a plain `claude -p`, loads `CLAUDE.md` files that can name the brand. `--safe-mode` still passes the signed-in account's email address, so use an account whose address does not contain the brand. The full set is 140–240 runs per cycle on the user's quota: state the total and get a yes before starting. Label these runs `Claude Code`: the consumer app can answer differently.
3. **Report medians with a spread**, never a single number. Trend direction over weeks beats any snapshot.
4. **Hold the denominator constant.** Share of voice moves when competitors change too; if the prompt set or engine mix changes, the series is broken — start a new one and say so.
5. **Segment by engine, always.** A blended "AI visibility score" across engines with ~11% source overlap (`SKILL.md` §1) is an average of unrelated things.

### 2. The Six Metrics That Mean Different Things

Conflating these is the most common dashboard error.

| Metric | Question it answers | How it's captured |
|---|---|---|
| **Retrieval** | Was the page fetched at all? | Server logs — the only ground truth you own |
| **Mention rate** | How often does the answer name the brand at all? | Repeated prompt runs, per engine |
| **Recommendation rate** | How often does the answer present the brand as a good choice? | Read each answer; a name search cannot tell a pick from a warning |
| **Citation rate** | How often does the answer link the brand's own site as a source? | Repeated prompt runs, per engine |
| **Prominence** | Where in the answer, and named or paraphrased? | Position + a named/unnamed flag per run |
| **Absorption** | Was the content used without attribution? | The claim appears; no citation. Real, and it is why traffic under-reports influence. |

**Label each lost prompt.** A prompt is lost when most of its runs do not recommend the brand. Give it the one label that fits most of those runs; the most common label is the first thing to work on.

| Label | What the answers show | Where to look first |
|---|---|---|
| **Open** | No vendor recommended | Publish the clearest answer to that exact question |
| **Absent** | Others recommended; the brand neither named nor linked | Retrieval first (`technical-readiness.md`), then the third-party pages the answers link (`entity-authority.md`) |
| **Cited, not picked** | The brand's page linked, others recommended | That page: who it is for, pricing, a comparison, proof |
| **Named, not picked** | The brand named, others recommended | The reason the answer gives, such as price or a missing feature |
| **Wrong facts** | The brand described incorrectly | The page the answer links for the claim; correct it at the source |

When two fit, **Wrong facts** wins, then **Cited, not picked**. Example: 8 runs of "invoicing tool for freelancers", brand recommended in 1, its pricing page linked in 5 of the other 7 → *Cited, not picked*; start with the pricing page.

### 3. Instrumentation

- **Server logs are the primary instrument.** They show which AI user-agents fetched which URLs, how often, and what status they got — outside analytics entirely, and unfakeable. Any technical fix in §4 should show up here within a crawl cycle; if it doesn't, the fix didn't land.
- **Analytics: one dedicated channel group** for assistant referrers, ordered above generic referral so the traffic stops hiding inside it. Resolve the referrer list at build time; it changes.
- **Conversion, not sessions.** Assistant referrals are typically low-volume and high-intent — a session count makes the channel look trivial. Track the conversion event from the Profile, and report rate alongside volume.
- **Attribution honesty.** The largest effect of AI search is answers that never produce a click. Never present referral traffic as the measure of AI visibility; pair it with recommendation-rate and citation-rate data and say plainly which part is unmeasurable.

### 4. What the Dashboard Says at the Top

One line, in this shape: *"Across `<N>` prompts × `<R>` runs on `<engine>`, recommended in `<r>%` and cited in `<c>%` (medians, `<ranges>`), against `<r0>%` and `<c0>%` on `<date>`; `<M>` AI-crawler fetches of the target pages this period."* Everything else is a drill-down. If a number cannot be stated in that shape, it is not ready to be on the dashboard.

---
