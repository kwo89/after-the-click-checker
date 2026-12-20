# capture/

*Status: not started. Built in Phase 2 of the [roadmap](../docs/roadmap.md).*

Finds the ad and records the page, so everything after it works from stored evidence rather than a live site.

**Takes:** a landing page URL, and optionally a brand, domain or pasted ad.

**Does:**

- Looks up ads in the Meta Ad Library and the Google Ads Transparency Center.
- Loads the page in a headless browser on mobile and desktop.
- Records full-page screenshots, page code, visible text, the network log and speed measurements.
- Runs the click ID test (see [how it works](../docs/how-it-works.md#the-click-id-test)).
- Follows every step reachable without submitting: scrolling, opening a calendar, focusing a field.

**Produces:** one stored capture per scan, which the [skill](../skill/) reads.

**Never:** submits a form, books a slot or sends an inquiry.
