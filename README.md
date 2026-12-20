# After the Click Checker

*Working name. An open-source scanner for the step between the ad and the page.*

> **Status: concept and architecture.** This repository explains the idea, how it will work and what comes next. There is no working code yet. See the [roadmap](docs/roadmap.md).

## The idea in one minute

The ad's job ends at the click. What that click is worth is decided after it: whether it turns into a lead, a booked call, a purchase or a sale, and whether the conversion event tells the ad platform what actually happened. Typical breaks:

- **The offer.** The ad promotes a free trial; the page only offers a demo.
- **The message.** The ad speaks to finance teams; the page speaks to everyone.
- **The page.** An ad for one feature lands on the homepage.
- **The conversion point.** The demo form is hard to reach on mobile, or asks too much.
- **The flow.** Nothing says what happens after requesting a demo.
- **The tracking.** The page counts a page view or a form start as the conversion, so the ad platform learns to find people who never buy.

None of these show up as errors in the ad account. All of them can be found from the public ad and the page itself, so they can be caught at any point in a campaign's life:

- **Before launch**, as a check on a new campaign and the page it points to.
- **In a regular review**, to catch an offer that has ended, a page that has changed or tracking that has broken.
- **When results stall**, so the next change is not automatically a new ad when the cause sits after the click.

After the Click Checker reviews them and shows its evidence. Every finding says what was seen, why it matters and the next fact to verify. It points to where to look; it does not claim to know why a campaign performs the way it does.

It is built as an **agent skill**: a set of instructions, criteria and small scripts that an AI agent follows. A person can run it through their own agent, and an agent that builds pages or runs ad accounts can run it on its own work.

## What it reviews: six areas

| Area | The question it asks |
|---|---|
| **Offer and promise** | Does the page deliver what the ad promised? Is the offer still available, clear and complete? |
| **Message** | Does the page speak to the audience the ad targeted, in specific terms, with proof for its claims? |
| **Page and design** | Does the first screen continue the ad? Does the layout lead to the next step on mobile? Is it fast? |
| **Conversion point** | Is the form, calendar, quiz or call the right step for this offer, and is it easy to complete? |
| **Funnel flow** | Is it clear what happens after the visitor acts? Does every step lead somewhere? |
| **Tracking** | Does the page count the right conversion, at the right moment, and keep the click ID? |

Each area is scored and reported on its own. A strong page with broken tracking is not an average page, so the areas are not blended into one grade.

Behind the areas sits a library of specific **scenarios**, such as "the price in the ad differs from the page" or "a lead event fires when the page loads". Each scenario has a written evidence rule, so a person can check every finding for themselves. See [the scenario library](docs/scenarios.md).

## Same page, different verdicts

Some problems are wrong for any business. Others depend on the business. The checker keeps these two apart.

| Layer | What it judges | Needs business context? |
|---|---|---|
| **Slop checks** | Problems that are wrong for any business: a broken ad-to-page promise, paid traffic sent to a homepage, claims with no proof, a button that does not say what happens next, no conversion event firing. | No. Runs on any URL. |
| **Depends checks** | Decisions that are right for one business and wrong for another: hidden pricing, form length, qualifying questions, a demo gate. | Yes. Without it, the checker names what it would need to know instead of guessing. |

**An example anyone can follow.** Two marketing agencies use identical contact forms. Both ask for a budget range.

| | Agency A | Agency B |
|---|---|---|
| Demand against capacity | 200 inquiries a month, room for 20 sales calls | Spare capacity |
| Minimum project | $20,000 | None |
| What the budget answer is used for | Decides who gets a call | Never used |
| **Verdict on the budget question** | **Justified** | **Unjustified** |

Remove the budget question from Agency A's form and submissions go up, cost per lead goes down, and the sales team spends its time on prospects it cannot serve. The marketing numbers improve while the business gets less efficient.

The page is identical. The right verdict is not. And if nothing is known about the business, the right answer is neither: it is **depends**, together with the specific facts needed to decide.

**An example for engineers.** A conversion event fires when a booking calendar opens. That is valid if the business counts booking starts, and premature if it counts completed meetings. Without either fact, the verdict is `depends`. Both cases are in the test set.

## What it will never do

- **Submit anything.** It never fills in a form, books a slot or sends an inquiry on a scanned site. It only loads, scrolls, opens a calendar or focuses a field.
- **Rewrite anything.** It assesses. It does not write replacement copy or pages.
- **Guess.** A finding without evidence is dropped. A scenario whose evidence rule is not met is reported as "not observed".
- **Pretend to see inside the ad account.** Which event a campaign optimizes toward, or whether offline conversions are imported, needs account access. The checker names those questions instead of answering them.
- **Predict conversion rates**, or try to detect whether AI wrote a page. It reviews any page, whoever or whatever made it.

It uses **public information only**: the ad libraries that Meta and Google publish, and the page itself.

## How it works

```mermaid
flowchart LR
    U["Landing page URL"] --> A["1. Find the ad<br/>public ad libraries"]
    AD["Ad<br/>(optional, pasted)"] --> A
    A --> P["2. Capture the page<br/>mobile and desktop"]
    P --> K["3. Read the context<br/>what is sold, to whom"]
    BC["Business facts<br/>(optional)"] --> K
    K --> T["4. Classify the funnel<br/>form, booking, quiz..."]
    T --> C["5. Run the checks<br/>slop and depends"]
    C --> R["6. Report<br/>six areas, with evidence"]
```

The work is split into four parts, each with its own folder:

| Part | What it does | Folder |
|---|---|---|
| **Capture** | Finds the ad, loads the page on mobile and desktop, and records what it sees: screenshots, text, page code and the network log (the list of everything the page sends and receives, which is how tracking is checked). | [`capture/`](capture/) |
| **Rubric** | The scoring criteria: dimensions, the funnel types, the checks and the written anchors that define each score. | [`rubric/`](rubric/) |
| **Scanner skill** | The instructions an AI agent follows to apply the rubric to a capture and return findings with evidence. | [`skill/`](skill/) |
| **Scored set** | Real pages scored by hand, used to measure how well the scanner agrees with a person. | [`scored-set/`](scored-set/) |

Raw captures are kept, so when the rubric changes, pages are rescored rather than visited again. Every score records which version of the rubric produced it.

More detail: [how it works](docs/how-it-works.md) and [the rubric](docs/rubric.md).

## How we will know it works

A scanner that flags everything is useless. So it is measured against people, not just demonstrated.

- **30 to 40 real pages, scored by hand** against written criteria, across different kinds of funnel.
- **At least a third of them are well built**, so false alarms are counted, not just hits.
- **Context cases** check that a "depends" verdict changes when a relevant business fact is added, and stays put when an irrelevant one is.
- **A held-out set** of pages is kept away from development and used only for the final run.
- **A plain AI model is compared with the skill** on the same pages, to show what the skill adds.

Results are published, including where the scanner was wrong. Well-built pages may be shown by name. Weak pages are published anonymized. A teardown that names a business negatively is never published.

More detail: [measurement](docs/measurement.md).

## Scope

**First test set.** Business-to-business pages where a visit is meant to become a sales conversation: software companies, agencies, consultancies and service providers.

**Any advertiser.** The areas and scenarios are not specific to B2B. The same scanner runs on local services, high-value consumer purchases and e-commerce. Each later segment adds its own test set and any scenarios specific to it.

**In scope:** ad, landing page, offer and proof, call to action, form or booking step, conversion tracking.

**Out of scope for now:** checkout funnels, crawling a whole site, the sales process after the inquiry, and writing replacement copy or pages.

## Where to read more

| Document | What it covers |
|---|---|
| [How it works](docs/how-it-works.md) | Inputs, the six-step pipeline, the finding format and the ground rules |
| [Rubric](docs/rubric.md) | The seven scoring dimensions, funnel types and every check |
| [Scenario library](docs/scenarios.md) | The 27 named situations the scanner looks for, with their evidence rules |
| [Measurement](docs/measurement.md) | The scored set, the measures and the publishing rules |
| [Roadmap](docs/roadmap.md) | Build phases, what "done" means, open decisions and risks |
| [Glossary](docs/glossary.md) | Plain-English definitions of the technical terms used here |

## Status, feedback and license

Early. The concept and architecture are written down; implementation has not started. Questions and challenges to the reasoning are welcome through [issues](https://github.com/kwo89/after-the-click-checker/issues).

The documents in this repository are shared under [Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0): reuse them freely, with credit. The license may change, and a license for code will be chosen before the first code is added.

Built by Konrad Wozniak at [QualifySites](https://qualifysites.com).
