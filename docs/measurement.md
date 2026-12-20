# Measurement

*How the scanner's judgments are tested, and what gets published.*

A scanner that flags everything looks thorough and is useless. The point of this part is to show, with numbers, how often the scanner agrees with a careful person, and how often it raises false alarms.

## The scored set

**Calibration pages.** 30 to 40 real B2B pages across funnel types (demo request, trial signup, contact form, booking, application), scored by hand by Konrad Wozniak against written anchors. Two other practitioners are added where available, and their agreement is reported. Delivery does not depend on them.

**Sound pages.** At least a third of the scored set are well-built pages, so false alarms are measured.

**Held-out pages.** A subset, both sound and flawed, is kept out of development and used only for the final run. This stops the scanner from being tuned to the exact pages it is graded on.

**Context cases.** About 10 depends checks are run with and without business context. The verdict should:

- change when a relevant fact is added,
- stay the same when an irrelevant fact is added,
- return `depends` when the deciding fact is missing.

**The required pair (S25).** A conversion event fires when a booking calendar opens. With "the business counts booking starts", the verdict is *valid*. With "the business counts completed meetings", it is *premature*. Without either fact, it is `depends`.

## What is measured

| Measure | The question it answers |
|---|---|
| Agreement with hand scores, per dimension | Does the scanner reach the same verdict as a person? |
| False positives | How often are sound decisions flagged as problems? |
| Run-to-run consistency | Each judgment check runs twice. Do the two runs agree? Disagreements are flagged. |
| Depends handling | Right verdict with context, `depends` without it? |
| Plain model versus the skill | On the same captures, what does the skill add over simply asking an AI model? |

The agreement level required before results are published is an [open decision](roadmap.md#open-decisions).

## Publishing rules

- Everything is published: the scanner, the rubric, the scored set and the results, including where the scanner was wrong.
- Scores for well-executed pages may be shown with the business name.
- Weak pages are published anonymized.
- A teardown that names a business negatively is never published.
