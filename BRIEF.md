# A/B Test brief — `editors-picks-newsletter-swap`

- **slug**: `editors-picks-newsletter-swap`
- **name**: Editor's Picks and newsletter sign-up, swapped
- **owner**: Thara Messeroux
- **ticket**: [NEWS-413](https://nueac.atlassian.net/browse/NEWS-413)
- **branch**: `NEWS-413-editors-picks-newsletter-swap`, not created yet
- **project**: NUEAC-443, Newsletter sign-up placement test
- **type**: A/B Test
- **status**: designed
- **confluence**: not published yet

## The question, and the decision it informs

**Question.** Will more readers click into the newsletter form if we move it above Editor's Picks on stories with both blocks?

**Decision.** Here's how we'll decide whether to keep the new order:

| Clicks into the email field | Editor's Picks clicks | What we'll do |
| --- | --- | --- |
| Up 20% or more | Not down more than 20% | Make sign-up first the standard order |
| Up 20% or more | Down more than 20% | Have the newsroom review both results before deciding whether to ship |
| Not up 20% | Either way | Keep today's order |

We'll only count an increase if it meets the 95% confidence threshold.

**What it will not answer.** We won't know whether another position or a combined block would work better. We also don't get enough completed subscriptions to measure a change in them reliably.

## Hypothesis

On the median story, the form sits 86% of the way down the page, but only 28.6% of mobile readers scroll that far.

We believe more readers will click into the form if we move it to where Editor's Picks sits today. We'll know this is true when the rate of clicks into the email field is at least 20% higher than with today's order, at 95% confidence. We'll need to reach the reader count we set before launch.

We believe Editor's Picks will get fewer clicks because fewer readers will scroll far enough to see it. The decision rule above sets how much of a drop we'll accept.

Scroll figures: Microsoft Clarity, 7 to 20 November 2026, 52,869 mobile story views.

## Population and enrollment

- **pages**: newsposts, from the placement below
- **enrollment**: by placement, wherever both blocks render their marker
- **why this enrollment**: we can include everyone reading a story with the usual layout, without having to pick stories by hand.
- **auto_enroll**: not applicable
- **backfill**: not applicable (by placement)
- **editor opt-out**: per story. Editors can take a story out by turning off **Run Target activities here** on either block.
- **which stories take part**: only stories with both blocks and Editor's Picks first. I checked 24 live stories from the homepage: 19 have Editor's Picks first, 4 already have sign-up first, and 1 has Editor's Picks only. We'll leave out roughly one story in six so our control stays consistent.
- **order condition**: **not available** as a framework setting. We'll need to check the order when the activity renders.

## Placement and aspects

- **placement**: `editors-picks` — already registered
- **companion**: `newsletter-signup` — new case, rendered by the newsletter sign-up block. Both blocks use the same decision, so they always move together.
- **aspects**: Placement
- **why these aspects**: readers will see the same form and stories in both Experiences. We're only changing where they appear.
- **location (mbox)**: `editors-picks--placement`, derived. This is where Target delivers its decision.
- **pages**: newsposts
- **deadline**: the A/B default of 1,200 ms. We'll hide both blocks while waiting for Target. If it takes longer, readers see the published order and aren't counted in the test.

## Collisions

Before we build, I checked whether any other activity changes these blocks. "none" means I completed the check and found no conflicts. "none found" means I found no conflicts so far, but still need to confirm.

| Check | How | Result | Checked |
| --- | --- | --- | --- |
| Slug / name | I found no matching names in the repo's `SLUG` constants on `trunk`, the 35 open PRs or Target's 62 activities. PR 1049 was our first attempt at this test and closed without merging | none | 2026-12-16; Target list 2026-12-10 |
| Aspect at `editors-picks` and `newsletter-signup` | Of the four registered activities, only RFY uses `editors-picks`. It controls which stories appear (Content + Copy), not where the block sits | none | 2026-12-16 |
| Location `editors-picks--placement` | I found no live activity here based on the names in Target. The last test, 353400, has been inactive since 2026-11-23. I'll check each activity's location during the Target build | none found | 2026-12-10 |
| Nested placement | On the live monarch story, both blocks sit directly within the story body. Neither sits inside the other | none | 2026-12-10 |
| Page, outside the framework | Six activities are live in Target, and none is named for either block. I can't see which parts of the page they affect, so Zach will confirm | none found | 2026-12-10 |

**Other aspects of this placement:** `recommended-for-you` (RFY), Experience Targeting activity 351649, holds Content + Copy. It determines which stories appear in Editor's Picks. Both Experiences will show the same stories, just in a different position.

RFY counts readers when Editor's Picks comes into view. Fewer readers will reach the list when we move it further down in Experience B, so we'll use RFY's results as a general guide rather than a firm conclusion while this test runs.

## Measurement

- **measurement**: `Measurement::PageLoad`
- **why**: readers in Experience B have to scroll a different distance to reach each block. To compare the two Experiences fairly, we'll count readers when the story loads rather than when they reach a block.

## Experiences

- **shape**: experience-id

| # | Target experience name | What the reader sees | Offer |
| --- | --- | --- | --- |
| 0 | Experience A - Picks first | The control, exactly as the story appears today | none |
| 1 | Experience B - Sign-up first | The same story with the blocks switched | none |

We'll keep these IDs in this order in Target: `experience.id` 0, 1.

**The variable.** Where the two blocks appear. We won't change their content, wording or styling.

## Goals

- **metric**: `Metric::Conversion`, `newsletter-form-engaged`. We count the first click into the email field, once per reader.
- **Primary**: visitors who clicked into the email field ÷ visitors who entered, "Viewed an mbox" on `conversion--newsletter-form-engaged`.
- **Read with it**: visitors who clicked a story in Editor's Picks ÷ visitors who entered. We'll use this rate to check whether Editor's Picks loses too many clicks.
- **Secondary**: completed sign-ups, directional only; Time on Site; Page Views per visit
- **Among readers who reached each block**: **not available**. The framework counts one group of readers per activity. We drafted a way to count each block on PR 1049, but it needs its own ticket first.
- **Guardrails**: each week, we'll check entries per Experience against the expected 50/50 split, chi-square p > 0.01. We'll also have an editor check that both layouts look right on the page.
- **Reporting audiences**: we'll look at mobile and desktop separately for trends, but the test is sized for the full audience.

**Why not completed sign-ups.** Ultimately, we want more subscriptions, but we only get about two a day. We'd need over a million readers per Experience to prove a 20% lift. For now, we can measure whether moving the form leads to more clicks into the email field. If those clicks don't turn into subscriptions, moving the form alone may not be enough.

## Sizing

**In short:** plan for five weeks to see whether Editor's Picks keeps its clicks. We'll run at least two full weeks to include weekday and weekend readers. We'll stop by eight weeks. After that, readers get used to the new layout, and outside events can skew the results. This also makes room for the next test.

| Input | Value | Source |
| --- | --- | --- |
| Baseline, clicks into the form | not measured | We don't track this yet; see the day-7 rule |
| Baseline, Editor's Picks clicks | 0.83% | Parse.ly, four weeks to 2026-11-25, from the PR 1049 brief |
| Baseline, completed sign-ups | 0.04% | Parse.ly, same period, from the PR 1049 brief |
| Entrants per day, both Experiences | ~2,500 | PR 1049 brief: 2,000 to 4,000 on stories with both blocks, minus the one in six we leave out |
| Relative MDE, pre-registered | 20% | decision: the smallest lift we plan to detect |
| Visitors per Experience needed | see below | two-proportion formula, α 0.05 two-sided, power 0.80 |
| Calendar | at least two full weeks, stop at eight weeks | decision |

We don't track clicks into the email field yet, so we don't know exactly how long the test will take. The lower the click rate, the more readers we'll need.

| If today's rate is | A 20% lift is | Visitors needed per Experience | How long we'll need |
| --- | --- | --- | --- |
| 1% | 1.2% | 42,700 | 5 weeks |
| 2% | 2.4% | 21,100 | 3 weeks |
| 3% | 3.6% | 13,900 | 2 weeks, the minimum |

**Day-7 rule:** after the first week, we'll check the click rate across both Experiences combined. We don't look at which one is winning. We'll use the closest row in the table to decide how long to run. If the rate is below about 0.6%, eight weeks won't be enough to detect a 20% lift. We'll aim for a 30% lift instead and update the form's threshold in the decision rule to 30%.

Either way, we'll need five weeks for Editor's Picks. Detecting a 20% drop in its clicks requires about 42,200 readers per Experience.

**Not detectable at this traffic:** changes in completed sign-ups or lifts below 20%. If the form's click rate is below about 0.3%, we won't be able to detect even a 30% lift in eight weeks. We'll end the test without a verdict. We're setting these limits before launch.

## Traffic allocation

50 / 50, per visitor. Readers who come back see the same Experience.

## Threats to validity

1. **The hold reaches every story.** We hide both blocks while waiting for Target, so readers don't see them move. Once we activate the test, this affects every Editor's Picks and newsletter sign-up form on the site, even on stories we aren't testing.
2. **Switch-offs before 2026-09-11: not applicable.** There's no backfill, and editors can still opt a story out on either block.
3. **Reaching for the field isn't subscribing.** Clicking into the form is a sign of interest, not a completed subscription. We'll report both, but we don't have enough sign-ups to draw conclusions.
4. **Two things move at once.** We're moving Editor's Picks as well as the form. If the new order works better, we won't know whether that's down to the form's position alone.
5. **The result speaks for the normal layout only.** Stories that already have sign-up first are left out, and they may differ from the ones we're testing.
6. **The traffic figures are borrowed** from the PR 1049 brief. I'll check them again before we launch.

## Review log

| Date | Raised by | Point | Answer | Changed |
| --- | --- | --- | --- | --- |
| 2026-12-03 | Zach | Cover subscriptions, an Editor's Picks hypothesis, readers who reach each block, and what to do if one metric improves while the other drops | I addressed three of these. The fourth, counting readers who reach each block, is marked not available, and I've explained what it needs | Hypothesis, Goals, the decision rule |
| 2026-12-09 | Alex | Use one threshold, not 12% in one place and 20% in another | I set the threshold at 20% throughout | whole brief |
| 2026-12-10 | Thara | The control isn't consistent across stories: 4 of 24 already have sign-up first | I changed the enrollment rule to include only stories with Editor's Picks first | "which stories take part" |
| 2026-12-10 | Thara | Should we leave out sign-up-first stories, even though the framework has no setting for it? | I recommend leaving them out, so every reader in the control sees the same order. Open until reviewers agree | |
| 2026-12-10 | Thara | Do we need to count readers who reach each block before running the test? | I'd run the test without it and track that work in a separate ticket. Open until reviewers agree | |
| 2026-12-10 | Thara | Should we keep the sitewide hold, so readers in Experience B don't see the blocks move? | I'd keep it and check stories outside the test before activation. Open until reviewers agree | |
| 2026-12-16 | Thara | What if the Editor's Picks result is still inconclusive when the test ends? | I'd treat it like a split result and have the newsroom review both numbers. Open until reviewers agree | |

**Approved as solid by:** not yet approved.

## Target

I haven't created or changed anything in Adobe Target yet.

- **path taken**: not started
- **location (mbox)**: `editors-picks--placement`
- **audience**: "activities.editors-picks-newsletter-swap is present", still to create
- **activity**: we'll create it and leave it in saved state
- **offers**: none needed for the experience-id shape
- **priority**: we'll set this during the build
- **checklist**: not started
- **collisions re-checked**: we'll check again during the Target build

## Verification

Not started.

## Results

See `RESULTS.md` once the A/B Test concludes.
