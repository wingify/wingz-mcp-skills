---
name: wingify-campaign-results
description: Read and explain Wingify campaign results with the Wingify connector. Use when the user asks how a test or campaign is doing, which variation is winning, whether a result is significant, how long a test must run or how many visitors it needs, how results differ by device, country or other segment, how they moved day by day, or why a variation won or lost (heatmaps and session recordings). Also for listing the account's campaigns.
---

# Reading Wingify campaign results

Tool names below are the Wingify connector's tools. Depending on the app they
may appear with a prefix; match on the name.

## Which tool

| Question | Tool |
|---|---|
| Which campaigns exist, what is running | `get_campaigns_overview_tool` |
| How is this test doing, who is winning | `fetch_campaign_report_tool` |
| How did it move over time | `fetch_campaign_daywise_data_report_tool` |
| How long must it run, how many visitors | `calculate_sample_size_tool` |
| Results of a personalization campaign | `get_personalization_report` (wingify-personalization skill) |
| Where visitors click on a page or variation | `get_heatmap_clicks_tool` |
| What visitors did in their sessions | `get_recording_data_tool` |

## Finding the campaign

When the user names a campaign instead of giving an ID, call
`get_campaigns_overview_tool` with `search`. It lists running and paused
campaigns by default; add `"NOT_STARTED"` to `statuses` for drafts. Stopped
and archived campaigns are not listed. Show the table it returns as it is.
If exactly one campaign matches, carry on with its ID without asking.

## The report

`fetch_campaign_report_tool` returns, per variation and goal: visitors,
conversions, conversion rate, lift over control and chance to beat control,
with the goal and variation IDs.

- `segment_description` narrows it to an audience in plain words: "mobile
  visitors from the US". `start_time` and `end_time` are `YYYY-MM-DD`.
- To compare several audiences (mobile vs desktop, new vs returning), make
  one report call per audience and compare the results side by side.
- Lead with the primary metric. Then mention secondary and guardrail metrics
  that moved.
- Quote numbers from the report. Do not recompute rates or significance
  yourself.

How to word the outcome:

- Give each variation one verdict: winning, losing or inconclusive. Call a
  winner only when the report says the result is significant; the winner is
  the variation with the best lift on the primary metric, as long as no
  guardrail got worse.
- A lift with a low chance to beat control is not a win yet. Say what the
  number is and that the test needs more data.
- Few visitors or few conversions per variation: say the result is early,
  whatever the lift.
- A segment cut has less data than the whole test. A "winner" found only in
  one of many segments is a lead to test, not a result.
- A guardrail that got worse belongs next to the headline, not after it.

For "is it significant and how much longer", call the report first, then
`calculate_sample_size_tool` with the `campaign_id`.

## Sample size and duration

`calculate_sample_size_tool` works two ways:

- **Existing campaign**: pass `campaign_id` (and `goal_id` for a metric other
  than the primary). It reads the rest from the campaign; other inputs are
  ignored.
- **Planned test**: leave `campaign_id` out. Give `avg` (the current rate as a
  decimal, 0.05 for 5 percent) and `mde`, the smallest relative lift worth
  finding (0.20 means 5 percent to 6 percent). Use 0.20 when the user gives
  none, and say so. `variations` counts the control too. `total_visitors` and
  `experiment_uptime` turn the answer into a duration.

A smaller lift to detect needs many more visitors. When the answer is
impractical, offer the options: a larger change, a more frequent metric, more
traffic, or fewer variations.

## Why: heatmaps and recordings

Use these when the user asks why, or what visitors did.

`get_heatmap_clicks_tool`
- For a campaign: pass `campaign_id`, and `variation_id` for one variation.
- For a page outside a campaign: pass `url` with both `start_time` and
  `end_time`. With no dates from the user, use the last 30 days.

`get_recording_data_tool`
- For a campaign: `campaign_id`, plus `variation_id` whenever the user names a
  variation or the control.
- Without a campaign: describe the audience in `segment_description`.
- More results: repeat the identical call with `offset` set to the next
  offset given in the response.

**Variation numbers differ between tools.** In these two tools the control is
0 and variation N is N. In the report, in `update_campaign_config` and in
`rollout_campaign_variation_tool`, use the IDs the report shows (the control
is 1). Do not carry an ID from one group to the other.

Recordings and heatmaps are a sample. Present what they show as observations
that support or question the numbers, not as proof.

## What to do next

- A clear winner the user wants live for everyone: wingify-campaign-launch
  skill, rolling out a winner.
- A follow-up test: wingify-ab-testing skill.
