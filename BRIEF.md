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

**Question.** On stories with both blocks, are readers more likely to click into the newsletter form when it appears before Editor's Picks?

**Decision.** One rule, set before the test begins:

| Reaching for the form | Editor's Picks clicks | What we do |
| --- | --- | --- |
| Up 20% or more | Not down more than 20% | Ship sign-up first as the standard order |
| Up 20% or more | Down more than 20% | Don't ship based on this test alone. The newsroom reviews both numbers |
| Not up 20% | Either way | Keep today's order |

"Up" means up at 95% confidence. A lift that doesn't reach it counts as not up.

**What it will not answer.** Whether another position works better than either order, or whether combining the blocks would help. Completed subscriptions are too rare for this test to prove a change in them.

## Hypothesis

The form sits a median 86% of the way down a story. Only 28.6% of mobile readers scroll that far. We believe moving it up to where Editor's Picks sits will cause more readers to click into it.

We'll know this is true when clicks into the email field show a 20% relative lift at 95% confidence, once we reach the pre-registered sample.

Editor's Picks should lose some clicks, because fewer readers will see the list near the end of the story. The rule above sets how much of a drop we'll accept.

Scroll figures: Microsoft Clarity, 7 to 20 November 2026, 52,869 mobile story views.

## Population and enrollment

- **pages**: newsposts, from the placement below
- **enrollment**: by placement, wherever both blocks rendered their marker
- **why this enrollment**: we want to include every reader of the normal layout without selecting stories by hand.
- **auto_enroll**: not applicable
- **backfill**: not applicable (by placement)
- **editor opt-out**: per story. Turning off **Run Target activities here** on either block takes the story out.
- **which stories take part**: only stories with both blocks and Editor's Picks first. I checked 24 live stories from the homepage: 19 run Editor's Picks first, 4 already run the sign-up first, and 1 has Editor's Picks only. Leaving out the sign-up-first stories keeps the control the same on every page. That's roughly one story in six.
- **order condition**: **not available** as a framework setting. The activity must check the order when it renders.

## Placement and aspects

- **placement**: `editors-picks` — registered
- **companion**: `newsletter-signup` — new case, rendered by the newsletter sign-up block. One decision controls both blocks, so they always swap together.
- **aspects**: Placement
- **why these aspects**: only the positions change. The form and the stories stay the same in both Experiences.
- **location (mbox)**: `editors-picks--placement`, derived. An mbox is the named slot where Target delivers its decision.
- **pages**: newsposts
- **deadline**: the A/B default, 1,200 ms. Both blocks stay hidden until Target decides. If the decision comes late, the page keeps its published order and the reader isn't counted.

## Collisions

| Check | How | Result | Checked |
| --- | --- | --- | --- |
| Slug / name | Checked repo `SLUG` constants on `trunk`, the 35 open PRs and Target's 62 activities by name. Closed PR 1049 was the first attempt at this test and never merged | none | 2026-12-16; Target list 2026-12-10 |
| Aspect at `editors-picks` and `newsletter-signup` | Checked the four registered activities. Only RFY uses `editors-picks`, and it holds Content + Copy | none | 2026-12-16 |
| Location `editors-picks--placement` | Checked Target's Activities list by name and status. The last test here, 353400, has been inactive since 2026-11-23. Each activity's own location wasn't opened, so we'll repeat this check during the Target build | none found | 2026-12-10 |
| Nested placement | On the live monarch story, both blocks are direct children of the story body | none | 2026-12-10 |
| Page, outside the framework | Six activities are live in Target. None is named for either block. Their selectors can't be read from outside, so Zach will confirm | none found | 2026-12-10 |

**Other aspects of this placement:** `recommended-for-you` (RFY), Experience Targeting activity 351649, holds Content + Copy. It fills Editor's Picks with the same stories in both Experiences, so only the order differs.

RFY counts readers when Editor's Picks comes into view. Since Experience B moves the list lower, we'll treat RFY's own numbers as directional during this test.

## Measurement

- **measurement**: `Measurement::PageLoad`
- **why**: Experience B changes how far readers scroll to reach each block. Counting on scroll would compare different groups of readers. Instead, we count every reader served the story.

## Experiences

- **shape**: experience-id

| # | Target experience name | What the reader sees | Offer |
| --- | --- | --- | --- |
| 0 | Experience A - Picks first | Control: the story as it appears today | none |
| 1 | Experience B - Sign-up first | The two blocks switch places | none |

The order above is the contract: `experience.id` 0, 1.

**The variable.** The order of the two blocks. Their content, wording and styling stay the same.

## Goals

- **metric**: `Metric::Conversion`, `newsletter-form-engaged`. The form reports the first click into the email field, once per reader.
- **Primary**: visitors who clicked into the email field ÷ visitors who entered, "Viewed an mbox" on `conversion--newsletter-form-engaged`.
- **Read with it**: visitors who clicked a story in Editor's Picks ÷ visitors who entered. This is the second column of the rule.
- **Secondary**: completed sign-ups, directional only; Time on Site; Page Views per visit
- **Among readers who reached each block**: **not available**. The framework counts one group of readers per activity. A second count was drafted on PR 1049 but needs its own ticket first.
- **Guardrails**: a weekly sample ratio check, entries per Experience against 50/50, chi-square p > 0.01; an editorial spot check that both blocks sit well in each order
- **Reporting audiences**: mobile and desktop, directional only. The test is powered for the full audience.

**Why not completed sign-ups.** That's the outcome we want, but we get about two a day. Proving a 20% lift would take over a million readers per Experience. Clicks into the field tell us whether position matters. If more readers reach for the form without signing up, changing its position alone may not be enough.

## Sizing

| Input | Value | Source |
| --- | --- | --- |
| Baseline, reaching for the form | not measured | The event doesn't exist yet; see the day-7 rule |
| Baseline, Editor's Picks clicks | 0.83% | Parse.ly, four weeks to 2026-11-25, from the PR 1049 brief |
| Baseline, completed sign-ups | 0.04% | same |
| Entrants per day, both Experiences | ~2,500 | same: 2,000 to 4,000 on stories with both blocks, less the one in six left out |
| Relative MDE, pre-registered | 20% | decision. MDE is the smallest lift the test is built to prove |
| Visitors per Experience needed | see below | two-proportion formula, α 0.05 two-sided, power 0.80 |
| Calendar | at least two full weeks, stop at eight | decision |

We don't measure clicks into the email field today, in Target or anywhere else, so we've sized the test for three possible rates:

| If today's rate is | A 20% lift is | Visitors per Experience | Run time |
| --- | --- | --- | --- |
| 1% | 1.2% | 42,700 | 5 weeks |
| 2% | 2.4% | 21,100 | 3 weeks |
| 3% | 3.6% | 13,900 | 2 weeks, the minimum |

**Day-7 rule:** on day 7, we'll use the combined form rate to pick a row, without comparing the Experiences. Below about 0.6%, we can't prove a 20% lift in eight weeks, so the bar becomes 30%. The decision rule's 20% for the form then reads 30%.

Editor's Picks needs about 42,200 visitors per Experience to detect a 20% drop, so we should plan for five weeks either way.

**Not detectable at this traffic:** any change in completed sign-ups, or any lift under 20%. If the form rate is below about 0.3%, even a 30% lift can't be proven in eight weeks, and the test ends without a verdict. Declared up front.

## Traffic allocation

50 / 50, per visitor. Returning visitors keep the same Experience.

## Threats to validity

1. **The hold reaches every story.** Hiding both blocks until Target decides stops readers from seeing them move. Once the activity is live, this applies to every Editor's Picks and sign-up form on the site, including stories outside the test.
2. **Switch-offs before 2026-09-11: not applicable.** There's no backfill, and editors can still take a story out on either block.
3. **Reaching for the field isn't subscribing.** It's a stand-in. We'll also report completed sign-ups, but there are too few to draw conclusions.
4. **Two things move at once.** Editor's Picks moves too, so we can't credit a win to the form's new position alone.
5. **The result speaks for the normal layout only.** Sign-up-first stories are left out and may differ from the stories we test.
6. **The traffic figures are borrowed** from the PR 1049 brief. We'll check them again before launch.

## Review log

| Date | Raised by | Point | Answer | Changed |
| --- | --- | --- | --- | --- |
| 2026-12-03 | Zach | Cover subscriptions, an Editor's Picks hypothesis, readers who reach each block, and what happens when the results split | I covered three: subscriptions, the Editor's Picks hypothesis and the split-result rule. I marked the fourth, the count of readers who reach each block, not available, with what it needs | Hypothesis, Goals, the decision rule |
| 2026-12-09 | Alex | One bar, not 12% in one place and 20% in another | I set one bar, 20%, throughout | whole brief |
| 2026-12-10 | Thara | The control isn't the same on every story: 4 of 24 already run sign-up first | I changed the enrollment rule: a story enters only when Editor's Picks comes first | "which stories take part" |
| 2026-12-10 | Thara | Leave out sign-up-first stories, even though the framework has no setting for it? | Proposed: leave them out, so the control is the same on every page. Open until reviewers agree | |
| 2026-12-10 | Thara | Build the count of readers who reach each block first, or go ahead without it? | Proposed: go ahead without it and give the count its own ticket. Open until reviewers agree | |
| 2026-12-10 | Thara | Keep the sitewide hold, so readers in Experience B never see the blocks move? | Proposed: keep it, and check stories outside the test before activation. Open until reviewers agree | |
| 2026-12-16 | Thara | What do we do if the Editor's Picks result is inconclusive when the test stops? | Proposed: treat it like a split result, so the newsroom reviews both numbers. Open until reviewers agree | |

**Approved as solid by:** not yet approved.

## Target

Nothing has been created or changed in Adobe Target.

- **path taken**: not started
- **location (mbox)**: `editors-picks--placement`
- **audience**: "activities.editors-picks-newsletter-swap is present", to create
- **activity**: to create, in saved state
- **offers**: none (experience-id shape)
- **priority**: to set
- **checklist**: not started
- **collisions re-checked**: at the Target build

## Verification

Not started.

## Results

See `RESULTS.md` once the A/B Test concludes.
