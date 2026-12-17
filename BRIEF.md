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

**Question.** Will more readers subscribe to the newsletter if we move the form above Editor's Picks on stories with both blocks?

**Decision.** After eight full weeks, we'll use this rule to decide which order to keep:

| Completed sign-ups | Editor's Picks clicks | What we'll do |
| --- | --- | --- |
| Up 82% or more | Not down 18% or more | Make sign-up first the standard order |
| Up 82% or more | Down 18% or more | Have the newsroom review both results before deciding whether to ship |
| Not up 82% | Either way | Keep today's order |

These numbers come from how many readers we expect over eight weeks. They're the smallest changes we can reliably measure. Smaller changes are harder to distinguish from chance. A change only counts if we can show it at 95% confidence.

We'll look at phones and desktop separately and together. If the results differ in opposite directions, the newsroom will review both before we ship.

**What it will not answer.** We won't know whether another position or combining the blocks would work better. An improvement below 82% may be too small to prove. In that case, we'll end without a verdict.

## Hypothesis

The form's typical position (median) is 86% down the page. Only 28.6% of mobile readers scroll that far.

We believe moving the form up to where Editor's Picks sits today will encourage more readers to subscribe.

We'll know this is true when the sign-up rate is at least 82% higher than with today's order. We'll measure this at 95% confidence after eight full weeks.

We believe Editor's Picks will get fewer clicks overall because fewer readers will scroll far enough to see it. Those who reach it may be more or less likely to click. That's why we'll measure both.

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

- **metric**: `Metric::Conversion`. We count completed newsletter sign-ups, once per reader. The page reports each successful submission to Target. We'll set the event name during the build.
- **Primary**: the percentage of test visitors who subscribe. This is our main measure because we want more subscribers.
- **Read with it**: the percentage of test visitors who click a story in Editor's Picks. This helps us understand how the new order affects story clicks.
- **Among readers who reached each block**: we'll measure how often readers subscribe after seeing the form and how often they click after seeing Editor's Picks. This helps explain the overall results but doesn't determine whether we ship. The page will report each block when it first comes into view. The framework already has a came-into-view signal and a way to report named events. I'll confirm in the build that they work together.
- **Secondary**: clicks into the email field, as an early sign of interest only; Time on Site; Page Views per visit
- **Guardrails**: each week, we'll check that readers are evenly split between Experiences (50/50, chi-square p > 0.01). An editor will also check that both layouts look right.
- **Reporting audiences**: phones and desktop, separately and together. An earlier Editor's Picks test showed fewer clicks on phones and more on desktop. Looking only at the overall result could hide that difference.

**Why two kinds of numbers.** Here's a made-up example. When Editor's Picks sits in the middle, 100 readers see it and 20 click. At the end, only 30 see it, but 15 click. Total clicks go from 20 to 15, even though the readers who see it are more likely to click: 50% against 20%. The overall results help us decide whether to ship. The other numbers help us understand why.

## Sizing

**In short:** we'll launch as soon as it's built and run for eight full weeks. No early stops or changes to the targets. The targets were worked out for eight weeks of readers, so stopping sooner would give us a result we couldn't trust.

| Input | Value | Source |
| --- | --- | --- |
| Baseline, completed sign-ups | 0.056% | 76 readers out of about 135,000 in 30 days; pulled by Zach, shared 2026-12-16 |
| Baseline, Editor's Picks clicks per reader | 0.83% | Parse.ly, four weeks to 2026-11-25, from the PR 1049 brief; to confirm against Zach's pull |
| Baseline, Editor's Picks clicks among readers who see it | about 2% | pulled by Zach, shared 2026-12-16 |
| Entrants per day, both Experiences | ~2,100 | Zach's estimate: stories get about 4,500 readers a day. On the 150 most-read pages, 47% of readers were on stories with both blocks in the usual order. These pages account for about half of story traffic |
| Visitors per Experience | 58,800 | 2,100 a day for 56 days, split in two |
| Relative MDE, pre-registered | 82% for sign-ups, 18% for Editor's Picks clicks | two-proportion formula, α 0.05 two-sided, power 0.80, using the figures above. I re-ran it and got 81.7% and 18.7% |
| Calendar | eight full weeks, no early stop | decision: the targets are based on eight weeks of readers |

Why is the sign-up target so high? We only get two or three sign-ups a day. A 20% increase would mean about half an extra sign-up a day. Our daily numbers already vary more than that. It's like flipping a coin ten times to find out whether it's slightly weighted.

**Not detectable at this traffic:** increases in sign-ups below 82% or changes in Editor's Picks clicks below 18%. Smaller changes may leave us without a clear answer. We're setting these limits before launch.

## Traffic allocation

We'll split readers 50 / 50 between the two Experiences. Returning readers see the same order.

## Threats to validity

1. **The wait affects every story.** Both blocks stay hidden briefly while Target decides, so readers don't see them move. Once the test is on, this applies to all stories with these blocks, even those outside the test.
2. **Switch-offs before 2026-09-11: not applicable.** This test has no backfill. Editors can still exclude a story from either block.
3. **Sign-ups are rare.** We only get two or three a day, so we can reliably measure only a large increase. A smaller improvement may go unnoticed.
4. **Both blocks move.** If the new order works better, we won't know whether the form's new position alone made the difference.
5. **The results apply to the usual layout.** We exclude stories that already have sign-up first. Readers may behave differently on those stories.
6. **The reader count is an estimate.** It comes from the 150 most-read pages, which account for about half of story traffic. If fewer readers enter the test than expected, smaller changes will be harder to measure.
7. **Phones and desktop may disagree.** This happened in the earlier Editor's Picks test, when phones accounted for 59% of readers. We'll look at each separately.

## Review log

| Date | Raised by | Point | Answer | Changed |
| --- | --- | --- | --- | --- |
| 2026-12-03 | Zach | Cover subscriptions, an Editor's Picks hypothesis, readers who reach each block, and what to do if one result improves while the other declines | I addressed three of these. Counting readers who reach each block was marked not available. Updated 2026-12-16: we'll include it in this build | Hypothesis, Goals, the decision rule |
| 2026-12-09 | Alex | Use one threshold, not 12% in one place and 20% in another | I set the threshold at 20% throughout. Replaced on 2026-12-17 with targets calculated from the formula | whole brief |
| 2026-12-10 | Thara | Stories don't all start with the same order: 4 of 24 already have sign-up first | I changed the rule to include only stories with Editor's Picks first | "which stories take part" |
| 2026-12-10 | Thara | Should we exclude sign-up-first stories even though the framework has no setting for it? | I'd exclude them so every control story starts with the same order. Open until reviewers agree | |
| 2026-12-10 | Thara | Should we count readers who reach each block before running the test? | I'd planned to run without it. Settled on 2026-12-16: we'll include it in this build | |
| 2026-12-10 | Thara | Should we hide both blocks while Target decides, even outside the test? | I'd keep the short wait and check stories outside the test before launch. Open until reviewers agree | |
| 2026-12-16 | Thara | What if we can't tell how well Editor's Picks performed when the test ends? | I'd have the newsroom review both results before deciding whether to ship. Open until reviewers agree | |
| 2026-12-16 | Zach | Use completed sign-ups to make the decision, not clicks into the email field | Done. Completed sign-ups are the main measure. Field clicks remain an early sign of interest | Question, Hypothesis, Goals |
| 2026-12-16 | Zach | Replace the 20% target with targets calculated from the formula | Done. We're using 82% for sign-ups and 18% for Editor's Picks clicks. I re-ran the formula and got 81.7% and 18.7% | the decision rule, Sizing |
| 2026-12-16 | Zach | Count readers who reach each block | Done. We'll measure results across all test readers and among those who see each block. The overall results decide whether we ship | Goals |
| 2026-12-16 | Zach | Don't change the targets after seeing results | Done. I removed the day-7 rule. We'll set the targets before launch | Sizing |
| 2026-12-16 | Zach | Use current baselines | Done. Sizing now uses Zach's figures and identifies each source | Sizing |
| 2026-12-16 | Zach | Launch as soon as it's built and run the full eight weeks | Done. Eight full weeks, no early stops | Sizing |
| 2026-12-17 | Thara | Do sign-ups need to increase by 82%, or is any increase at 95% confidence enough? | The test is sized to measure an 82% increase. A smaller increase could still meet 95% confidence. I'd base our decision on 95% confidence. Open until reviewers agree | |
| 2026-12-17 | Thara | What should we do if phones and desktop show different results? | I'd have the newsroom review both before shipping, since phones account for most of our readers. Open until reviewers agree | |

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
