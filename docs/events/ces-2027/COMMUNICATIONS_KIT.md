# CES® 2027 communications kit — draft

Status: **draft for review, for [issue #35](https://github.com/Pick-Your-AI/.github/issues/35). Not approved. Not print-ready.** Do not print, order or hand out anything from this file. This draft does not decide printing or apparel.

## Tags

- **[published]**: the text is on `main` in [`profile/README.md`](../../../profile/README.md) or in the approved [brand kit boilerplate](https://github.com/Pick-Your-AI/pick-your-ai-brand-kit/blob/main/boilerplate.md). You can use it.
- **[needs approval]**: the text comes from the claim table in [website PR #367](https://github.com/Pick-Your-AI/pick-your-ai-website/pull/367) (open draft, no reviews) or the rehearsal record in [website PR #401](https://github.com/Pick-Your-AI/pick-your-ai-website/pull/401) (open draft). A reviewer must approve it before use.
- **[gap]**: we do not have the fact. A person must supply it.

Remove the tags from the visitor copy before a proof. All amounts in the demo are synthetic fixture output. They are not prices, quotes or capacity results.

## 1. 30-second pitch (spoken)

Use the pitch only in a normal conversation that the other person wants. Do not pitch in booths or aisles. See the [CES terms check](https://claude.ai/artifact/BQuRQTVwyeKv2e9d38TgrZ).

About 60 words, about 25 seconds. Not tested with a newcomer.

> Pick Your AI is a volunteer project, being set up as a non-profit. We build a web-based builder for complete AI stacks, in the spirit of a PC parts list. Choose a workload, then models and infrastructure, and see compatibility, costs and evidence. Unknown compatibility is never treated as compatible. The preview at pickyour.ai uses synthetic demonstration data. [published: brand kit medium and long boilerplate]

Optional last line, add when known: "Next, we [gap: next milestone and date, from the owners of website #15 and catalog-pipeline #59]."

## 2. Phone screen (main piece at CES)

Attendees may not hand out printed matter at CES venues. Show this screen on a team member's own phone, only in a conversation that the other person wants.

- Dark theme. Horizontal lockup `lockup-horizontal-on-dark.svg`, unchanged.
- Build a compatible AI stack [published: from the formal title; the logo carries the name]
- QR code on a white tile with a quiet zone. [gap: target not decided. Options in PR #367: `/`, `/templates`, or a pinned `/shared` link]
- pickyour.ai
- The preview uses synthetic demonstration data. [published]

## 3. Contact card (only when a person asks)

A person decides if we bring paper cards (CES terms check, item 1b). If we do, give one only when a person asks in a conversation.

Front, two columns:

- Left: horizontal lockup `lockup-horizontal-on-light.svg`, unchanged; "Build a compatible AI stack"; pickyour.ai. Do not repeat the name beside the logo.
- Right: QR, with the fallback URL as text under it. [gap: target]

Back:

- Seven tiers as tier boxes, the three optional tiers dashed, in two rows. [published: profile "Seven tiers"; the short box labels need approval]
- Research and code are open on GitHub: github.com/Pick-Your-AI [published: long boilerplate]
- The preview uses synthetic demonstration data. Its results are not recommendations or current vendor quotes. [published]

## 4. One-page handout (US Letter, after the show)

Do not hand out this page at any CES venue or event. Use it after the show, by email on request, or as a page on pickyour.ai.

**Title:** Pick Your AI — Build a compatible AI stack [published]

**What it is.** Pick Your AI is a volunteer project, being set up as a non-profit. We build a web-based builder for complete AI stacks, in the spirit of a PC parts list. [published: medium boilerplate]

**The problem.** Model licences, context limits, GPU memory, engine support, hosting regions and prices limit each other. A model may not fit a GPU. An engine may not support a format. [published: profile "The problem"]

**In the preview today.**

- A public preview at pickyour.ai. It uses synthetic demonstration data. [published]
- Choose a workload, then models and infrastructure, and see compatibility, costs and evidence. [published: medium boilerplate]
- Unknown compatibility is never treated as compatible. [published: long boilerplate]
- It runs in a phone browser. [needs approval: claim 6; emulation only, no real phone test]

**Not in the preview yet.** A real catalog, real prices, a voice picker and offline use. [PR #367 claims 8 to 10]

**What is next.** [gap: next milestone. Real-data work is in website #15 and catalog-pipeline #59; both are open.]

**Get involved.**

- Try the preview: pickyour.ai
- Read and contribute: github.com/Pick-Your-AI
- [gap: follow-up channel for people we meet at CES]

**Seven tiers.** A row of seven boxes, with the three optional tiers drawn dashed. [published: profile "Seven tiers"]

**QR block.** QR code and the fallback URL as text. [gap: target]

**Footer:** Preview uses synthetic demonstration data. No validated recommendations, current vendor quotes or live catalog. [published]

Do not add the words CES or CTA, CES or CTA logos, "exhibitor" or "partner" words, funding or legal status beyond the approved wording, vendor names or logos, benchmarks, prices, user numbers or the PCPartPicker name or logo.

## 5. Short deck (5 slides)

Do not present this deck or the demo at a CES venue, or at an event linked to CES, without contracted space or CTA's written permission.

Dark theme (brand kit decision 0004: slides default to dark). Use `lockup-stacked-on-dark.svg` on the title slide. Status boxes carry a word and a colour. Use a simple diagram, not product screenshots, on slides 1 and 2.

1. **Why AI stacks are hard.** Licences, context, GPU memory, engines, hosting and prices limit each other. [published]
2. **How Pick Your AI works.** Seven tiers, from configuration to deployment and operations. Tiers limit each other in both directions. [published]
3. **The demo.** Starter "Self-hosted open model on one GPU (demo)". Result: 2 checks unknown, readiness Blocked, synthetic estimate $793.00 / 30 days, labelled "Not a quote". [needs approval: claim 4; values matched the live build `e455d97` on 2026-12-10 per PR #401] Say "an error-level rule that we could not decide", not "it failed". Show the "Synthetic" label beside every amount.
4. **Evidence roadmap.** Research collects sourced facts and dated prices under a versioned contract. Merged research does not automatically become catalog data. [published] Next milestone: [gap].
5. **Try it and join.** pickyour.ai, github.com/Pick-Your-AI, QR [gap].

## 6. Visual specification (from the brand kit)

| Item | Rule | Source |
| --- | --- | --- |
| Name | Write "Pick Your AI". Formal titles use "Pick Your AI — <Thing>". Do not make new taglines. | `name-and-usage.md` |
| Logo | Copy kit files unchanged. Horizontal lockup on the card and handout, stacked lockup on slides, `mono-navy` files for one-colour print. Keep clear space of a quarter of the mark height. | `logo/README.md` |
| Minimum print size | Mark and horizontal lockup: 6 mm mark height. Stacked lockup: 16 mm total height. Below that, use the mark alone. | `logo/README.md` |
| Colours | Brand teal `#0f766e` and amber `#fbbf24` only in the logo and illustrations. Light-theme text `#12302e`. No colour outside the kit palette. | `colours.md` |
| Synthetic label | Violet "synthetic" status colours, always with the word "Synthetic". Never colour alone. | `colours.md` |
| Type | Space Grotesk for headings, DM Sans for body text, IBM Plex Mono for labels and figures. | `typography.md` |
| Themes | Screen pieces (phone, slides) dark. Print pieces (card, handout) light. | decision 0004 |
| Contrast | WCAG 2.2 AA, 3:1 for meaningful outlines. The amber dot is for graphics only, not text. | `colours.md`, `AGENTS.md` |
| Print body size, QR size | [gap: confirm with a full-size proof and a QR scan, as issue #35 asks] | — |

## 7. Claim-to-source table

| # | Claim in the kit | Status | Source |
|---|---|---|---|
| A | Volunteer project, being set up as a non-profit | published (exact wording only) | Brand kit boilerplate |
| B | Preview uses synthetic demonstration data; not recommendations or vendor quotes | published (must say) | Profile README; PR #367 claim 3 |
| C | Seven tiers; three optional | published (as "intended") | Profile README |
| D | See compatibility, costs and evidence | published | Brand kit medium boilerplate |
| E | Unknown compatibility is never treated as compatible | published | Brand kit long boilerplate; PR #401 guard spec |
| F | $793.00 / 30 days, only as a synthetic estimate | needs approval | PR #367 claim 4; PR #401 |
| G | Runs in a phone browser | needs approval (qualified) | PR #367 claim 6; emulation only |
| H | Accessible | not used | PR #367 claim 7: no audit |
| I | Real catalog, real prices, voice, offline | do not use | PR #367 claims 8 to 10 |
| J | Next milestone | gap | Owners of website #15 and catalog-pipeline #59 |
| K | Funding or sponsor wording | not used | No reviewed Sustainability wording for the kit |

## 8. Open decisions

1. Approve or change claims F and G (website demo owner, through PR #367).
2. QR target and printed fallback URL (PR #367 decision 3).
3. Next milestone wording.
4. Follow-up channel for CES contacts.
5. Brand review of the layouts against section 5.
6. CES terms: see the [CES terms check](https://claude.ai/artifact/BQuRQTVwyeKv2e9d38TgrZ). A person decides on paper cards (item 1b) and confirms that the team attends without contracted space.
7. Newcomer test of the pitch and handout: not done.
8. Full-size print proof and QR scan, signed out: not done.
9. Printing and apparel: not in this draft. Keep quotes private. Get separate approval before any order or distribution.

CES® is a registered trademark of the Consumer Technology Association. Pick Your AI is not affiliated with or endorsed by CTA or CES.
