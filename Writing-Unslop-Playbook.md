# Writing Unslop Playbook (v3)

Most teams strip lavender gradients and icon cards, then ship a landing page, proposal, or X post packed with AI text tells. Readers catch the voice faster than they catch the font. This playbook catalogs verified AI writing patterns from GPT-3 through 2026 frontier models, explains why human prose reads differently, gives three side-by-side rewrites, and closes with a 60-second audit you can run before hitting send.

## Why AI writing tells shifted from 2022 to 2026

People still hunt for "delve" and em dashes. Both are outdated as standalone checks.

In 2023 and early 2024, word frequency exploded in published research. Kobak et al. (*Science Advances*, 2025) analyzed more than 15 million PubMed abstracts from 2010 to 2024 and calculated that at least 13.5% of 2024 biomedical abstracts were processed with LLMs, hitting 40% in some subcorpora. Liang et al. (*Nature Human Behaviour*, 2025; Stanford preprint arXiv:2404.01268) examined 1,121,912 preprints and published papers and found LLM modification reaching 17.5% in computer science abstracts (compared with up to 6.3% in mathematics and the *Nature* portfolio). Juzek and Ward (Florida State University, arXiv:2412.11385) isolated 21 overrepresented words including "delve," "intricate," and "underscore," testing architecture, data, and RLHF explanations for why models lock onto them.

Once readers caught on, labs tuned the loudest words down. In September 2026, Graphite published a matched benchmark comparing 10,000 pre-ChatGPT human articles against 90,000 AI articles (10,000 each from nine models: GPT-4.1, GPT-5, GPT-5.6 Sol, GPT-6 Astra, Claude Opus 4, 4.6, 5, Gemini 2.5 Pro, and 3.1 Pro). Across the nine tracked per-1,000-word tell features, combined frequency dropped 41% to 86% from the earliest to latest model in each family. Yet Graphite still uncovered nearly 13,000 distinct AI tells beyond the em dash.

Three findings from Graphite (September 2026) change how you edit text today:

1. Models dropped old tells and grew new ones. Only 45% of tells were shared between GPT-5.6 Sol and GPT-6 Astra. GPT-6 Astra cut em dashes to about one-eighth of the pre-ChatGPT human rate (88% below), yet used corrective phrasing ("rather than," "not simply," "not just") 12x as often as human writers.
2. Each lab carries its own fingerprint. Across all nine models, 65% of tells were unique to one model family. Claude Opus 5 used "less like a _ and more like" about 105x as often as humans, "less X, more Y" 82x as often, and "single most" where GPT-6 Astra scored zero. Gemini 3.1 Pro ran intensifiers 13x as often as humans, including "incredibly" at 1,835x Astra's rate and "additionally" at 1,139x Astra's rate.
3. Every model writes closer to another model than to a human. Measured by Jensen-Shannon divergence over unigrams, bigrams, and trigrams, every model's vocabulary sat closer to at least one competing model than to real human articles.

Zavus's 2026 empirical tracking confirmed the same wave shift: "delve," "tapestry," and "testament" fell near zero in both human originals and 2026 rewrites, while friendlier softeners and conversational pivots surged ("genuinely" 12.5x human rate in rewrites, "roughly" 7.7x, "plenty of" 7.2x, "honestly" 8.3x from scratch, "whether you're" 7.1x from scratch, "here's" 3.9x from scratch).

The em dash story moved the same way. Washington Post's analysis of 328,744 ChatGPT messages showed em dash use climbing from under 10% of responses to over 50% by July 2025, prompting OpenAI to adjust instruction following in November 2025. By late 2026, Wikipedia editors moved em dash overuse to their "historical indicators" section (2022 to September 2026), noting that newer models instructed to skip em dashes often flatten punctuation down to repetitive commas and periods. Claude Opus 5.5 dropped to 0.10 em dashes per 1,000 words in Zavus's rewrite study, while GLM-5.3 still fired 10+ per 1,000 words.

Deleting "delve" and swapping em dashes for periods leaves the skeleton intact. You have to edit the syntax, rhythm, and specificity.

---

## The Categorized AI Writing Tells Blacklist

Note: terms inside quotation marks and tables below appear strictly as patterns to catch and cut from your own drafts.

### 1. Punctuation and formatting tells

| Pattern | Example of the tell | Why readers spot it | What to do instead |
|---|---|---|---|
| Em dashes (U+2014) and en dashes (U+2013) | Using long dashes to splice clauses inside every paragraph | Heavy overuse from 2022 to 2025 made the character an instant trigger. | Use a period, comma, colon, or parentheses. |
| Inline bold-header bullet spam | "- **Speed:** Fast execution." repeated 5 to 8 times | Listed under Wikipedia WP:AILIST as a top chatbot formatting fingerprint. | Write short, varied paragraphs or use a real table when comparing attributes. |
| Excessive mid-sentence bolding | Bolded phrases every two lines "for scannability" | Wikipedia WP:AIBOLD notes chatbots copy README and listicle emphasis mechanically. | Bold only actual headings, row leads in a table, or one critical warning. |
| Symmetrical 3-bullet groups | Three bullets, each 12 to 15 words, identical grammar | Humans rarely distribute weight evenly across three points. | Cut to two bullets, expand the hard one, or fold into prose. |
| Emoji section headers and bullet markers | Rockets, checkmarks, lightbulbs leading every heading | Documented as WP:AIEMOJI; reads like an auto-generated newsletter or Slack update. | Delete emojis from headings, proposals, decks, and business emails. |
| Colon-stacking and curly-quote mismatches | Heavy colons in scratch drafts; smart quotes pasted into plain text | Zavus flags elevated colon rates in AI scratch drafts; WP:AICURLY tracks curly-quote mixing. | Let a normal sentence breathe. Keep quote style uniform across the document. |
| Forced one-sentence paragraph cadence | One short line. Blank line. One short line. Blank line. | LinkedIn-bro template rhythm that manufactures fake drama. | Group related thoughts into 2 to 4 sentences. Save a lone sentence for a real punch. |

### 2. Rhetorical and syntactic crutches

These survive a punctuation pass. OpenAI's model behavior PM Laurentia Romaniuk told *The Atlantic* (July 2026) that OpenAI calls the biggest offender "contrastive phrasing," while Wikipedia and most editors call it "negative parallelism." Barron's reported its corporate usage more than quadrupled between 2023 and 2025. The Washington Post found it in 6% of all ChatGPT chats by July 2025.

| Pattern | Quoted template to kill | Empirical note / source | Fix |
|---|---|---|---|
| Negative parallelism / contrastive reframing | "it's not X, it's Y" / "X, not Y" / "not just X, but Y" / "doesn't X, it Y" | Graphite (Sept 2026): GPT-6 Astra uses corrective framing 12x human rate; Claude Opus 5 uses "less X, more Y" 82x and "less like a _ and more like" 105x. | State what the thing actually is or does. Drop the straw-man negation. |
| Unraised alternative contrast | "rather than merely" / "should not be confused with" | Tracked by Wikipedia (2026) and Graphite across newer reasoning models. | Say what you chose directly unless a reader actually confuses two options. |
| Participial "-ing" tack-on clauses | "...highlighting the importance of..." / "...ensuring seamless..." / "...fostering..." | Wikipedia flags these as "superficial analyses" tacking fake significance onto flat facts. | End the sentence after the fact. Add a second sentence only if there is a real consequence. |
| Avoidance of "is" and "are" | "serves as a" / "stands as a" / "functions as" / "boasts" / "features" | Wikipedia notes a documented >10% drop in simple "is" and "are" in 2023 academic writing. | Write "is," "are," or "has." |
| Rule of three triads | "faster, smarter, more scalable" / "clarity, speed, and trust" | Listed in WP:AISIGNS as one of the most persistent structural habits. | Pick the single truest word, or list two concrete things, or four if four actually exist. |
| Throat-clearing meta-openers | "here's the thing" / "here's what matters" / "let's dive in" / "in today's fast-paced world" | Delay tactic. Paul Graham noted in Sept 2026 that readers dump slow writing immediately. | Delete the whole opener. Start on sentence two. |
| Dramatic countdown | "No fluff. No templates. Just results." | High-frequency social copy crutch that reads pre-packaged. | Name one specific thing you removed and one specific output you deliver. |
| Self-answered rhetorical question | "The result? Devastating." / "Why does this matter? Because..." | Manufactured suspense from SEO and chatbot templates. | State the result directly in a normal sentence. |
| False profundity closers | "at the end of the day" / "the future belongs to..." / "the real upgrade is..." | Smooth abstraction pretending to conclude something concrete. | End on a number, an exclusion, a deadline, or the next action. |
| Anaphora abuse | Three consecutive sentences starting with "Same..." or "You..." or "Stop..." | Sounds rehearsed when overused in short copy. | Vary sentence openings naturally. |

### 3. Statistical vocabulary spikes (Wave 1 and Wave 2)

Models drop famous words when editors ban them, then flood into fresh replacements. Track both waves.

**Wave 1 (2022 to 2024 peak; lower in 2026, still red flags in clusters):**
`delve`, `tapestry`, `testament`, `landscape` (abstract noun), `leverage`, `robust`, `seamless`, `foster`, `pivotal`, `underscore` (verb), `navigate`, `elevate`, `unlock`, `realm`, `interplay`, `intricate`, `intricacies`, `comprehensive`, `meticulous`, `bolster`, `garner`, `enduring`, `vibrant`, `boasts`, `align with`, `showcase`, `deep dive`, `game-changer`, `double-edged sword`, `symphony`, `beacon`, `crucial`, `moreover`, `furthermore`, `additionally` (sentence start).

**Wave 2 (2025 to 2026 active softeners, intensifiers, and model-family tells):**

Conversational polish (Zavus 2026 rewrite and scratch ratios): `genuinely` (12.5x rewrite / 4.6x scratch), `roughly` (7.7x / 4.7x), `plenty of` (7.2x / 1.5x), `essentially` (7.1x rewrite), `truly` (5.4x / 1.5x), `honestly` (5.3x / 8.3x), `simply` (4.7x / 2.2x), `whether you're` (7.1x scratch), `here's` (3.9x scratch), `actually` (2.0x / 1.7x).

GPT-6-era Wikipedia watchlist (mid-2026): `challenge`, `clearer`, `dependable`, `echoed`, `matters`, `multifaceted`, `practical`, `prioritize`, `quietly`, `steady`, `universally`.

Model-family extremes (Graphite Sept 2026): GPT-6 Astra leans on qualifiers (`may provide` 36x Claude, `can provide` 23x, `not necessarily` 18x, `rather than focusing` 12x). Claude Opus 5 leans on superlatives (`single most`, `arguably the most`, `every single` 112x Astra, `enormously` 45x Astra). Gemini 3.1 Pro leans on intensifiers and textbook transitions (`incredibly` 1,835x Astra, `absolutely` 110x, `furthermore`, `additionally` 1,139x, `this comprehensive guide`).

One word from either wave proves nothing. Five of them inside three paragraphs gives the draft away immediately.

### 4. Tone, sycophancy, and hedging tells

Watch for fake enthusiasm ("Great question!", "That is a sharp insight.", "I would be happy to help."), empty hedging ("it is worth noting that", "it is important to remember", "to some extent", "broadly speaking", "on the other hand" when the writer actually holds a view), and abstract hype with zero concrete nouns (Wikipedia WP:AISIGNS lists "undue emphasis on significance, legacy, and broader trends" as its top structural cue). Strip assistant leftovers too: "As of my last update", "Here is a revised version", bracket placeholders like [Insert Company Name], and utm_source= tracking parameters inside pasted URLs.

---

## Human Writing vs. AI Writing: Five Structural Differences

A vocabulary ban treats symptoms. These five mechanics explain why real human writing feels alive even when the topic is dry.

### 1. Burstiness (uneven sentence rhythm)
TextPulse (August 2026) compared 60,779 human academic texts with rewrites produced by eight model configurations across six families. Human writing averaged a sentence-length coefficient of variation (CV) of 0.449. AI rewrites averaged 0.376, and 79.3% of AI rewrites flattened the rhythm of the human source they edited. One model configuration flattened 98.5% of its rewrites.

Zavus measured the same effect in casual blog prose: human bloggers averaged a sentence-length CV of 0.65, compared with 0.59 for OpenAI rewrites and 0.56 for Claude rewrites. Bloggers also opened sentences with `And`, `But`, or `So` 12.0% of the time (Claude rewrites: 5.0%).

Models trim your sharpest 4-word sentence and chop your 32-word explanation in half, pushing everything into a polite 14-to-18 word metronome. Good human writing lurches on purpose.

### 2. Specificity and stakes
Human writers drag real objects onto the page: a filename (`Q4_pricing_v3.pdf`), a Tuesday morning timestamp (10:15 AM), an exact price ($14,500), a failure (two customers churned after the billing migration). Models reach for smooth umbrellas ("workflow friction," "operational excellence," "key stakeholders").

### 3. Asymmetric weight
AI distributes word count like a nervous intern trying to be fair. Every bullet gets two sentences. Every section gets three subsections. Real humans spend three full paragraphs explaining the hard part that cost them $8,000, then dismiss the easy step in nine words.

### 4. Committed point of view and informal markers
Graphite's 2026 corpus found human writers use exclamation marks over 100x as often as current models, interrupt themselves with parenthetical asides far more often, write in first person ("we ran," "I broke," "last year"), and drop tiny personal anecdotes. You skip exclamation spam in a CFO proposal. You still keep a spine: take a stance, name what you skipped, and stop pretending every option has equal merit.

### 5. Plain Anglo-Saxon verbs over Latinate fog
Swap `utilize` for `use`, `facilitate` for `run`, `commence` for `start`, `leverage` for `use` or `borrow`, `prioritize` for `do first`, `demonstrate` for `show`, `implement` for `build`. Shorter verbs force you to name who did what.

---

## Side-by-Side Before / After Rewrites

### Example 1: Cold founder sales email

**Before (AI slop: 94 words, 9 tells)**
> Subject: Elevating Northstar's onboarding experience
>
> Hi Sam,
>
> In today's fast-paced SaaS landscape, first impressions are crucial. Most teams overlook the hidden friction in client onboarding, resulting in delayed revenue and frustrated stakeholders.
>
> It's not just about building a prettier form; it's about unlocking seamless growth across your entire customer lifecycle. Here's what matters:
> - **Speed:** Faster time-to-value for new accounts.
> - **Clarity:** Intuitive workflows that eliminate confusion.
> - **Scale:** A robust system built for long-term success.
>
> Worth a quick 15-minute chat next week to explore how we can help transform your onboarding?
>
> Best,
> Alex

**After (Human founder: 57 words, 0 tells)**
> Subject: your signup form drops people at step 3
>
> Sam,
>
> I signed up for a Northstar trial on Tuesday. Step 3 asked for our CRM API key before showing a single sample dashboard, so I closed the tab.
>
> We rebuild onboarding flows in four weeks for $14,500 fixed. Want the three screenshots of where I got stuck? I can send them over, zero call required.
>
> Alex

What changed: cut the abstract opener, negative parallelism, "landscape," "crucial," "unlocking seamless growth," "robust," and 3-bullet bold spam. Replaced with a dated observation, a real failure, a concrete price, and a low-friction next step.

### Example 2: X / LinkedIn post

**Before (AI slop: 62 words, 8 tells)**
> Stop building AI tools that nobody uses.
>
> It's not about the model. It's about the workflow.
>
> Here's what nobody tells you about shipping in 2026:
> - Most founders optimize for demos, not retention.
> - The real upgrade is removing steps, not adding features.
> - Consistency beats perfection every single time.
>
> No hype. No shortcuts. Just execution.
>
> At the end of the day, the future belongs to builders who ship seamlessly.

**After (Human founder: 48 words, 0 tells)**
> spent six hours wiring a fancy multi-agent intake system for a client last month. the rep ignored all of it and went back to a sorted google sheet because our screen needed three extra clicks to mark someone called. deleted four features, shipped one button, retention jumped.

What changed: cut the negative parallelism, throat-clearing opener, 3-bullet parallel symmetry, "real upgrade," "every single," dramatic countdown, and false profundity closer. Replaced with one embarrassing true-shape story and a bursty 3-sentence rhythm (14 words, 26 words, 8 words).

### Example 3: B2B proposal executive summary

**Before (AI slop: 89 words, 10 tells)**
> **Executive Summary**
>
> In an increasingly competitive market, Northstar Ops is poised to capitalize on operational excellence by reimagining its onboarding journey. Our comprehensive approach doesn't merely redesign screens; it serves as a catalyst for enduring growth, aligning seamlessly with your strategic goals while fostering stronger customer engagement.
>
> Across three pivotal phases, our dedicated team will leverage industry-leading frameworks to deliver a transformative, scalable solution that empowers your organization to navigate future challenges with confidence.

**After (Human consultant: 56 words, 0 tells)**
> **Scope and price**
>
> Between January 12 and February 6, we will rebuild Northstar Ops's 4-step signup flow, remove the API-key blocker on step 3, and deliver production Figma files plus React components. Fixed fee: $14,500 USD (50% on kickoff, 50% on handoff). Backend API endpoints and CRM webhook changes stay with your engineering team.

What changed: cut every filler noun ("excellence," "journey," "catalyst," "strategic goals," "frameworks," "solution") and replaced them with dates, deliverables, exact dollar fee, payment split, and an explicit exclusion.

---

## The 60-Second Mechanical Text Audit

Run these three passes on every email, slide, proposal, landing page, or article before publishing.

### Pass 1: Ctrl+F kill list (20 seconds)
Search and delete or rewrite every hit:
1. Em dash (U+2014) and en dash (U+2013).
2. Negative parallelism: `it's not`, `is not just`, `not just`, `not merely`, `rather than`, `less like`, `doesn't just`, `should not be confused`.
3. Throat-clearing and closers: `here's the thing`, `here's what`, `let's dive`, `at the end of the day`, `at its core`, `worth noting`, `in today's`, `the real upgrade`, `the catch is`, `whether you're`.
4. Wave 1 and Wave 2 words: `delve`, `tapestry`, `testament`, `landscape`, `leverage`, `robust`, `seamless`, `foster`, `pivotal`, `underscore`, `navigate`, `elevate`, `unlock`, `realm`, `interplay`, `intricate`, `comprehensive`, `meticulous`, `genuinely`, `crucial`, `additionally`, `furthermore`, `moreover`, `incredibly`, `absolutely`.
5. Copulative dodges and participial tack-ons: `serves as`, `stands as`, `boasts`, `highlighting`, `ensuring`, `empowering`, `reimagining`, `transformative`.
6. Inline bold-header bullet spam shaped like `- **Word:** sentence` repeated 3+ times in a row.

### Pass 2: Rhythm and weight check (20 seconds)
Read the draft out loud. Count words in five consecutive sentences: if all five fall between 12 and 20 words, cut one down to 4 to 7 words and combine two others into a concrete 25+ word sentence. Look at paragraph heights too: merge or trim when every block looks identical. Check sentence one: if it introduces the topic instead of stating a fact, claim, number, or observation, delete it.

### Pass 3: Specificity and spine check (20 seconds)
Underline every abstract noun (`strategy`, `efficiency`, `growth`, `workflow`, `experience`, `value`, `solution`). Replace at least half with the actual file, step, person, timestamp, dollar figure, or failure. Confirm the final sentence names a fact, boundary, or next action.

---

## Copy-Paste Block for Any AI Writing Agent

Paste this into your system prompt or project instructions:

```markdown
Writing rules (mandatory for all prose, UI copy, slides, emails, and proposals):
- Zero em dashes (U+2014) or en dashes (U+2013). Use periods, commas, colons, or parentheses.
- Zero negative parallelism ("it's not X, it's Y", "X, not Y", "not just X, but Y",
  "less X, more Y", "doesn't X, it Y", "rather than merely"). State the fact directly.
- Zero throat-clearing openers ("here's the thing", "here's what matters",
  "let's dive in", "in today's fast-paced", "whether you're", "it is worth noting").
- Zero false profundity closers ("at the end of the day", "the future belongs to",
  "the real upgrade is"). End on a concrete number, limit, or next action.
- Zero participial tack-ons (", highlighting...", ", ensuring...", ", fostering...").
- Zero copulative dodges ("serves as", "stands as", "boasts"). Write "is", "are", "has".
- Zero Wave 1/Wave 2 AI vocabulary spikes (delve, tapestry, testament, landscape,
  leverage, robust, seamless, foster, pivotal, underscore, navigate, elevate, unlock,
  realm, interplay, intricate, comprehensive, genuinely, roughly, plenty of, honestly,
  truly, crucial, additionally, furthermore, moreover, incredibly, absolutely).
- Zero repeated inline bold-header bullet lists ("- **Label:** sentence"). Write
  tight varied paragraphs or real tables when comparing parallel items.
- Zero rule-of-three adjective triads or forced 1-sentence LinkedIn-bro cadence.
- Vary sentence lengths deliberately (mix 4-8 word sentences with 22-30 word
  concrete ones). Use plain Anglo-Saxon verbs and real dates, names, prices, and
  exclusions. Take a clear point of view.
```
