# Roadmap

*Four phases, planned at roughly a week each. Nothing here has started yet.*

## Phases

| Phase | Focus | Output |
|---|---|---|
| **1. Rubric** | Scenario library v1, rubric and funnel taxonomy. Hand-score 30 pages. Run a plain AI model on them as a baseline. | Written anchors, the first scored pages, a baseline to beat |
| **2. Capture** | Ad lookup, page capture on mobile and desktop, form fields, tags and events, the click ID test, speed. All observable checks. | A capture for any URL, and scripted checks that run on it |
| **3. Scanner** | The agent skill with judgment checks, the six-area scorecard and evidence. Run it through different agents. Context cases. | One command scans a URL and returns a report |
| **4. Results** | Calibrate against the hand scores, run the held-out pages, publish. | The published scanner, rubric, scored set and results, including where it was wrong |

The folders each phase fills in: Phase 1 [`rubric/`](../rubric/) and [`scored-set/`](../scored-set/), Phase 2 [`capture/`](../capture/) and [`skill/scripts/`](../skill/), Phase 3 [`skill/`](../skill/) and [`eval/`](../eval/), Phase 4 [`results/`](../results/).

## Done means

- One command scans a URL and returns a scorecard with evidence.
- Each area has at least five scenarios covered in the scored set, each with real pages where it occurs and where it does not.
- Every finding has evidence and a next fact to verify.
- Depends checks return `depends` and the missing facts when context is absent.
- Tracking findings separate what was observed, what was inferred and what needs account access.
- Agreement and false-positive rates are published for the held-out pages.
- A stranger can clone the repository and reproduce the results.

## Open decisions

- **Name and domain.** "After the Click Checker" is a working name and has not been checked for availability.
- **What is open and what is hosted.** Whether a public online tool and the benchmark data are run as a hosted service alongside the open repository.
- **License.** The documents are under CC BY 4.0 for now, and that may change. A license for code is chosen before the first code is added.
- **Publishing bar.** The level of agreement with hand scores required before results are published.
- **One number or not.** Dimensions could be combined into an overall score using weights per offer type. The report keeps the six areas separate. Whether a combined score exists at all is undecided.
- **Which agents and models** the scanner is run through and compared on.
- **Second practitioners.** Who, if anyone, scores pages alongside Konrad.

## Risks

| Risk | How it is handled |
|---|---|
| Sites block automated browsers; cookie banners hide content | Handle consent before capture; budget for a proxy |
| Meta hides ad spend outside the EU | The "main ad" is an estimate, and the report says so |
| Tracking can only be audited from the page | Inferred events are labeled as inferred; account-level questions are named, never guessed |
| Judgment checks give different answers on different runs | Every judgment check runs twice; disagreements are flagged |
| It reads like a generic website grade | Lead every report with the ad-to-page story |

## Later, beyond the first release

- Test sets for other segments: local services, high-value consumer purchases, e-commerce.
- Checkout funnels.
- Following a funnel across several pages.
