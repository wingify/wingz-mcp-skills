---
name: wingify-ab-testing
description: Create and edit Wingify A/B tests and split URL tests with the Wingify connector. Use when the user wants to set up, build, draft or change an experiment or test on their website - a new A/B test, a split or redirect test between page URLs, more variations, different pages, a different audience, traffic split or schedule - even if they only describe the change ("test a green buy button on the pricing page"). Not for personalization campaigns (wingify-personalization) or feature flags (wingify-feature-flags).
---

# Wingify A/B and split URL tests

An A/B test changes one page with code and compares it with the unchanged page
(the control). A split URL test sends visitors to different page URLs. Both are
created as drafts: nothing is shown to visitors until the campaign is started.

Tool names below are the Wingify connector's tools. Depending on the app they
may appear with a prefix; match on the name.

## Which tool

| The user wants | Tool |
|---|---|
| Change elements on a page (text, colour, layout, hide or add something) | `create_ab_campaign` |
| Compare whole pages that already exist at different URLs | `create_split_url_campaign` |
| A different experience per audience, no comparison between variations | See the wingify-personalization skill |
| Change a test that already exists | `update_campaign_config` |
| A copy of an existing test | `clone_wingify_campaign_tool` |

## Steps to create a test

1. **Know the account.** If you have not yet in this conversation, call
   `get_account_details_tool`. It shows which products the account has, the
   user's permission (browse, design or publish) and whether the Wingify
   SmartCode is installed on the site. Creating needs design permission; starting
   needs publish. If a tool is missing, the permission section says why.
2. **Settle what is tested.** You need the page URL, what changes in each
   variation and what counts as success. Ask only for what is missing. A test
   with no clear success measure cannot be started later.
3. **Find the metric.** Call `get_data360_entities` (no `campaign_type`) and
   match the user's goal to an existing metric by name. Use its `id`. Never
   guess a metric ID. If nothing fits, create one: see the wingify-metrics
   skill.
4. **Write the variation code.** Follow the wingify-variation-code skill. One
   code string per variation, never one for the control. If you can drive a
   browser, open the page first to learn its fonts, colours, buttons and real
   elements, so the variation matches the site's design (see "Open the page
   first if you have a browser" in that skill).
5. **Create the campaign** (details below).
6. **Show the result.** Give the campaign link from the response, then get a
   preview link per variation with `get_campaign_preview_urls_tool` and ask the
   user to open them in a browser. Previews only render in a real browser; if
   you have one, check each preview yourself first.
7. **Launch only when asked.** QA mode, start, pause and schedule are in the
   wingify-campaign-launch skill. Do not start a test the user has not asked
   to start.

## create_ab_campaign

Minimum: `campaign_name` and `url`. Everything else has a default.

- `url` is the page under test. It is also the page the visual editor opens.
  Use `urls_to_include` for more than one page or a wildcard
  (`https://example.com/products/*`), and keep `editor_url` as one real page.
- `variation_codes`: one string per variation, control excluded. Two strings
  give control plus two variations. Leave it out to get one empty variation the
  user can build in the visual editor.
- `metrics`: `[{"id": 123, "isPrimary": true}, {"id": 456, "isPrimary": false}]`.
  Exactly one metric is primary. Add `"isGuardrail": true` only when the user
  asks for a guardrail (a metric that must not get worse).
- `variation_splits`: percent per variation, control first, adding up to 100.
  Default is an equal split.
- `percent_traffic`: share of the page's visitors who enter the test. Default 100.

## create_split_url_campaign

- `control_url` is the current page, `variation_urls` the pages to compare with
  it. These are pages that already exist; the tool does not build them.
- `metrics` is required here, with exactly one primary. Do step 3 first.
- Audience, `variation_splits` and `percent_traffic` work as in A/B tests.

## Audience

Two ways to say who the test runs for. Use one, not both, in a single call.

- Simple filters: `traffic_sources` (`dir`, `ref`, `eml`, `soc`, `org`, `pst`),
  `device_types` (`desktop`, `mobile`, `tablet`), `countries` (two-letter codes
  such as `US`), `visitor_type` (`all`, `new`, `ret`).
- `segment_description`: the audience in plain words, for anything else:
  "logged-in subscribers on mobile", "visitors from the US or Canada". To use a
  saved segment, look it up with `get_saved_segments_tool` and name it:
  `"saved segment US Desktop Visitors"`. Only segments of type "pre" can target
  a campaign.

If the call fails because the account's plan does not include a condition, tell
the user which condition; nothing was created.

## Changing an existing test: update_campaign_config

Change only what the user asked for. Do not touch the control, remove a
variation, or change audience, traffic or status unless requested.

Read before you write. Call `fetch_campaign_report_tool` for the campaign's
variation IDs and goal IDs, and `get_campaign_variation_code_tool` when you
will change code.

These parts are replaced as a whole. Send everything that should remain:

- `variations` is the full list. A variation whose `id` is missing is deleted.
  Always include `{"id": 1}` (the control). To change the code of variation 2
  only: `[{"id": 1}, {"id": 2, "changes": "<script>...</script>"}]` plus every
  other variation you keep, as `{"id": n}`.
- `changes` replaces all of that variation's code, including changes the user
  made in the visual editor. Start from the code you read, not from scratch.
- Audience: passing `segment_description` or any one filter replaces the whole
  audience. Pass `segment_description: "all visitors"` to clear it. Pass none
  of them to keep it.
- `urls_to_include` replaces the page list of an A/B test. `control_url` is
  for split URL tests only.

Other fields: `variation_splits` (every variation with its `percentSplit`,
control included, adding up to 100), `percent_traffic`, `campaign_name`,
`goals`, and scheduling (`start_time`, `pause_time`, `run_till`).

**Running tests.** Editing a running test is refused unless
`ignore_live_campaign_check` is true. Changing a test mid-run mixes visitors
who saw different versions and weakens the result. Tell the user this and set
the flag only after they say to go ahead.

## Tests that overlap

Two tests that change the same page or element can distort each other. Check
with `get_mutually_exclusive_groups`. With the user's agreement, put them in
one group with `make_campaigns_mutually_exclusive` so a visitor enters only
one of them.

## Before you report back

- The response of the create call contains the campaign link. Share it as is.
- Say plainly that the campaign is a draft and not yet live.
- List what you set: pages, variations, metrics, audience, split.
- If you left the metric out, say that a primary metric is needed before start.
