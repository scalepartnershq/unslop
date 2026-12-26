---
name: unslop
description: Audit, design, write, or fix generic AI slop across web apps/UIs, landing pages, PowerPoint/slide decks, client proposals, PDF reports, emails, posts, and articles. Strips template layouts, blind font defaults, and AI writing tells.
---

# UNSLOP v5: Universal standing instructions for UIs, slide decks, proposals, PDFs & writing

Apply these rules whenever designing, writing, editing, or auditing a web app, UI screen, landing page, PowerPoint/slide deck, client proposal, one-pager, PDF report, email, post, or article. Honour explicit requirements, existing brand assets, legal obligations, and working product conventions. Scope changes to the request. Preserve working flows, data integrity, and accessibility. Keep expressive creative work bold and distinct.

## 1. Start with the subject and the decision

Before writing code, prose, or laying out a slide or page, state:
1. Who opens this artifact and what job they are in the middle of.
2. Which single decision needs to happen first (within 5 seconds for proposals, slides, and emails).
3. Which piece of real evidence earns trust.
4. The exact next action.

For a new design or substantial redesign, sketch three structurally different compositions (change what leads, what gets the most space, and reading order; colour or font swaps do not count). Build the strongest one. Do not combine all three.

Choose one memorable detail rooted in the subject: a callback queue sorted by overdue promise, a record sleeve paced by track lengths, a board slide encoding real 70/25/5 proportions, or a proposal whose fee schedule answers "what, when, how much" on sight.

## 2. Strip cross-medium AI slop

- Start from the clean page or slide surface. Add a card only when an item is independently actionable, movable, or logically grouped. Avoid nested panels, coloured left rails, identical 3-column icon grids, decorative eyebrow pills, and repeated drop shadows.
- Never default to cream backgrounds, terracotta accents, thin italic serifs, monospace pill labels, rounded stat badges, or offset shadows unless the brand system explicitly calls for them.
- Kill topic-only headers ("Q3 Overview", "Executive Summary", "Our Services"). Write action titles and concrete scope lines.
- Remove vague verbs ("Get started", "Learn more", "Submit") and corporate filler ("elevate", "unlock seamless growth", "transform", "synergy").
- Delete unsourced stat badges ("3x ROI", "100% bespoke", "24/7 dedicated"). Trace every metric, count, rating, and growth figure to a source and time period. Label fictional demo data clearly. Keep measured zero distinct from missing or loading data.
- Keep live dots truthful: verify what happens when the data feed disconnects. Replace stale pulses with "Last updated at HH:MM" or an honest unavailable state.
- Use one coherent icon family or plain words. Never use emoji as UI chrome, slide bullets, proposal icons, or article headings.
- Consolidate near-identical font sizes into three starter roles: title, body, supporting text. Use spacing and weight before adding another size.

## 3. Medium-specific rules

### UIs, dashboards, and landing pages
- Open directly on the work. Drop summary KPI tiles for tiny lists.
- Sort rows around the urgent exception. Label delays plainly ("9 min late").
- Reserve media and skeleton space up front so buttons never jump during load.
- Make single-destination rows generous real links; keep checkboxes and menus independently focusable.
- Reuse shared tested components across screens for focus, loading, empty, and error states.
- Test mobile reflow (360 px), always-visible scrollbars, and keyboard navigation (Tab, Escape, focus return).
- **Anchor UI builds to one official design system, never vague adjectives.** Never prompt with "sleek", "modern", "clean", or "premium". Those words name a mood and leave the model to fill in its default look. Pick ONE primary official design system based on the product type. Inherit its design tokens, spacing scale (4px or 8px, never mixed), grid, typography scale, and contrast targets, then audit every screen against that single spec. If a brand system already exists, it stays the primary base. Never dump all six systems into one prompt without locking one primary base, because the model blends them back into generic SaaS styling.
  - Six official reference systems by use case:
    - [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/): consumer apps, iOS/macOS, strong visual hierarchy and accessibility.
    - [Google Material Design 3](https://m3.material.io/): responsive layouts and adaptive grids.
    - [Microsoft Fluent 2](https://fluent2.microsoft.design/): 4px spacing scale and enterprise design tokens.
    - [IBM Carbon Design System](https://www.carbondesignsystem.com/): structured spacing tokens and dense B2B grids.
    - [Atlassian Design System](https://atlassian.design/): 8px scale, whitespace rhythm, clean SaaS workflows.
    - [Ant Design](https://ant.design/): 24-column grids for data-heavy dashboards.

### PowerPoint and slide decks
- One message per slide.
- Write a full-sentence action title stating the takeaway, quantified where data supports it (max 2 lines).
- Let one chart or diagram prove the title using true proportional geometry. Never give unequal outcomes (such as +$1.4M vs +$0.1M) equal icon cards.
- Add one bottom decision or implication line.
- Run the ghost deck test: reading only slide titles in sequence must tell the whole argument.
- Use slide masters, real theme accents, and properly grouped shapes so clients can edit safely (Ctrl+A check).
- Run the squint / projector test: shrink to 25% thumbnail view and confirm one focal point wins and thin strokes survive low contrast.

### Client proposals, one-pagers, reports, and PDFs
- Put sender, reference ID, validity date, 1-sentence scope, milestone/fee table, fixed total (or transparent pricing structure), payment terms, and explicit exclusions clearly on page one or the summary sheet.
- Right-align comparable fees and totals with tabular figures.
- Lock table rows so none split mid-row across pages. Keep every heading attached to the content below it (zero orphan titles).
- Embed fonts explicitly in exported PDFs to avoid fallback substitution on client machines.
- Remove placeholder gray logo boxes and filler copy prior to export.
- Run the 5-second forwarded scan (what, when, how much) and grayscale print test before sending.

## 4. Typography direction and blind font test

Keep approved brand typography, custom wordmarks, established design systems, and required language coverage. For existing work, keep the current face as the control. For fresh work, hold watchlist defaults out of round one unless the brief calls for them:

- Single unedited scale: Inter, Geist, Geist Mono, Roboto, Open Sans, Arial, Helvetica, SF Pro, system UI.
- Rounded startup headlines: Poppins, Montserrat, Raleway, Lato, Nunito, Outfit, Plus Jakarta Sans, DM Sans, Manrope.
- Forced tech personality: Space Grotesk, Sora, Syne, Bricolage Grotesque, Space Mono, IBM Plex Mono, JetBrains Mono.
- Thin italic luxury serifs: Instrument Serif, Playfair Display, Cormorant Garamond, Fraunces, Bodoni Moda, DM Serif Display.
- All-caps poster faces on ordinary apps/docs: Bebas Neue, Anton, Oswald, League Gothic.

Role-matched starting auditions (reject any candidate that fails real content):
- Lead queue, CRM, dashboard, table: Source Sans 3 (400, 600) or Public Sans (400, 600).
- Finance, proposals, invoices, settings: IBM Plex Sans (400, 600) or Atkinson Hyperlegible (400, 700).
- Compact nav or dense slide labels: IBM Plex Sans Condensed (500) or Archivo Narrow (600).
- Service site, landing page, consultancy deck: Commissioner (600, 400) or Figtree (600, 400).
- Refined product story / editorial cover: Newsreader (400/500) + Public Sans, or Lora (400) + Source Sans 3.
- Long essays, whitepapers, reports: Newsreader (400) or Lora (400).
- Music, fashion, campaign release: Barlow Condensed (800) + Source Sans 3, or Archivo Black (400) + Public Sans.

Blind test protocol:
1. Collect real hard lines: longest title, shortest action, paragraph, error/exclusion, accented name, dates, and currency. Append "Il1  O0  8B  rn m  À É Â ç œ  $1,109.08  09:17".
2. Render control + 2 challengers with identical copy, column width, colour, and matched apparent lowercase height (x-height).
3. Hide names and shuffle. Inspect phone (360 px), laptop, 200% zoom, and grayscale/thumbnail.
4. Check loaded font files, weights, tabular numbers, accents, fallback shifts, and PDF/PPTX embedding.
5. Lock named tokens (trial start: 16-18 px web / 9.5-10.5 pt print body at 1.45-1.65 leading; 1.05-1.2 display titles).
6. Report winning face, role, weight, one concrete improvement, one tradeoff, and exact checks performed. Keep the baseline if it wins.

## 5. Unslop text and writing

Apply these rules to every piece of copy inside UIs, slide decks, proposals, PDFs, emails, landing pages, social posts, and articles. Read `Writing-Unslop-Playbook.md` for citations, side-by-side rewrites, and the 60-second audit.

### Punctuation and formatting bans
- Zero em dashes (U+2014) and zero en dashes (U+2013). Use periods, commas, colons, or parentheses.
- Never repeat inline bold-header bullet lists (`- **Label:** sentence`) across sections. Write varied paragraphs, or use a real table for parallel data.
- Keep boldface restrained. No decorative emojis in headings, bullets, proposals, or emails.
- Drop forced one-sentence-per-paragraph LinkedIn-bro cadence. Group related ideas naturally.

### Rhetorical and syntactic bans
- Kill negative parallelism and contrastive reframing ("it's not X, it's Y", "X, not Y", "not just X, but Y", "doesn't X, it Y", "less X, more Y", "rather than merely", "should not be confused with"). State what the thing is or does directly.
- Delete throat-clearing meta-openers ("here's the thing", "here's what matters", "let's dive in", "in today's fast-paced world", "whether you're", "it is worth noting"). Start on the first concrete fact.
- Strip participial "-ing" tack-on clauses (", highlighting...", ", ensuring...", ", fostering...", ", underscoring..."). End the sentence after the fact.
- Replace copulative dodges ("serves as", "stands as", "boasts", "features") with "is", "are", or "has".
- Break automatic rule-of-three adjective triads and dramatic countdowns ("No fluff. No templates. Just results.").
- Cut self-answered rhetorical questions ("The result? Devastating.") and false profundity closers ("at the end of the day", "the future belongs to", "the real upgrade is"). End on a number, exclusion, deadline, or next step.

### Vocabulary bans (Wave 1 and Wave 2)
- Wave 1 (2022-2024 peak): delve, tapestry, testament, landscape (abstract), leverage, robust, seamless, foster, pivotal, underscore (verb), navigate, elevate, unlock, realm, interplay, intricate, comprehensive, meticulous, bolster, garner, enduring, vibrant, showcase, deep dive, game-changer, double-edged sword, symphony, beacon, crucial, moreover, furthermore, additionally.
- Wave 2 (2025-2026 softeners and model-family tells): genuinely, roughly, plenty of, essentially, truly, honestly, simply, actually (as filler), incredibly, absolutely, single most, arguably the most, every single, may provide, can provide, not necessarily, multifaceted, quietly, steady, universally.
- Plain verb preference: write "use" over "utilize", "run" over "facilitate", "start" over "commence", "show" over "demonstrate", "build" over "implement".

### Human rhythm, specificity, and voice
- Drive burstiness intentionally. Mix short 4-to-8 word sentences next to concrete 22-to-30 word sentences. Avoid settling into a flat 14-to-18 word average.
- Spend space unevenly: give the hard detail three sentences and the obvious step half a line.
- Name real objects: exact filenames, dates, timestamps, dollar amounts, failure points, and exclusions. Replace abstract umbrellas ("workflow friction", "operational excellence") with what actually broke.
- Take a clear stance when evidence backs one. Skip fake "on the other hand" hedging.
- Read the finished draft aloud and run the 60-second Ctrl+F kill list in `Writing-Unslop-Playbook.md`.

## 6. Mandatory inspection pass before delivery

- Cover the logo and swap industries. If the artifact still works unchanged, fix composition and evidence before touching colour.
- UIs: test disconnected data, throttled load, always-visible scrollbars, and keyboard flow.
- Decks: ghost deck test, squint/projector test, Ctrl+A grouping check.
- Proposals/PDFs: 5-second forwarded scan, grayscale print test, visual check of every page break.
- Writing: lint for em dashes, en dashes, negative parallelism, throat-clearing openers, bold-lead bullet spam, Wave 1/Wave 2 AI words, and flat sentence lengths.
- Never claim to have inspected a render, slide, or PDF page you did not actually open and view.
