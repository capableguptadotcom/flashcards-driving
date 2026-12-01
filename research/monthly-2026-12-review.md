# Monthly driving-rule review — December 1, 2026

Live site: https://capableguptadotcom.github.io/flashcards-driving/

Baseline: `5a5098f`, November 1 review. Scope: targeted primary-source change detection against California cards, India national-core and the existing Europe EU-baseline/country-check curriculum. This is not an exhaustive legislative consolidation or a review of every state/country rule.

## Decision

No current-answer amendment is established by the sources examined. Preserve all card revisions, verification dates, learner history, pictures and memory hooks. Do not teach a future California provision, an Indian draft, or future EU implementation as an already-operative rule. Only research records change in this maintenance commit.

The detailed [India/Europe research record](monthly-2026-12-india-europe.md) identifies actual sources read and failures. India’s proposed 75% learner-test threshold has not been established as final; the existing State/RTO cards remain appropriate. EU implementation and France’s seasonal/local winter requirements remain distinct from a universal European traffic code.

## California: sources and actual card decisions

All retrievals or attempts below were made December 1, 2026.

| Official source | Finding and curriculum consequence |
| --- | --- |
| [DMV news releases](https://www.dmv.ca.gov/portal/news-and-media/news-releases/) | New November entries concern San Diego Clairemont closure and postponed Bakersfield reopening. These do not change taught rules. This index is not an exhaustive statute register. |
| [DMV rulemaking index](https://www.dmv.ca.gov/portal/about-the-california-department-of-motor-vehicles/california-dmv-rulemaking-actions/) | Vision/evaluation and driver-safety hearing entries still link proposed text. Passing a comment deadline is not proof of adoption. Retain general permit/vision duties; do not import proposal thresholds. The suspension-termination form revision retains a January 1, 2027 effective date and does not affect the existing DUI card claims. |
| [DMV learner permits](https://www.dmv.ca.gov/portal/driver-licenses-identification-cards/learners-permits/) | Current published passing score remains 80%; retain permit-test context. No fixed live-test length was established. |
| [DMV insurance/collisions](https://www.dmv.ca.gov/portal/handbook/california-driver-handbook/financial-responsibility-insurance-requirements-and-collisions/) | Minimum liability remains 30/60/15; no change to `dui-collisions-06`. |
| [DMV parking chapter](https://www.dmv.ca.gov/portal/handbook/california-driver-handbook/navigating-the-roads-cont1/) and [alcohol/drugs chapter](https://www.dmv.ca.gov/portal/handbook/california-driver-handbook/alcohol-and-drugs/) | Retrieved for a targeted current-source check; no supported amendment to the existing parking/BAC cards was established. No new per-card certification date is implied. |
| [DMV 2026 highlights](https://www.dmv.ca.gov/portal/news-and-media/dmv-highlights-new-laws-in-2026/) | Expanded move-over scope already appears in `right-way-11`. The stated January 1, 2031 school-zone change must not replace today’s conditions early. |
| [CHP child seats](https://www.chp.ca.gov/programs-services/programs/child-safety-seats) | Still presents current age/height and rear-facing exceptions consistent with `safe-driver-09`. This is not evidence that a future statutory definition has been cancelled. |

## January readiness: better primary evidence obtained for AB 435

The [CDPH Vehicle Occupant Safety Program Winter 2025 newsletter](https://www.cdph.ca.gov/Programs/CCDPHP/DCDIC/SACB/CDPH%20Document%20Library/Child%20Passenger%20Safety%20Program%20%28VOSP%29/VOSP_eNewsletter_Winter_2025.pdf) was successfully downloaded by direct HTTPS (200). All of its relevant first page was extracted and read. The web reader still returned 502; that failure was resolved for this document by direct retrieval, not by relying on a search snippet. This is an older government publication newly retrieved in full, not a November enactment.

CDPH expressly dates AB 435’s proper-belt-fit definition to **January 1, 2027**, and describes all five checks:

1. Sit fully back against the vehicle seat.
2. Knees bend over the seat edge.
3. Shoulder belt fits across the chest and shoulder rather than the neck.
4. Lap belt is low, touching the thighs.
5. The occupant can maintain the position throughout the trip.

This strengthens the existing January watch for `safe-driver-09`. It does not justify changing the present December legal minimum in advance. The current card already warns that age/height does not guarantee fit and that a booster may still be needed. Its current two-child scenario, answer and source remain unchanged. At the January run, confirm the operative statute and latest authority guidance, then make a dated, scoped update with direct evidence and a revision bump if the learned rule changes. Do not infer an age-13 requirement from early bill drafts or extrapolate the scope of other amended sections from this newsletter alone.

The complete [AB 435 chaptered bill](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB435) remained inaccessible through both the web reader and direct HTTPS (403). This remaining limit concerns full operative statutory scope, not the now-confirmed CDPH date and five checks. The local downloaded PDF is retained under ignored `tmp/` as review evidence, not shipped as project content.

## Verification and publication

- Fetched repository; HEAD matched `origin/main`. Preserved unrelated untracked `project-wiki/`.
- `npm run check` passed: syntax, all 216 legacy visual freshness checks and all 24 tests. Progress migration, revision invalidation and regional-isolation tests remain green.
- Public-browser smoke checks inspected the California child-seat question/reveal and official citation, plus India/Europe rendering and separate progress displays. No application code or storage mutation is required for a research-only update.
- The existing root favicon 404 is cosmetic, not a failed study script; no unrelated icon fix was added.
- Only these review notes are intended for commit. A Pages run for documentation does not represent new curriculum. No speculative application feature, automatic date switch or future-law rule was added.

## Follow-up

January priority: verify AB 435’s operative scope and publish the appropriate belt-fit explanation without promoting old bill drafts; recheck annual DMV law highlights once published. Retry final Indian Gazette/FAQ/current Act evidence and EU operative text. Keep national/state/RTO/country labels and actual effective dates visible in any later content update.
