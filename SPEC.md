# Brand Studio decisions

This is the durable agreement between the learner and agent. Keep it concise and update it only with agreed choices or actual evidence. `Not chosen yet` is a valid status. Persona cards are hypotheses unless supported by real research.

[LEARNING.md](LEARNING.md) holds the short, reviewable record of learner explanations and help received. Keep the brand decisions and implementation evidence here; link rather than duplicate them.

## Current stage

- Stage: BRAND-001 kept and merged.
- Current feature: `BRAND-001` — first branded storefront and live style guide.
- Status: Kept and merged into `main`; merge verified at commit `6c4d180`.
- Next small decision: No follow-up selected; choose one optional next cycle.
- Branch: `feature/brand-001`
- Issue: https://github.com/acm67-pixel/is117-brand-studio/issues/1

## Product boundary

The product is the same white T-shirt throughout the comparison. The baseline offers a size selector and temporary demo bag. No real orders, payment, accounts, or persistence. Keep product facts stable between directions; do not add unsupported claims about materials, manufacturing, sustainability, fit, delivery, scarcity, reviews, or sales.

## Audience hypotheses

The primary need guides the page. Give the secondary card one contrasting need to check that same page; keep both cards brief.

| Tiny card                             | Primary audience                                                           | Secondary audience                              |
| ------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------- |
| Person in a concrete situation        | A professional gamer preparing for team practice                           | A casual viewer choosing a low-key everyday tee |
| Goal or meaning they seek             | Team belonging and readiness                                               | Everyday versatility and personal ease          |
| Concern before choosing               | Whether the shirt fits the team-practice moment                            | Whether the design is too team-specific         |
| What the page should help them decide | Whether this shirt expresses team belonging and readiness                  | Whether the shirt can work beyond team practice |
| Evidence or assumption                | Assumption; not validated. Learner reason: “You can't win without a team.” | Assumption; not validated                       |

## Early brand brief

| Decision                                 | Agreement                                   |
| ---------------------------------------- | ------------------------------------------- |
| Brand name                               | Squad Goals                                 |
| One-sentence promise                     | Be ready for any challenge that awaits you. |
| Primary archetype: the brand's character | Hero                                        |
| Three voice traits                       | Confident, Motivating, Bold                 |
| One example line in this voice           | Get ready. Take the first move.             |
| Learner's predicted audience effect      | Inspiration                                 |

## Visual decision

Compare two small hero previews before building the whole page. Hold the product, headline, supporting copy, and action identical. Use specific real design references and annotate visual choices, intended effect, and risk.

A simple original SVG wordmark is enough. Show small-size and one-color presentations; they may use the same asset when it works.

| Item                                              | Agreement or evidence                                                                                                                            |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Shared headline / support / action                | “Get ready. Take the first move.” / “Be ready for any challenge that awaits you.” / “Choose a size”                                              |
| Modernist preview, reference, and annotations     | [Modernist hero](public/explorations/modernist.html); Edward McKnight Kauffer, drawing, 1934, V and A Museum no. E.3770-2004                     |
| Postmodernist preview, reference, and annotations | [Postmodernist hero](public/explorations/postmodernist.html); Super lamp prototype, Martine Bedin for Memphis, 1981, V and A Museum no. M.1-2011 |
| Chosen direction and reason                       | Postmodernist. The learner chose the action because it gets the visitor “amped to face the challenge.”                                           |
| Original SVG logo                                 | Kept: Squad Goals original SVG wordmark                                                                                                          |
| Monochrome and small-size variants                | Reviewed in the live style guide at 110px and with a one-color presentation                                                                      |
| Logo review at actual use size                    | Reviewed in the storefront header and live style guide                                                                                           |
| Shared palette, typography, spacing, and assets   | Postmodernist palette, Georgia display type, shared `styles.css`, and shared wordmark asset                                                      |

## Ethical persuasion

Choose two applications that help the visitor make a voluntary, informed decision. Record their real implementation and mechanism rather than a principle name alone. Required size selection or validation alone does not establish consistency. Do not invent social proof, scarcity, authority, or product facts.

| Principle   | Actual copy or interaction                                                                                 | Visitor benefit / factual support                                                                       |
| ----------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Reciprocity | Free styling tip: keep the tee simple for everyday wear or add a visible team color for practice           | Learner benefit: helps the visitor decide whether the tee fits team practice and everyday wear          |
| Consistency | Optional “I’m choosing this for team practice” checkbox changes the next action to “Add for team practice” | A voluntary prior choice follows into a relevant next step; no required enrollment or unsupported claim |

## BRAND-001 — first branded storefront and live style guide

**Scope:** turn the working neutral storefront into the chosen brand's first coherent page. Keep the existing size selector and demo bag usable. Do not add checkout or all future features.

Keep when:

- The learner has chosen the audience hypotheses, brief, visual direction, and logo; the page visibly expresses those choices.
- Two annotated hero directions compare modernist/postmodernist thinking with the same content and real source links.
- The selected SVG logo works at small size and in one color; the presentations may share one asset.
- The storefront and live style guide share CSS variables, typography, components, and assets; they do not drift into separate identities.
- Two ethical persuasion applications are visible and their claims are supportable.
- Prepared checks pass, the agent has reviewed the slice and discussed one actual check, and the learner has reported a browser impression plus keyboard/mobile observations.
- The issue, branch, commit, and PR explain this feature in the learner's repository; agreed decisions and actual evidence are saved here. The learner has approved keeping and merging the change, and the merge into `main` is verified. Publishing is a separate choice.

## Evidence

Write a short result and link only evidence that exists. A passing browser check is evidence for its assertions, not customer research or proof of full accessibility.

| Spec ID   | Files                                                                                                                                                                                                                                    | Issue / PR                                                                                                                                                            | Actual checks and observations                                                                                                                                                                                                                                                                                                                                  |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BRAND-001 | [public/index.html](public/index.html), [public/styles.css](public/styles.css), [public/assets/wordmark.svg](public/assets/wordmark.svg), [public/styleguide.html](public/styleguide.html), [public/explorations/](public/explorations/) | [Issue #1](https://github.com/acm67-pixel/is117-brand-studio/issues/1), [PR #2](https://github.com/acm67-pixel/is117-brand-studio/pull/2), merged at commit `6c4d180` | Final `npm run check` passed 7 server tests and 10 Chromium browser tests. Learner reported the revised page had “more visuals,” tab focus reached the team-practice checkbox, the narrow size controls were readable, and unselected size letters are readable in black. Saving `public/` files already triggers real-time browser refresh in development mode |

## Later

No follow-up is selected. After keeping `BRAND-001`, choose one next cycle: perhaps a brand story, a supported fit guide, or richer demo-bag behavior. Agree its scope and add one new spec ID at that time.
