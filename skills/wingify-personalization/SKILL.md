---
name: wingify-personalization
description: Create and manage Wingify personalization campaigns with the Wingify connector. Use when the user wants to show different content to different audiences - a banner for returning visitors, an offer for one country, a message for visitors who came from an ad, a popup on exit - or wants to add, change, reorder, pause or remove targets (audiences) and experiences in a personalization campaign, change its holdback or traffic split, or read its report. Not for A/B tests that compare variations for everyone (wingify-ab-testing).
---

# Wingify personalization campaigns

A personalization campaign shows a chosen experience to a chosen audience. It
does not look for a winner among variations; it measures each experience
against visitors who were held back.

Tool names below are the Wingify connector's tools. Depending on the app they
may appear with a prefix; match on the name.

## The parts

- **Experience**: a version of the page, made by code that runs on it. A
  campaign holds a list of experiences.
- **Target**: an audience, plus where and when it applies. Each target shows
  one or more of the campaign's experiences.
- **Holdback**: the share of a target's visitors who see the unchanged page.
  It is the baseline in the report. Holdback 0 means no baseline, so the
  report cannot show a lift for that target. Suggest 5 to 10 percent when the
  user wants to measure impact, and say why.
- Experience ID 1 is always the Holdback. Never pass 1 as an experience to
  edit, assign or remove.

## Steps to create a campaign

1. If you have not yet in this conversation, call `get_account_details_tool`
   to confirm the account has Personalization and the user has design
   permission.
2. Turn the request into a table before calling anything: one row per target
   with audience, experience(s), holdback, and pages if they differ from the
   campaign's. Show it to the user when the request left real choices open.
3. Pick the metric: `get_data360_entities`, match by name, use `id`. Create
   one if nothing fits (wingify-metrics skill).
4. Write each experience's code (wingify-variation-code skill). If you can
   drive a browser, open the page first to match its design.
5. Call `create_personalization_campaign` with everything in one call:

   ```json
   {
     "campaign_name": "Homepage offers by audience",
     "url": "https://example.com/",
     "experiences": [
       {"name": "Returning visitor banner", "code": "<script>...</script>"},
       {"name": "US free shipping bar", "code": "<style>...</style><script>...</script>"}
     ],
     "targets": [
       {"name": "Returning visitors", "experience_names": ["Returning visitor banner"],
        "visitor_type": "ret", "holdback_percent": 10},
       {"name": "US visitors", "experience_names": ["US free shipping bar"],
        "countries": ["US"], "holdback_percent": 10}
     ],
     "metrics": [{"id": 123, "isPrimary": true}]
   }
   ```

   `experience_names` must match names in `experiences` exactly. Leave it out
   and the target shows all experiences, split evenly.
6. If a visitor can match more than one target, set the order (see below).
7. Share the campaign link and the list of targets and experiences from the
   response. The campaign is created not started. Starting it needs a primary
   metric and is covered in the wingify-campaign-launch skill.

## Describing a target's audience

Use one of these two for the base audience, not both:

- Filters: `traffic_sources` (`dir`, `ref`, `eml`, `soc`, `org`, `pst`),
  `device_types` (`desktop`, `mobile`, `tablet`), `countries` (two-letter
  codes), `visitor_type` (`all`, `new`, `ret`). No filters means everyone.
- `segment_description`: the audience in plain words, such as "US visitors on
  Android" or a saved segment by name (find names with
  `get_saved_segments_tool`).

`conditions` add rules on top; all of them must hold. When you use conditions,
the base audience must not contain "or".

| Need | Condition |
|---|---|
| Visited a page, clicked something or submitted a form | `{"kind": "behavior", "event": "click", "selector": ".add-to-cart"}` |
| Did not do it | add `"performed": false` |
| Did it several times | add `"at_least_times": 3` |
| Did it on an earlier visit | add `"in_last_days": 30` (1 to 90; the account must have historical targeting). Without it only the current session counts |
| A value in the page's JavaScript | `{"kind": "js_variable", "name": "plan", "operator": "equals", "value": "pro"}` |
| A cookie or a URL query parameter | `kind` `cookie` or `query_param`, with `name`, `operator`, `value` |

Operators: `equals`, `not_equals`, `contains`, `not_contains`, `is_set`,
`is_not_set`. A behavior condition does not say where the action happened; use
a selector that exists only on those pages.

## Where, when and how often

Each is optional per target:

- Pages: `page_group_id` (from `list_page_groups`) and/or `urls` (wildcards
  allowed). Default is the campaign's pages.
- `trigger`: `{"on": "page_view"}` (default), `{"on": "time_on_page",
  "seconds": 20}`, `{"on": "click", "selector": "#help"}`,
  `{"on": "exit_intent"}`.
- `display_frequency`: `{"every": "always"}` (default), `once_per_visitor`,
  `once_per_session`, `once_per_day`, or `{"every": "interval", "interval": 2,
  "unit": "weeks"}` (units: `days`, `weeks`, `sessions`).

Popups and one-off messages usually need a trigger and a frequency. If the
user did not give them, propose sensible ones and say what you chose.

## Overlapping targets

When a visitor matches several targets and no order is set, Wingify picks one
of them at random. That is rarely what the user means.

- Call `set_personalization_target_order` with every target ID, most specific
  first.
- For "everyone else", add a target with no audience and put it last.
- A target added later goes to the end of the order. Re-order if it should win
  over a catch-all.

## Changing a campaign

Get current IDs first with `get_personalization_report`: it lists targets and
experiences with their IDs.

| Change | Tool | Watch for |
|---|---|---|
| Add an experience | `add_personalization_experience` | With `target_ids`, the new experience takes `percent` of each target; the others keep their relative shares |
| Rename an experience or replace its code | `update_personalization_experience` | `code` replaces everything. Read the current code with `get_campaign_variation_code_tool` first |
| Add a target, or change one | `upsert_personalization_target` | With `target_id` it updates. Giving any audience field replaces the whole audience, so send all of it. Pages, trigger and frequency change only when given |
| Uneven split, or a new holdback | `set_personalization_target_split` | List every enabled experience. Splits plus holdback add up to 100 |
| Turn a target off or on | `upsert_personalization_target` with `is_enabled` | |
| Remove a target, or an experience from a target | `remove_from_personalization_campaign` | See below |
| Activation, cross-domain, heatmaps, GA4 audiences | `update_personalization_settings` | `manual_activation` true is for single-page apps that call Wingify's activation code themselves |

**Running campaigns.** Most of these tools work on a running campaign and the
change is live at once. Before changing code, a split or an audience on a
running campaign, tell the user it takes effect immediately and wait for a yes.
If the account uses approvals, an edit withdraws the campaign's approval.

**Removing.** Confirm first. Before the campaign has started, removal deletes.
After it has started, Wingify keeps the data and disables instead; the
response says which happened. A disabled experience comes back through
`set_personalization_target_split`, a disabled target through
`upsert_personalization_target` with `is_enabled: true`. Once a campaign has
started, an experience cannot be dropped from a target by leaving it out of
`experience_ids` or `splits`.

## Reading the report

`get_personalization_report` gives one table per target: each experience's
visitors, conversions and conversion rate next to the target's holdback.
`goal_id` picks another metric; dates are `YYYY-MM-DD`.

- Compare an experience only with the holdback of the same target. Audiences
  differ, so numbers across targets are not comparable.
- With no holdback, or few visitors in it, say that the lift cannot be judged
  yet instead of quoting a number.
