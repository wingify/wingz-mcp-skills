---
name: wingify-feature-flags
description: Create and manage Wingify feature flags (Feature Management and Experimentation) with the Wingify connector. Use when the user wants a feature flag, a gradual or percentage rollout, a kill switch, a server-side or in-app experiment, flag variables or variations, or wants to turn a flag or its rules on or off in an environment, change rollout traffic, or delete a flag or rule. Not for website A/B tests made with page code (wingify-ab-testing).
---

# Wingify feature flags

A feature flag is read by the user's application through the Wingify SDK. The
flag holds variables (the values the code reads) and variations (sets of
values). Rules, set per environment, decide who gets what.

Tool names below are the Wingify connector's tools; all flag tools start with
`fe_`. Depending on the app they may appear with a further prefix.

All tools that create, change, switch or delete need the publish permission.
`get_account_details_tool` shows the user's permission.

## Look before you act

1. `fe_list_projects_and_environments_tool`: environment IDs and names differ
   per account. Never assume which one is production.
2. `fe_list_feature_flags_tool`, then `fe_get_feature_flag_tool` for one flag:
   it returns the IDs of its variables and variations, which later calls need.
3. `fe_list_feature_flag_rules_tool` for the rules of one flag in one
   environment.

## Creating a flag

| The user wants | Tool |
|---|---|
| A flag that works straight away, with a variation and rules, switched on | `fe_create_feature_flag_with_defaults_tool` |
| Only the flag definition, rules later | `fe_create_feature_flag_tool` |

`fe_create_feature_flag_with_defaults_tool` creates the flag, one variation
and the rules, then **enables all of them in the chosen environment**. State
the environment and get a yes before calling. Use a development environment
unless the user names another. If the user did not ask for the flag to be
live, use `fe_create_feature_flag_tool` instead and add rules afterwards, or
say clearly that everything will be switched on.

- `feature_key`: letters, digits and underscores. The code refers to it, so
  agree on it with the user.
- `variables`: each has `variableName`, `dataType` (`boolean`, `string`,
  `int`, `float`, `json`) and a `defaultValue` of that type. A plain on/off
  flag is one `boolean` variable with default `false`.
- `variations`: exactly one variation, with `name`, `key` and `variables` as
  `{"variableId": 1, "value": ...}`. The IDs are positions: 1 is the first
  entry of `variables`, 2 the second. The tool maps them to real IDs.
- With no `feature_rule`, it adds a rollout rule at 100 percent and a testing
  rule split 50/50.
- `goals` take metric names, not IDs: `[{"metricName": "..."}]`. Get valid
  names from `fe_get_fme_metrics_tool`.

## Rules

`fe_create_feature_flag_rules_tool` adds rules to a flag in one environment.
Each rule has `name`, `key`, `type` and `campaignData`.

| `type` | Purpose | `campaignData` |
|---|---|---|
| `FLAG_ROLLOUT` | Turn the feature on for a share of users | `{"percentSplit": 20}` |
| `FLAG_TESTING` | Compare variations | `variations` with at least two entries of `featureVariationId` and `percentSplit`, adding up to 100 |
| `FLAG_PERSONALIZE` | Give one variation to an audience | `variations` with exactly one entry |
| `FLAG_MULTIVARIATE` | Test combinations | `variations` listing every variation ID |

`featureVariationId` values come from `fe_get_feature_flag_tool`.

To change a rule's traffic, call `fe_update_feature_flag_rule_tool` with the
new `campaign_data`, for example `{"percentSplit": 50}` to widen a rollout.
Read the rule first (`fe_get_feature_flag_rule_tool`) and keep its shape.

**Audiences.** These tools set traffic, not who a rule applies to. When the
user wants a rule for an audience ("returning customers", "users on the pro
plan"), create the flag and rule, then tell them the audience condition is
added on the rule in the Wingify app, using attributes their code passes to
the SDK. Do not say the audience was applied.

## Switching on and off

- `fe_toggle_feature_flag_tool` switches the whole flag in one environment.
- `fe_toggle_feature_flag_rules_tool` switches rules. With no `rule_ids` it
  switches **every** rule of that flag in that environment. Pass numeric rule
  IDs (not keys) to limit it. An empty list is rejected.
- To leave only one rule on: disable all, then enable that rule's ID.

These take effect for real users of that environment at once. Before any
switch, say which flag, which environment and which direction, and wait for a
yes. For a production environment, say the word production in that question.

## Changing a flag

`fe_update_feature_flag_tool` sends only the fields you pass; the rest stay.
Read the flag first so that variables and variations carry their existing
IDs. Do not send an empty list unless the aim is to clear that field.

## Deleting

`fe_delete_feature_flag_tool` and `fe_delete_feature_flag_rule_tool` cannot be
undone, and deleting a flag can break its rules in every environment. Confirm
the exact key with the user, and suggest switching the flag off instead when
they only want the feature hidden.

## Generally

- Never guess an ID, key, environment or metric name; look it up.
- One change per call. If the user declines a change, do not try another
  tool to reach the same result; ask what they want instead.
- Report only what the tools confirmed. A tool error goes to the user as it is.
