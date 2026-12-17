---
name: wingify-campaign-launch
description: Take a Wingify campaign live and control it with the Wingify connector - preview it, put it in QA mode for testers, start, pause or resume it, schedule a start or stop, and roll out a winning variation to all visitors. Use when the user says launch, go live, start, publish, QA, test it first, pause, stop, schedule, ship or deploy the winner, for an A/B test, split URL test or personalization campaign.
---

# Launching and controlling Wingify campaigns

These tools change what real visitors see. Starting, pausing and rolling out
need the publish permission; `get_account_details_tool` shows the user's
permission and why a tool may be missing.

Tool names below are the Wingify connector's tools. Depending on the app they
may appear with a prefix; match on the name.

## Rule for every status change

Name the campaign (ID and name) and the action, and get a clear yes from the
user before calling. A request to create a campaign is not a request to start
it. If you are unsure of the campaign or its current status, look it up with
`get_campaigns_overview_tool` first; pass `statuses: ["all", "NOT_STARTED"]`
to include drafts.

## The usual path

1. **Preview.** `get_campaign_preview_urls_tool` gives one link per variation.
   The user opens them in a browser. A preview affects only the person who
   opens the link.
2. **QA mode** (optional, before first start). `update_campaign_status` with
   `status: "TESTING"` makes the campaign live only for a QA audience.
   - `qa_audience` is a list of rules; matching any one is enough:
     `{"kind": "query_param", "name": "qa", "value": "1"}`,
     `{"kind": "cookie", "name": "qa", "value": "1"}`,
     `{"kind": "ip", "value": "203.0.113.7"}`. Add `"operator": "contains"`
     for a partial match.
   - Leave `qa_audience` out to keep the campaign's current QA audience or the
     account default.
   - The response lists how a tester gets into the QA audience. Pass those
     instructions to the user word for word.
   - `status: "READY_TO_LIVE"` marks the campaign as checked and ready.
3. **Check it can start.** A campaign needs a primary metric. If it has none,
   attach one with `set_campaign_primary_metric` or create one with
   `create_metric` (`campaign_id`, `is_primary: true`). See the
   wingify-metrics skill.
4. **Start.** `update_campaign_status` with `status: "RUNNING"`.
5. **Confirm.** Report the new status from the response. If the call failed,
   give the reason it returned; do not retry with different values on your own.

## Pause and resume

`status: "PAUSED"` stops showing the campaign to visitors and keeps its data.
`status: "RUNNING"` resumes it. Pausing a test for a while and resuming skews
which visitors it saw; mention this when the user pauses a test they mean to
continue.

## Scheduling

`update_campaign_config` takes:

- `start_time` and `pause_time`: date and time with offset, such as
  `2027-01-10T09:00:00+05:30`. A value with no offset is read as UTC, so ask
  for the user's time zone rather than assume it.
- `run_till`: pause after this many visitors.

## Rolling out a winner

`rollout_campaign_variation_tool` creates a new campaign that shows one
variation to every visitor of the test's pages, and starts it at once.

- Get the variation's ID from `fetch_campaign_report_tool`.
- Before calling, tell the user it goes live for everyone immediately, and
  confirm the campaign and the variation by name.
- The original test keeps running. Ask whether to pause it, and do so with
  `update_campaign_status` if they agree; otherwise the test and the rollout
  both act on the same visitors.
- If the report does not show a clear winner yet, say that before rolling out.
  The decision stays with the user.

## Campaigns on the same pages

Before starting a campaign on a page where another is running, check
`get_mutually_exclusive_groups`. `make_campaigns_mutually_exclusive` puts
campaigns in one group so a visitor enters only one. On running campaigns this
changes who sees what, so confirm first. A campaign already in another group
has to be taken out of it in the Wingify app before it can join a new one.

## Feature flags

Flags are switched with their own tools, per environment. See the
wingify-feature-flags skill.
