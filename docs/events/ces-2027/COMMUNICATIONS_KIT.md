# CES 2027 communications kit — draft

Status: **draft for review, for [issue #35](https://github.com/Pick-Your-AI/.github/issues/35). Not approved. Not print-ready.** Do not print, order or hand out anything from this file. This draft does not decide printing or apparel.

## Tags

- **[published]**: the text is on `main` in [`profile/README.md`](../../../profile/README.md). You can cite it.
- **[needs approval]**: the text comes from the claim table in [website PR #367](https://github.com/Pick-Your-AI/pick-your-ai-website/pull/367) (open draft, no reviews) or the rehearsal record in [website PR #401](https://github.com/Pick-Your-AI/pick-your-ai-website/pull/401) (open draft). A reviewer must approve it before use.
- **[gap]**: we do not have the fact. A person must supply it.

All amounts in the demo are synthetic fixture output. They are not prices, quotes or capacity results.

## 1. 30-second pitch (spoken)

About 75 words. Not tested with a newcomer.

> Pick Your AI is an open project. We build a web tool that helps you plan an AI stack part by part, like a PC build. [published] You pick a workload, a model, a runtime and hardware. The tool checks your picks against shared compatibility rules. [needs approval: claim 1] If it does not know, it says "unknown", not "compatible". [needs approval: claim 2] The preview uses synthetic demo data, not real prices. [published, must say] Try it at pickyour.ai.

Next milestone line, add when known: "Next, we [gap: next milestone and date, from the owners of website #15 and catalog-pipeline #59]."

## 2. Contact card (two sides)

Front:

- Pick Your AI [mark: brand kit `logo/mark.svg` v1.0.0; needs brand review]
- Build a compatible AI stack, part by part. [published: profile banner alt text]
- pickyour.ai
- QR: [gap: target not decided. Options in PR #367: `/`, `/templates`, or a pinned `/shared` link]

Back:

- Configuration · Models · Infrastructure · Retrieval · Agents · Training · Deployment [published: seven tiers; T3 to T5 optional]
- Open project, MIT licence: github.com/Pick-Your-AI [published]
- The preview uses synthetic demonstration data. Results are not validated recommendations or current vendor quotes. [published]
- Fallback URL under the QR: [gap: same as the QR target, printed as text]

## 3. One-page handout (US Letter)

**Title:** Pick Your AI: plan an AI stack, part by part

**Who it is for.** People who must choose how models, compute, hosting and tools fit together. [published, paraphrase]

**The problem.** Model licences, context limits, GPU memory, engine support, hosting regions and prices limit each other. A model may not fit a GPU. An engine may not support a format. [published]

**What works today.**

- A public preview at pickyour.ai. It uses synthetic demo data. [published]
- You can choose parts across layers and see a compatibility status and a cost estimate. [needs approval: claims 1 and 4]
- Missing evidence shows as "unknown" and blocks the build. It never shows as a pass. [needs approval: claim 2]
- It runs in a phone browser. [needs approval: claim 6; emulation only, no real phone test]
- Not available today: real catalog, real prices, voice picker, offline use. [PR #367 claims 8 to 10: do not claim these]

**What is next.** [gap: next milestone. Real-data work is in website #15 and catalog-pipeline #59; both open.]

**Get involved.**

- Try the preview: https://pickyour.ai
- Contribute: https://github.com/Pick-Your-AI
- [gap: follow-up channel for people we meet at CES]

**Footer (readable at print size):** Preview uses synthetic data. No validated recommendations, current vendor quotes or live catalog. [published]

Do not add CES or CTA logos, "exhibitor" or "partner" words, funding status, vendor names, benchmarks or prices.

## 4. Short deck (5 slides)

1. **Why AI stacks are hard.** Licences, context, GPU memory, engines, hosting and prices limit each other. [published] Use a simple diagram, not a screenshot.
2. **How Pick Your AI works.** Seven tiers, from configuration to deployment. Tiers limit each other in both directions. [published]
3. **The demo.** Starter "Self-hosted open model on one GPU (demo)". Result: 2 checks unknown, readiness Blocked, synthetic estimate $793.00 / 30 days, labelled "Not a quote". [needs approval: claims 2 and 4; values matched the live build `e455d97` on 2026-12-10 per PR #401] Say "an error-level rule that we could not decide", not "it failed".
4. **Evidence roadmap.** Research collects sourced facts and dated prices under a versioned contract. Merged research does not automatically become catalog data. [published] Next milestone: [gap].
5. **Try it and join.** pickyour.ai, github.com/Pick-Your-AI, QR [gap].

## 5. Claim-to-source table

| # | Claim in the kit | Status | Source |
|---|---|---|---|
| A | Open project; MIT licence | published | Profile README |
| B | Preview uses synthetic demo data; not validated recommendations or vendor quotes | published (must say) | Profile README; PR #367 claim 3 |
| C | Seven tiers; T3 to T5 optional | published (as "intended") | Profile README |
| D | Checks picks against shared compatibility rules | needs approval | PR #367 claim 1 |
| E | Unknown is never shown as compatible | needs approval | PR #367 claim 2; PR #401 guard spec |
| F | $793.00 / 30 days, only as a synthetic estimate | needs approval | PR #367 claim 4; PR #401 |
| G | Works in a phone browser | needs approval (qualified) | PR #367 claim 6; emulation only |
| H | Accessible | not used | PR #367 claim 7: no audit |
| I | Real catalog, real prices, voice, offline | do not use | PR #367 claims 8 to 10 |
| J | Next milestone | gap | Owners of website #15 and catalog-pipeline #59 |
| K | Funding or sponsor wording | not used | No reviewed Sustainability wording for the kit |

## 6. Open decisions

1. Approve or change claims D to G (website demo owner, through PR #367).
2. QR target and printed fallback URL (PR #367 decision 3).
3. Next milestone wording.
4. Follow-up channel for CES contacts.
5. Brand review of the mark and colours from brand kit v1.0.0.
6. CTA trademark guidance and venue distribution rules: [gap, not checked].
7. Newcomer test of the pitch and handout: not done.
8. Printing and apparel: not in this draft. Keep quotes private. Get separate approval before any order or distribution.
