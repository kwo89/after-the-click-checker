# Scenario library

*The core of the scanner. Each scenario is a named, specific situation with an evidence rule, so a person can check the finding for themselves.*

Every scenario feeds one or more of the [six areas](rubric.md#how-the-areas-map-onto-the-dimensions). The examples use B2B pages because the first test set is B2B, but every scenario applies to any advertiser. Segment-specific scenarios are added with each later test set.

**Kinds:** *Slop* is wrong for any business. *Depends* needs business facts to judge. *Measure* is reported with no verdict. See [kinds of check](rubric.md#kinds-of-check).

## Offer and promise (O)

| ID | Scenario | Kind | Evidence that proves it |
|---|---|---|---|
| S01 | **Offer no longer on the page.** The ad promotes a trial, webinar, discount, plan or date the page shows as ended, replaced or missing (a free trial in the ad, only "Book a demo" on the page). | Slop | Quoted ad line; page text showing "sold out", a past date, or no mention |
| S02 | **Price in the ad differs from the page.** "From $49 a month" in the ad, no price or a higher one on the page. | Slop | Both prices quoted |
| S03 | **Ad's next step unavailable.** The ad says "Book now", the page offers only an inquiry form or an email link. | Slop | Ad call to action quoted; page conversion step classified |
| S04 | **Offer unclear on the first screen.** What is offered, for whom and what happens next cannot be read from the first screen. | Slop | First-screen screenshot and text |
| S05 | **Many different ads, one page.** Ads with different offers or audiences all point to the same page. | Measure | Ad list with destination URLs |

## Message (M)

| ID | Scenario | Kind | Evidence that proves it |
|---|---|---|---|
| S06 | **Ad audience differs from page audience.** "For finance teams" lands on a page written for every department. | Slop | Quoted ad audience; page headline and first screen |
| S07 | **Generic headline.** The headline could belong to any competitor. | Slop | Headline quoted, with the specifics it lacks |
| S08 | **Claims without proof.** Results or superlatives with no number, name, case or source nearby. | Slop | Claim quoted; nearest proof element, or none |
| S09 | **Language or location mismatch.** The ad targets one country or language, the page is in another or shows another region's offer. | Slop | Ad language and location; page language and location |

## Page and design (D)

| ID | Scenario | Kind | Evidence that proves it |
|---|---|---|---|
| S10 | **Specific ad lands on a general page.** An ad for one feature, service or product sends traffic to the homepage or a category page. | Slop | Destination URL; ad subject absent from the first screen |
| S11 | **Destination broken.** The URL errors, redirects to another domain, or lands on a cookie wall with no content. | Slop | HTTP status and final URL |
| S12 | **Layout doesn't lead to the next step.** Competing calls to action, or the main one is visually weaker than secondary links. | Slop | Screenshot with calls to action marked |
| S13 | **Slow on mobile.** Largest Contentful Paint above the "poor" threshold on a mobile capture. | Measure | Measured value |

## Conversion point (C)

| ID | Scenario | Kind | Evidence that proves it |
|---|---|---|---|
| S14 | **Conversion step hidden on mobile.** The form or booking embed is several screens down, broken or unusable on a mobile screen. | Slop | Mobile screenshot and element position |
| S15 | **Ask out of proportion to the offer.** A long application before a free guide, or a calendar before any information for a high-value purchase. | Depends | Field count and step type; verdict needs offer value and sales process |
| S16 | **Conversion step not trackable.** The only way to convert is an email link, an untracked phone number or an off-site form. | Slop | Classified conversion step; no observable event or tracked handoff |
| S17 | **Qualification absent or present.** Whether any question, price or fit statement separates buyers from browsers. | Depends | Fields and statements quoted; verdict needs lead volume and sales capacity |

## Funnel flow (F)

| ID | Scenario | Kind | Evidence that proves it |
|---|---|---|---|
| S18 | **No "what happens next".** Nothing says what follows submitting, or when. | Slop | Text near the conversion step |
| S19 | **No confirmation state.** No thank-you page or confirmation step exists. | Slop | Form action and page flow, observed without submitting |
| S20 | **Dead-end confirmation.** The confirmation page, where visible, offers no next step such as booking, content or contact. | Slop | Confirmation page capture, where reachable without submitting |

## Tracking (T)

| ID | Scenario | Kind | Evidence that proves it |
|---|---|---|---|
| S21 | **Wrong thing counted.** The only conversion events observable are a page view, a scroll or a form start, with nothing tied to a completed action. | Slop | Event names and triggers from the network log and page code |
| S22 | **Lead event on page load.** A conversion event fires when the page loads, before any action. | Slop | Network request with the event name in the first page load |
| S23 | **Duplicate event.** The same event fires twice for one action, for example from the pixel and from Tag Manager. | Slop | Two matching requests in the network log |
| S24 | **Click ID stripped by a redirect.** gclid or fbclid is dropped before the final page loads. | Slop | Redirect chain with the test click ID at the start and absent at the end |
| S25 | **Event on calendar open.** A conversion event fires when a booking calendar opens. | Depends | Network request on calendar open. Valid if the business counts booking starts, premature if it counts completed meetings |
| S26 | **Event on form start.** A conversion event fires when someone starts the form. | Depends | Network request on first field focus. Same logic as S25 |
| S27 | **Tags blocked by consent with no fallback.** No tags load until consent, and no consent mode signals are sent. | Measure | Network log before and after consent |

## Rules for scenarios

- A scenario is reported only when its evidence rule is met. Otherwise it is "not observed", never guessed.
- Interactions are limited to loading the page, scrolling, opening a calendar or focusing a field. Nothing is submitted.
- Tracking scenarios run only when a network capture exists.
- Which event the ad account optimizes toward is never inferred as fact. S21 reports what the page tracks; the account side is named as needing access.
- New scenarios are added when the same pattern appears on at least three scanned pages.

## Proposing a scenario

Open an [issue](https://github.com/kwo89/after-the-click-checker/issues) with the situation, why it matters, and the evidence that would prove it. A scenario without a checkable evidence rule cannot be added.
