# Sources, credits, and editorial boundaries (Unslop v3)

## AI writing tells & linguistics research

- [Wikipedia, Signs of AI writing (WikiProject AI Cleanup)](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and [Style subpage](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style). Community-maintained taxonomy covering WP:AIVOCAB, WP:AIBOLD, WP:AILIST, WP:AIEMOJI, WP:AICURLY, negative parallelism, rule of three, copulative avoidance, superficial participial analyses, and historical em dash shift (2022 to Sept 2026).
- [Graphite Growth, AI Tells (Sept 16, 2026)](https://graphite.io/research/ai-tells). Matched corpus comparing 10,000 pre-ChatGPT web articles from Common Crawl against 90,000 AI-generated articles (10,000 each from GPT-4.1, GPT-5, GPT-5.6 Sol, GPT-6 Astra, Claude Opus 4, 4.6, 5, Gemini 2.5 Pro, and 3.1 Pro across 9,984 aligned topics). Found nearly 13,000 tells beyond the em dash, 65% unique to one model family, and Jensen-Shannon divergence showing every model sits closer to another model than to human prose.
- [Kobak et al., Delving into LLM-assisted writing in biomedical publications through excess vocabulary (Science Advances, 2025; PubMed 40601754)](https://pubmed.ncbi.nlm.nih.gov/40601754/). Excess vocabulary analysis across 15+ million PubMed abstracts (2010 to 2024), estimating at least 13.5% of 2024 abstracts were processed with LLMs (up to 40% in some subcorpora).
- [Liang et al., Quantifying large language model usage in scientific papers (Nature Human Behaviour, 2025; Stanford arXiv:2404.01268)](https://arxiv.org/abs/2404.01268). Systematic analysis of 1,121,912 preprints and published papers showing LLM modification reaching 17.5% in computer science abstracts (vs up to 6.3% in mathematics and *Nature* portfolio).
- [Juzek and Ward, Why Does ChatGPT "Delve" So Much? (Florida State University, arXiv:2412.11385)](https://arxiv.org/abs/2412.11385). Formal isolation of 21 overrepresented words (including delve, intricate, underscore) investigating sources of lexical overrepresentation.
- [TextPulse, Sentence-Length Burstiness in AI Rewriting (Aug 21, 2026)](https://textpulse.ai/research/ai-burstiness-sentence-length). Comparison of 60,779 human academic texts against rewrites from eight model configurations across six families. Human mean sentence-length CV: 0.449; AI rewrite mean: 0.376; 79.3% of AI rewrites flattened rhythm (up to 98.5% for the strongest flattener).
- [Zavus, Signs of AI writing: the 2026 list (Sept 2026)](https://zavus.ai/guides/signs-of-ai-writing/). Separate rewrite and scratch-draft benchmarks tracking Wave 1 decline (delve, tapestry, testament near zero), Wave 2 surge (genuinely 12.5x rewrite, roughly 7.7x, honestly 8.3x scratch, whether you're 7.1x scratch), model-specific em dash rates, and sentence-length CV.
- [Brandon Lazovic, Negative Parallelism in AI Writing (July 21, 2026)](https://brandonlazovic.dev/articles/llm-negative-parallelism-tic/) synthesizing reporting from *The Atlantic* (July 2026, quoting OpenAI model behavior PM Laurentia Romaniuk on "contrastive phrasing"), *Barron's* (corporate usage >4x from 2023 to 2025), and *The Washington Post* (328,744 ChatGPT messages: 6% contrastive phrasing, em dashes climbing from under 10% to over 50% by July 2025).
- [Paul Graham on X (Sept 5, 2026)](https://x.com/paulg/status/2096291254896054614). Observation on concision under LLM abundance.

## Cross-medium AI slop & effectiveness research

- [BetterUp Labs and Stanford Social Media Lab, Workslop (Sept 2025)](https://www.betterup.com/workslop). Online survey of 1,150 full-time U.S. desk workers. Found 40% reported receiving workslop in the prior month, averaging about 2 hours to resolve each incident (estimated by BetterUp at $186/month per employee, ~$9M/year for a 10,000-person company).
- [Plagio, 247-site comparison](https://plagio.dev/blog/ai-design-tells-measured). 122 AI builder showcase pages vs 125 sites classed as handmade. Repeated identical cards 41% vs 20%, three or six matching cards 30% vs 11%, default Tailwind shadows 27% vs 5%, small caps above section titles 25% vs 5%, pill above headline 17% vs 4%, feature icons on tinted tiles 11% vs 1%, purple primary button 6% vs 5%. Vendor comparison, unmatched industries, overlapping categories.
- [HumanSignal, ten-model case study](https://humansignal.com/blog/ai-has-a-house-style-we-measured-it-across-10-labs/). Ten models across ten briefs. Inter appeared in 47% of type systems, IBM Plex Mono in 30%; 8 of 10 models picked deep teal on a medical brief (several trying to avoid predictable blue).
- [Nielsen Norman Group, How Users Read on the Web (1997)](https://www.nngroup.com/articles/how-users-read-on-the-web/). Eyetracking finding that 79% of test users scanned new web pages and 16% read word-by-word.
- [Nielsen Norman Group, AI prototyping evaluation](https://www.nngroup.com/articles/ai-prototyping/). Qualitative context on default patterns competing with the user's real task.

## Slide decks & proposals / PDFs

- [InfoDiagram, AI Slop in Presentations (Dec 2026)](https://blog.infodiagram.com/2026/12/ai-slop-presentation-slides.html). Practitioner checklist of repeated box layouts, stacked subtitles, colored sidebars, decorative icons, ungrouped shapes, and hard-coded colors.
- [Power-user, Action titles: how consultants write slide titles](https://www.powerusersoftwares.com/post/action-titles-slide-titles-consultants). Topic title vs full-sentence action title examples and ghost deck test.
- [DEV Community, Five AI PDF proposal tools test (Nov 2026)](https://dev.to/karthik_dc5e9e82613eb2418/i-tried-making-a-client-ready-pdf-proposal-with-5-ai-tools-most-of-them-looked-embarrassing-345f). Observed failure modes: inconsistent heading sizes, tables splitting mid-row, blank logo boxes, unaligned price columns, orphan headings, and non-editable exports.

## UI checklists & upstream credits

- Gokhan Kurt (@gkurttech), [How to unslop your UI, part 1](https://x.com/gkurttech/status/2136014514784989589) and [part 2](https://x.com/gkurttech/status/2136422260567314558). Two ten-point demonstrations. No clips or screenshots redistributed.
- [gwevans, deslop-ui](https://github.com/gwevans/skills/blob/main/skills/deslop-ui/SKILL.md). Reviewed GitHub blob 7b3ef0d57e1a6cb4e2e9d997171a5dd97e48225b. Separate upstream project. No affiliation or endorsement.

## Typography references

- [Source Sans 3 by Adobe](https://github.com/adobe-fonts/source-sans), [Newsreader by Production Type](https://github.com/productiontype/Newsreader), and [Atkinson Hyperlegible by Braille Institute](https://www.brailleinstitute.org/freefont/).
- [W3C text spacing (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html) and [web.dev font best practices](https://web.dev/articles/font-best-practices).
- Embedded fonts in Type-Lab.html come from [Fontsource](https://fontsource.org/): 24 families, 106 Latin regular-style font files with package metadata, copyrights, and OFL 1.1 licences embedded.
- All four side-by-side design demonstrations (Dispatch, Ari North, Q3 Regional Board Slide, Northstar Ops Proposal) and all three writing rewrites use fictional sample content.
