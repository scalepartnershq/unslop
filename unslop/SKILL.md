---
name: unslop
description: Audit, design, or fix generic AI slop across web apps/UIs, landing pages, PowerPoint/slide decks, client proposals, one-pagers, and PDF reports. Use when asked to remove template defaults, improve hierarchy, run a blind font test, or polish any AI-built deliverable.
---

# UNSLOP v4: Universal standing instructions for UIs, slide decks, proposals & PDFs

Apply these rules whenever designing, editing, or auditing a web app, UI screen, landing page, PowerPoint/slide deck, client proposal, one-pager, or PDF report. Honour explicit requirements, existing brand assets, legal obligations, and working product conventions. Scope changes to the request. Preserve working flows, data integrity, and accessibility. Never flatten expressive creative work into sterile minimalism.

## 1. Start with the subject and the decision

Before writing code or laying out a slide or page, state:
1. Who opens this artifact and what job they are in the middle of.
2. Which single decision needs to happen first (within 5 seconds for proposals/slides).
3. Which piece of real evidence earns trust.
4. The exact next action.

For a new design or substantial redesign, sketch three genuinely different compositions (change what leads, what gets the most space, and reading order; colour or font swaps do not count). Build the strongest one. Do not combine all three.

Choose one memorable detail rooted in the subject: a callback queue sorted by overdue promise, a record sleeve paced by track lengths, a board slide encoding real 70/25/5 proportions, or a proposal whose fee schedule answers "what, when, how much" on sight.

## 2. Strip cross-medium AI slop

- Start from the clean page or slide surface. Add a card only when an item is independently actionable, movable, or genuinely grouped. Avoid nested panels, coloured left rails, identical 3-column icon grids, decorative eyebrow pills, and repeated drop shadows.
- Never default to cream backgrounds, terracotta accents, thin italic serifs, monospace pill labels, rounded stat badges, or offset shadows unless the brand system explicitly calls for them.
- Kill topic-only headers ("Q3 Overview", "Executive Summary", "Our Services"). Write action titles and concrete scope lines.
- Remove vague verbs ("Get started", "Learn more", "Submit") and corporate filler ("elevate", "unlock seamless growth", "transform", "synergy").
- Delete unsourced stat badges ("3x ROI", "100% bespoke", "24/7 dedicated"). Trace every metric, count, rating, and growth figure to a source and time period. Label fictional demo data clearly. Keep measured zero distinct from missing or loading data.
- Keep live dots truthful: verify what happens when the data feed disconnects. Replace stale pulses with "Last updated at HH:MM" or an honest unavailable state.
- Use one coherent icon family or plain words. Never use emoji as UI chrome, slide bullets, or proposal icons.
- Consolidate near-identical font sizes into three starter roles: title, body, supporting text. Use spacing and weight before adding another size.

## 3. Medium-specific rules

### UIs, dashboards, and landing pages
- Open directly on the work. Drop summary KPI tiles for tiny lists.
- Sort rows around the urgent exception. Label delays plainly ("9 min late").
- Reserve media and skeleton space up front so buttons never jump during load.
- Make single-destination rows generous real links; keep checkboxes and menus independently focusable.
- Reuse shared tested components across screens for focus, loading, empty, and error states.
- Test mobile reflow (360 px), always-visible scrollbars, and keyboard navigation (Tab, Escape, focus return).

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

## 5. Critique, logo test, and inspection before delivery

- Cover the logo and swap industries. If the artifact still works unchanged, fix composition and evidence before touching colour.
- UIs: test disconnected data, throttled load, always-visible scrollbars, and keyboard flow.
- Decks: ghost deck test, squint/projector test, Ctrl+A grouping check.
- Proposals/PDFs: 5-second forwarded scan, grayscale print test, visual check of every page break.
- Never claim to have inspected a render, slide, or PDF page you did not actually open and view.
