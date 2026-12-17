---
name: wingify-metrics
description: Choose, create and attach the metrics (conversion goals) a Wingify campaign is judged on, using the Wingify connector. Use when a campaign needs a goal, the user names something to track (clicks on a button, visits to a thank-you page, form submissions, a banner being seen, a purchase or signup done in app code), a campaign cannot start because it has no primary metric, or the user wants to change the primary metric or add a guardrail.
---

# Metrics for Wingify campaigns

A metric says what counts as a conversion. Every A/B test, split URL test and
personalization campaign needs exactly one primary metric before it can start.

Tool names below are the Wingify connector's tools. Depending on the app they
may appear with a prefix; match on the name.

## Reuse first

Call `get_data360_entities` (leave `campaign_type` out) and look for a metric
whose name matches the user's goal. Use its `id` in campaign tools.

- Never invent or reuse an ID from memory. IDs differ per account.
- If two metrics could fit, show both names and ask.
- Metric names are unique in an account, so a duplicate create fails. Reuse
  the one that exists.

## Create one when nothing fits: create_metric

Pick the `event` from what the user wants to count:

| The user wants to count | `event` | Also needed |
|---|---|---|
| Reaching a page (thank-you, order confirmation) | `page_visit` | `url` with `url_match`, or `page_group_id` |
| Clicking a button or link | `click` | `selector`; `target_url` to count only links going somewhere |
| Submitting a form | `form_submit` | `selector` of the form when the page has several |
| Seeing something (a banner shown, a section scrolled into view) | `element_viewed` | `selector` |

- `url_match`: `contains` suits most cases. `equals` and `starts_with` need the
  full `https://` URL. `wildcard` and `regex` are there for patterns.
- `text` with `text_match` narrows a click or view to an element showing a
  given label, for one button that shows different words. `contains` is safer
  than `equals` when the element has an icon or extra spaces.
- `count_every_time: true` counts every occurrence. Default is once per visitor.
- Add `url` (with `url_match`) when the same selector also exists on pages
  outside the campaign, so clicks there are not counted.
- These events are tracked in every variation and in the control with no code
  on the site. Do not write tracking JavaScript into a variation for them.
- Pass `campaign_id` to attach the new metric to a campaign in the same call.
  Add `is_primary: true` only when the user calls it the main goal or the
  campaign has no primary metric yet.
- Name it so the user will recognise it in the report, for example
  "Hero CTA clicks: Start free trial".
- `element_viewed` is not in every plan. If `create_metric` refuses it, say
  the plan does not include it and offer the closest alternative, usually a
  click or a visit to the next page.

The selector must exist on the page in every variation, the control included.
If a variation renames or replaces the element, choose a selector that matches
both versions. A class or `id` that variation code adds does not exist in the
control, so a metric on it counts nothing there. Use one only when the user
wants a variation-only number (such as "clicks on the new banner") and say
that it cannot be compared with the control.

For a change aimed at one device, do not restrict the metric by screen size.
Restrict the campaign's audience to that device, or read the report by device.

After creating metrics, list each one with its ID and what it counts. Say that
conversions are counted only once the campaign is running; preview visits
usually do not appear in the report.

## Actions the page cannot see: create_custom_event

Use it for something no page event shows: a lead form sent in the background,
a purchase confirmed in app code, a step inside a widget.

1. `create_custom_event` with a `name` and any `properties` (each has a name
   and `data_type` `string`, `number` or `boolean`).
2. The response contains a code snippet. Show it to the user exactly as
   returned. Their developer puts it where the action happens and replaces the
   `<..._value>` placeholders.
3. The event counts nothing until that snippet is live on the site. Say so.
4. The snippet belongs in the site's own code (or a tag manager), where it
   runs for every visitor. Never put it in variation code: the control would
   never send it, so the comparison would be meaningless.

If an event with that name exists, nothing new is created and its snippet is
returned.

## Primary, secondary and guardrail

- **Primary**: the one metric the campaign is decided on. Change it with
  `set_campaign_primary_metric`; the old primary stays as a secondary metric.
  The same tool adds an existing metric to a campaign.
- **Secondary**: any other metric on the campaign. Add a few that explain the
  primary (clicks on the way to a purchase), not a long list.
- **Guardrail**: a metric that must not get worse, such as refunds or
  unsubscribes. Set `"isGuardrail": true` only when the user asks for one.

Choose a primary metric the change can plausibly move and that happens often
enough to measure. A rare final step (purchases on a low-traffic page) may
need months; if so, say it and check the numbers with
`calculate_sample_size_tool` (wingify-campaign-results skill).
