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

**Decision.** Here's how we'll decide which order to keep:

| Clicks into the email field | Editor's Picks clicks | What we'll do |
| --- | --- | --- |
| Up 20% or more | Not down more than 20% | Make sign-up first the standard order |
| Up 20% or more | Down more than 20% | Let the newsroom review both results before deciding whether to ship |
| Not up 20% | Either way | Keep today's order |

An increase only counts if we can show it at 95% confidence.

**What it will not answer.** We won't know whether another position or combining the blocks would work better. We also have too few newsletter sign-ups to reliably measure a change.

## Hypothesis

The form's typical position (median) is 86% down the page. Only 28.6% of mobile readers scroll that far.

We believe moving the form up to where Editor's Picks sits today will encourage more readers to click into it.

We'll know this is true when the rate of clicks into the email field is at least 20% higher than with today's order, at 95% confidence. We'll need to reach the reader count we set before launch.

We believe Editor's Picks will get fewer clicks because fewer readers will scroll far enough to see it. The decision rule above sets how much of a decrease we'll accept.

Scroll figures: Microsoft Clarity, 7 to 20 November 2026, 52,869 mobile story views.

## Population and enrollment

- **pages**: newsposts, using the placement below
- **enrollment**: by placement. Stories qualify when both blocks provide their test markers.
- **why this enrollment**: we can include readers of the usual layout without picking stories by hand.
- **auto_enroll**: not applicable
- **backfill**: not applicable (by placement). We don't need to add older stories manually.
- **editor opt-out**: editors can exclude a story by turning off **Run Target activities here** on either block.
- **which stories take part**: stories with both blocks and Editor's Picks first. I checked 24 live stories from the homepage: 19 have Editor's Picks first, 4 have sign-up first, and 1 has Editor's Picks only. Leaving out roughly one story in six gives us a consistent starting layout.
- **order condition**: **not available** as a framework setting. We'll check the order when the activity runs.

## Placement and aspects

- **placement**: `editors-picks` — already registered
- **companion**: `newsletter-signup` — a new case for the newsletter sign-up block. Target makes one decision for both blocks so they move together.
- **aspects**: Placement
- **why these aspects**: we're testing where the blocks appear, not what's inside them. Readers see the same form and stories in both Experiences.
- **location (mbox)**: `editors-picks--placement`, generated from the placement and aspect. An mbox is where Target delivers its decision.
- **pages**: newsposts
- **deadline**: the standard A/B Test wait of 1,200 ms. Both blocks stay hidden while Target decides. If it takes longer, readers see the original order and aren't counted in the test.

## Collisions

I checked whether other activities could interfere with this test. "none" means the check is complete. "none found" means there's no conflict so far, but we still need to confirm.

| Check | How | Result | Checked |
| --- | --- | --- | --- |
| Slug / name | I checked the repo's `SLUG` constants on `trunk`, the 35 open PRs and the names of Target's 62 activities. No other name matches. PR 1049 was our first attempt and closed without merging | none | 2026-12-16; Target list 2026-12-10 |
| Aspect at `editors-picks` and `newsletter-signup` | Of the four registered activities, only Recommended for You (RFY) uses `editors-picks`. It controls what's in the block (Content + Copy), not where it appears | none | 2026-12-16 |
| Location `editors-picks--placement` | No live activity name in Target matches this location. The last test here, 353400, has been inactive since 2026-11-23. I'll check each activity's location during the Target build | none found | 2026-12-10 |
| Nested placement | I checked the live monarch story. Both blocks sit directly in the story body. Neither sits inside the other | none | 2026-12-10 |
| Page, outside the framework | Six activities are live in Target. None is named for either block. I can't see which parts of the page they change, so Zach will confirm | none found | 2026-12-10 |

**Other aspects of this placement:** `recommended-for-you` (RFY), Experience Targeting activity 351649, holds Content + Copy. It determines which stories appear in Editor's Picks. We're moving the list without changing its content.

RFY counts readers when the list comes into view. Fewer readers will reach it when it sits lower in Experience B. For now, we'll use RFY's results as a general guide.

## Measurement

- **measurement**: `Measurement::PageLoad`
- **why**: readers scroll different distances to reach each block depending on its position. For a fair comparison, we'll count readers when the story loads, not when they reach a block.

## Experiences

- **shape**: experience-id. The page uses the ID from Target to decide which order to show.

| # | Target experience name | What the reader sees | Offer |
| --- | --- | --- | --- |
| 0 | Experience A - Picks first | Today's order. This is our control | none |
| 1 | Experience B - Sign-up first | The same story with the blocks switched | none |

We'll use these IDs to match each order in Target: `experience.id` 0, 1.

**The variable.** Only the order changes. The content, wording and styling stay the same.

## Goals

- **metric**: `Metric::Conversion`, `newsletter-form-engaged`. We count the first click into the email field, once per reader.
- **Primary**: the share of test visitors who click into the email field. In Target, this is "Viewed an mbox" on `conversion--newsletter-form-engaged`.
- **Read with it**: the share of test visitors who click a story in Editor's Picks. This tells us how Editor's Picks performs in the new order.
- **Secondary**: completed sign-ups, for general trends only; Time on Site; Page Views per visit
- **Among readers who reached each block**: **not available**. We can count everyone in the test, but not how many reach each block. We drafted a way to do this on PR 1049. It needs its own ticket.
- **Guardrails**: each week, we'll make sure readers are split evenly between Experiences (50/50, chi-square p > 0.01). An editor will also check that both layouts look right.
- **Reporting audiences**: we'll report mobile and desktop trends separately. The results are designed to be reliable across all readers combined.

**Why not completed sign-ups.** More subscriptions are our goal, but we only get about two a day. We'd need over a million readers per Experience to show a 20% increase. For now, we'll measure whether more readers click into the form. If those clicks don't lead to more subscriptions, moving the form alone may not be enough.

## Sizing

**In short:** plan for five weeks to see whether Editor's Picks keeps its clicks. We'll run at least two full weeks to include weekday and weekend readers. We'll stop by eight weeks. After that, readers get used to the new layout, and outside events can affect the results. Stopping also makes room for the next test.

| Input | Value | Source |
| --- | --- | --- |
| Baseline, clicks into the form | not measured | We don't track this yet; see the day-7 rule |
| Baseline, Editor's Picks clicks | 0.83% | Parse.ly, four weeks to 2026-11-25, from the PR 1049 brief |
| Baseline, completed sign-ups | 0.04% | Parse.ly, same period, from the PR 1049 brief |
| Entrants per day, both Experiences | ~2,500 | PR 1049 brief: 2,000 to 4,000 on stories with both blocks, minus the one in six we leave out |
| Relative MDE, pre-registered | 20% | decision: the smallest increase we plan to measure |
| Visitors per Experience needed | see below | two-proportion formula for comparing rates, α 0.05 two-sided, power 0.80 |
| Calendar | at least two full weeks, stop at eight weeks | decision |

We don't track email field clicks yet. The fewer readers who click, the more readers we'll need in the test.

| If today's rate is | A 20% lift is | Visitors needed per Experience | How long we'll need |
| --- | --- | --- | --- |
| 1% | 1.2% | 42,700 | 5 weeks |
| 2% | 2.4% | 21,100 | 3 weeks |
| 3% | 3.6% | 13,900 | 2 weeks, the minimum |

**Day-7 rule:** after the first week, we'll check the click rate for both Experiences combined. We don't look at which one is winning. We'll pick the closest row above to decide how long to run.

If the rate is below about 0.6%, eight weeks won't be enough to reliably measure a 20% increase. We'll look for a 30% increase instead. The form's threshold in the decision rule will also change to 30%.

Either way, Editor's Picks needs five weeks. With about 42,200 readers per Experience, we'll know whether it keeps its clicks, to within 20%.

**Not detectable at this traffic:** changes in completed sign-ups or increases below 20%. If fewer than about 0.3% of readers click into the form, even eight weeks won't be enough to measure a 30% increase. We'll end the test without a verdict. We're setting these limits before launch.

## Traffic allocation

We'll split readers 50 / 50 between the two Experiences. Returning readers see the same order.

## Threats to validity

1. **The wait affects every story.** Both blocks stay hidden briefly while Target decides, so readers don't see them move. Once the test is on, this applies to all stories with these blocks, even those outside the test.
2. **Switch-offs before 2026-09-11: not applicable.** We aren't adding older stories through a backfill. Editors can still exclude a story from either block.
3. **Clicking isn't subscribing.** Clicking into the email field shows interest, not a completed sign-up. We'll report both, but there are too few sign-ups to draw conclusions.
4. **Both blocks move.** If the new order works better, we can't give all the credit to the form's new position.
5. **The results apply to the usual layout.** We exclude stories that already have sign-up first. Readers may behave differently on those stories.
6. **The traffic figures are borrowed.** They come from the PR 1049 brief. I'll check them again before launch.

## Review log

| Date | Raised by | Point | Answer | Changed |
| --- | --- | --- | --- | --- |
| 2026-12-03 | Zach | Cover subscriptions, an Editor's Picks hypothesis, readers who reach each block, and what to do if one result improves while the other declines | I addressed three. The fourth, counting readers who reach each block, is marked not available and explained in Goals | Hypothesis, Goals, the decision rule |
| 2026-12-09 | Alex | Use one threshold, not 12% in one place and 20% in another | I set the threshold at 20% throughout | whole brief |
| 2026-12-10 | Thara | Stories don't all start with the same order: 4 of 24 already have sign-up first | I changed the rule so only stories with Editor's Picks first qualify | "which stories take part" |
| 2026-12-10 | Thara | Should we exclude sign-up-first stories even though the framework has no setting for it? | I'd exclude them so every control story starts with the same order. Open until reviewers agree | |
| 2026-12-10 | Thara | Should we count readers who reach each block before running the test? | I'd run the test without it and create a separate ticket for that work. Open until reviewers agree | |
| 2026-12-10 | Thara | Should we hide both blocks while Target decides, even outside the test? | I'd keep the short wait and check stories outside the test before launch. Open until reviewers agree | |
| 2026-12-16 | Thara | What if we can't tell how well Editor's Picks performed when the test ends? | I'd have the newsroom review both results before deciding whether to ship. Open until reviewers agree | |

**Approved as solid by:** not yet approved.

## Target

I haven't created or changed anything in Adobe Target yet.

- **path taken**: not started
- **location (mbox)**: `editors-picks--placement`
- **audience**: "activities.editors-picks-newsletter-swap is present", still to create
- **activity**: we'll create and save it without activating it
- **offers**: none. The page uses the experience-id to set the order.
- **priority**: we'll set this during the build
- **checklist**: not started
- **collisions re-checked**: we'll confirm during the Target build

## Verification

Not started.

## Results

See `RESULTS.md` when the A/B Test ends.
