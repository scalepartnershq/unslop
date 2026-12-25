# Typography direction for UNSLOP

Apply this to new designs and redesigns. Keep approved brand typography, custom wordmarks, established app systems and required language coverage. For an existing interface, keep the current face as a control. For new work, exclude the watchlist from the first round unless the brief calls for it. Keep system fonts in fallback stacks and native controls where appropriate.

## Catch the defaults

This is a studio watchlist, not a ranking or an AI detector. A typeface can be excellent and still be the wrong automatic choice.

- Inter, Geist, Geist Mono, Roboto, Open Sans, Arial, Helvetica, SF Pro, system UI. Watch for one unedited scale doing every job.
- Poppins, Montserrat, Raleway, Lato, Nunito, Outfit, Plus Jakarta Sans, DM Sans, Manrope. Watch for the rounded startup headline repeated across unrelated projects.
- Space Grotesk, Sora, Syne, Bricolage Grotesque, Space Mono, IBM Plex Mono, JetBrains Mono. Watch for forced tech personality, especially tiny tracked labels over every heading.
- Instrument Serif, Playfair Display, Cormorant Garamond, Fraunces, Bodoni Moda, DM Serif Display. Watch for a thin italic word dropped into every headline to suggest luxury.
- Bebas Neue, Anton, Oswald and League Gothic. Watch for all-caps event posters imposed on ordinary apps.

Never trade a familiar, readable family for a stranger one just to be different. No automatic replacements. Apply the same scrutiny to every candidate below. Look at the last few projects if available and avoid repeating a pairing unless the brand system calls for it.

## Choose by the hardest job

| Job | Audition first | Alternative | Reject a candidate if |
|---|---|---|---|
| Lead queue, CRM or table | Source Sans 3, 400 and 600 | Public Sans, 400 and 600 | Names, times or totals merge at real density. |
| Finance, complex settings | IBM Plex Sans, 400 and 600 | Atkinson Hyperlegible, 400 and 700 | I, l, 1 or 0, O are too easy to confuse. |
| Compact secondary navigation | IBM Plex Sans Condensed, 500 | Archivo Narrow, 600 | The letters feel pinched or labels clip when enlarged. Prefer a shorter label first. |
| Service site or consultancy | Commissioner, 600 and 400 | Figtree, 600 and 400 | The full offer reads like a generic hero or the subhead falls apart on mobile. |
| Refined product story | Newsreader, 400 or 500 with Public Sans for controls | Lora, 400 with Source Sans 3 | Fine strokes vanish on a photo, the heading clashes with the wordmark or prices lose clarity. |
| Editorial and essays | Newsreader, 400 | Lora, 400 | A whole paragraph tires the eye. Read the italics, quotes and footnotes. |
| Music, culture or fashion release | Barlow Condensed, 800 with Source Sans 3 | Archivo Black, 400 with Public Sans | The headline overwhelms the work or consumes the phone. Reserve display faces for short titles. |

These are starting points. Choose a face for each role only if it wins on the real content. One family can be enough. Start with two or three weights. Use a second family only for a visible change of voice or function. Avoid a decorative third mono. Reserve monospaced type for machine strings, code or a genuinely fixed-width task.

## Prove the switch

1. Collect the actual longest heading, shortest action, a paragraph, a name with accents, an error and any dates or amounts. Add “Il1  O0  8B  rn m  À É Â ç œ  $1,109.08  09:17”. Test every required script separately.
2. Render the current system and two challengers with identical copy, column widths, colours and hierarchy. Start at the same nominal size. Then equalise apparent lowercase height and visual weight. Tune line height and tracking for each. Compare at 360 px and a laptop width. Inspect at 200% zoom and narrow reflow. Avoid forcing desktop line breaks onto mobile.
3. Hide the names and shuffle. Check identity, first read, small text, number scanning, wraps and layout stability. Read real paragraphs. Never pick a face from an alphabet specimen alone. Reject missing glyphs, faux weights, critical truncation and inaccessible contrast. If nobody wins, fix hierarchy and spacing, then keep the stronger baseline.
4. Check the font file actually rendered. Verify loaded weights, accents and punctuation, unavailable-font fallback and slow loading. Load only needed files or variable ranges. Confirm the source permits the intended embedding. Apply tabular figures only where repeated numbers need alignment and the face supports them. Keep normal tracking in ordinary body copy. Avoid fabricated bold or italics.
5. Set named roles in the existing design tokens. As a starting trial, try 16-18 px body at 1.45-1.65 line height, 14-16 px functional text and 1.05-1.2 for large headlines. Adjust for x-height, accents, language and context. Never shrink to hide overflow. Check browser text spacing overrides, focus, load failure and reduced viewport widths.
6. State the winning face, role, weight, one observed improvement, one tradeoff and checks actually performed. When rendering is unavailable, label recommendations provisional.

## Revision prompt

Keep the strongest part of this design. Audit the actual loaded fonts, type sizes, weights and line breaks. Identify where the type feels generic and where the problem is composition. Render two challengers beside the baseline using identical copy. Hide their names, compare at phone and laptop sizes, and reject any regression in readability, character coverage or functionality. Implement the winner across shared components, then inspect again. Leave the current family in place if the alternatives lose. Tell me what visibly improved.
