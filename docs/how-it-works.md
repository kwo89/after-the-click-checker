# How it works

*The inputs, the pipeline, the output and the ground rules. For the scoring criteria, see [rubric.md](rubric.md). For unfamiliar terms, see the [glossary](glossary.md).*

## Ground rules

These hold for every part of the system and every future change to it.

- **Assessment only.** Every finding gives evidence and the next fact to verify. The scanner never writes replacement copy or pages, and never claims to know why a campaign performs the way it does.
- **Never submit.** It never submits a form, books a slot or sends an inquiry on a scanned site.
- **Evidence or nothing.** Every finding carries evidence, or it is dropped.
- **No guessing on business decisions.** Decisions that depend on the business are never judged without the facts they depend on.
- **No predictions.** No conversion rate prediction. No AI authorship detection.
- **Any page.** It works on any page, whoever or whatever made it.
- **Rescore, don't re-scrape.** Raw captures are stored, so a rubric change means rescoring stored captures, not visiting sites again.
- **Versioned scores.** Every score records the rubric and taxonomy version that produced it.

## Inputs

| Input | Required | Notes |
|---|---|---|
| Landing page URL | Yes | The page the ad sends people to |
| Ad | No | Creative, copy, headline and call to action. Found automatically from the brand or domain where possible, or pasted in |
| Business context | No | Unlocks the "depends" verdicts. See [business context](#business-context) below |

## The pipeline

1. **Find the ad.** Search the Meta Ad Library and the Google Ads Transparency Center by brand or domain. Outside the EU, Meta shows no spend figures, so the "main ad" is estimated as the longest-running ad or the one with the most variants. The report says so in its method notes.
2. **Capture the page.** A headless browser (a browser run by a script, with no window) loads the page on mobile and desktop and records full-page screenshots, the page code, the visible text, the network log, speed measurements, and every step reachable without submitting anything.
3. **Read the context.** Work out what is sold, the rough price band, who it is for, how long the buying decision takes, and the type of offer. This is not scored. It sets which definition of "good" applies.
4. **Classify the funnel.** Pick a primary and secondary funnel type from the [taxonomy](rubric.md#funnel-types).
5. **Run the checks.** Slop checks and depends checks, per dimension. Observable checks run as scripts; judgment checks are made by a model against written anchors.
6. **Score.** Each of the seven dimensions gets a score from 0 to 100.
7. **Report.** Six areas, each reported on its own, with findings, evidence, the ad and page shown side by side, and the next fact to verify for each finding.

### The click ID test

Ad platforms add an ID to each click (`gclid` for Google, `fbclid` for Meta) so a later conversion can be matched to the ad. If the page loses it, the platform cannot learn from the conversion.

The scanner loads the page with `?gclid=TEST_GCLID&fbclid=TEST_FBCLID` added to the address, then looks for those test values in cookies (`_gcl_aw`, `_fbc`), local storage and hidden form fields. It never submits the form.

## What a finding looks like

People read a report. Agents get the same findings as structured data. Each finding looks like this:

```json
{
  "dimension": "promise_kept",
  "check": "cta_matches_next_step",
  "kind": "slop",
  "verdict": "fail",
  "evidence": {
    "ad": "Get your free 10-minute quote",
    "page": "Book a 45-minute discovery call",
    "screenshot": "captures/123/mobile-hero.png#crop=0,0,390,600"
  },
  "why_it_matters": "Visitors expecting a quick quote meet a sales call they did not agree to.",
  "next_fact_to_verify": "Whether leads from this ad drop off at the booking step, in the client's analytics or CRM.",
  "needs_context": [],
  "confidence": "high"
}
```

For a "depends" check run without business context, `verdict` is `depends` and `needs_context` names the missing facts, for example `["minimum engagement", "sales capacity"]`.

Every finding keeps three sources apart: what the business **supplied**, what was **observed** on the page, and what was **inferred**.

## Business context

All fields are optional and used only by depends checks.

- Offer and price band
- Minimum engagement
- Target customer
- Sales capacity
- Qualification criteria
- How form answers are used

## Planned layout

```
after-the-click-checker/
├── capture/            ad lookup, page capture
├── rubric/             dimensions, taxonomy, checks, anchors
├── skill/
│   ├── SKILL.md        the instructions the agent follows
│   ├── references/     rubric, examples
│   └── scripts/        observable checks
├── scored-set/         captures, hand scores, context cases
├── eval/               runner and measures
├── results/            published runs
├── docs/               method, limitations
├── LICENSE
└── README.md
```

Each folder already exists with a short note on what will go there.
