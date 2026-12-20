# Rubric

*The scoring criteria. This is version 0, a draft. Phase 1 of the [roadmap](roadmap.md) replaces it with what the hand-scored pages show.*

## Seven dimensions, six areas

Scores are **stored** in seven dimensions and **reported** in six areas. The dimensions are the stable storage structure, so scores stay comparable across versions. The areas are how a person reads the report.

### The seven dimensions

1. **Promise kept.** Ad to page.
2. **Funnel fit.** Is this funnel type right for this offer?
3. **Funnel execution.** How well the funnel does its job.
4. **Qualification.** Does anything separate serious buyers from browsers?
5. **Trust for this purchase.** The proof a first-time buyer of this offer looks for.
6. **Design and experience.** Hierarchy, readability, polish, mobile, speed.
7. **Conversion tracking.** Tags present, events firing at the right moment, click IDs surviving to the form. Observable from the page only.

### How the areas map onto the dimensions

| Area | What it asks | Dimensions |
|---|---|---|
| **O. Offer and promise** | Does the page deliver what the ad promised? Is the offer still available, clear and complete? | Promise kept |
| **M. Message** | Does the page speak to the ad's audience in specific terms, with proof for its claims? | Promise kept, Trust |
| **D. Page and design** | Does the first screen continue the ad? Does the layout lead to the next step on mobile? Is it fast? | Design and experience |
| **C. Conversion point** | Is the form, calendar, quiz or call the right step for this offer, and easy to complete? | Funnel fit, Funnel execution, Qualification |
| **F. Funnel flow** | Is it clear what happens after the visitor acts? Does every step lead somewhere? | Funnel execution |
| **T. Tracking** | Does the page count the right conversion, at the right moment, and keep the click ID? | Conversion tracking |

Tracking findings come from the network log and run only when one is captured. Screenshots never establish when an event fired.

## Funnel types

Taxonomy version 1:

- Direct booking or checkout
- Inquiry form
- Qualification quiz or finder
- Application
- Video sales letter leading to a call
- Appointment booking
- Lead magnet (a free guide or tool in exchange for contact details)
- Chat, WhatsApp or phone
- No dedicated funnel
- Other

Each type will have a "fits when" rule and a "good execution" checklist. Writing those is part of Phase 1.

## Kinds of check

Each check is one of three kinds:

- **Slop:** wrong for any business. Judged without context.
- **Depends:** right or wrong depending on business facts. Without them, the verdict is `depends` and the finding names the facts needed.
- **Measure:** observed and reported, with no verdict.

Each check is also either **observable** (a script measures it) or **judgment** (a model decides it, scored against written anchors).

## Checks by dimension

### Promise kept

| Check | Kind | Method |
|---|---|---|
| Page headline continues the ad's main promise | Slop | Judgment |
| Offer, price or discount in the ad appears on the page | Slop | Observable + judgment |
| Audience named in the ad matches the page | Slop | Judgment |
| Paid traffic lands on the homepage or a general page | Slop | Observable |
| The ad's call to action matches the page's next step (ad says "free quote", page asks for a call) | Slop | Judgment |
| Visual continuity between ad and page | Measure | Judgment |

### Funnel fit

| Check | Kind | Method |
|---|---|---|
| Funnel type matches price and decision window (a cold "Book now" on a $4,000 purchase) | Depends | Judgment |
| An application or long form for a low-commitment offer | Depends | Judgment |
| More than one competing primary call to action | Slop | Observable |

### Funnel execution

| Check | Kind | Method |
|---|---|---|
| Primary call to action visible on mobile without scrolling | Slop | Observable |
| Button says what happens next | Slop | Judgment |
| Page says what happens after submitting, and when | Slop | Observable + judgment |
| Number of fields and steps | Measure | Observable |
| Form length relative to the offer | Depends | Judgment |
| Thank-you page exists and sets the next step | Slop | Observable |
| Form or booking step works on mobile | Slop | Observable |

### Qualification

| Check | Kind | Method |
|---|---|---|
| At least one question or statement that separates fit from non-fit | Depends | Judgment |
| Price, "from" price or minimum shown | Depends | Observable |
| Says who it is not for | Measure | Judgment |
| Qualifying questions are used in the result or the follow-up | Depends | Judgment |

### Trust for this purchase

| Check | Kind | Method |
|---|---|---|
| Claims backed by specific proof (numbers, names, results) | Slop | Judgment |
| Testimonials have a name, role or result | Slop | Observable + judgment |
| Review source shown | Measure | Observable |
| Refund, cancellation or guarantee terms where money is at risk | Depends | Judgment |
| Fake urgency: countdowns or scarcity with no basis | Slop | Observable + judgment |
| Headline could belong to any competitor | Slop | Judgment |
| Cliché copy ("unlock", "seamless", "elevate") | Slop | Observable |

### Design and experience

| Check | Kind | Method |
|---|---|---|
| Largest Contentful Paint and layout shift on mobile | Measure | Observable |
| Readable on mobile: font size, contrast | Slop | Observable |
| Visual hierarchy leads to the call to action | Slop | Judgment |
| Stock imagery where real imagery matters | Depends | Judgment |

### Conversion tracking (observable from the page)

What happens inside the ad account is out of scope. Without account access the scanner cannot see which event a campaign optimizes toward, how many conversions are recorded, or whether offline conversions are imported. It also never submits a form, so it cannot observe a real submission. It audits what the page shows.

| Check | Kind | Method |
|---|---|---|
| Meta pixel, Google tag or Tag Manager present | Slop | Observable |
| A conversion event (Lead, CompleteRegistration, conversion) fires on page load or on a button click, before any submission | Slop | Observable |
| Likely conversion event and trigger, inferred from page code, thank-you URL and readable Tag Manager triggers | Measure (reported as inferred) | Observable + judgment |
| Test gclid and fbclid survive: stored in cookies or passed to hidden form fields | Slop | Observable |
| Thank-you page or confirmation state exists that a conversion could fire on | Slop | Observable |
| Signs of server-side sending (a first-party tagging endpoint) | Measure | Observable |
| Consent handling present | Measure | Observable |
| Which event the account optimizes toward, event quality, offline conversion import | Needs account access | Not scanned; named in the report |
