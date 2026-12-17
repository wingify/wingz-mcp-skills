---
name: wingify-heatmaps
description: Read Wingify click heatmaps for a page or for the variations of a campaign, and turn them into findings about what visitors click, ignore or struggle with (dead, rage and error clicks). Use when the user asks what people click on a page, whether a CTA gets attention, where visitors get stuck, or how clicking differs between the control and a variation. Read-only.
---

# Wingify heatmaps

Tool names may appear with a prefix (for example `Wingify:get_heatmap_clicks_tool`).
Match on the name.

One tool does this: `get_heatmap_clicks_tool`. It never changes anything.

## Pick the mode

| The user asks about | Call with |
|---|---|
| A page, no campaign | `url`, `start_time`, `end_time` (no `campaign_id`) |
| Every variation of a campaign | `campaign_id` only |
| One variation, or the control | `campaign_id` and `variation_id` |

**A page.** Pass both dates as `YYYY-MM-DD`. The call fails with `url` alone.
When the user gives no range, use the last 30 days ending today, and say so.
This mode also returns screenshots with the clicks drawn on them.

**A campaign.** Do not pass `url`: the tool reads the page from the campaign.
Pass dates only when the user gives a range. Never use the page mode to look at
a campaign's variation, because the page mode does not know which variation a
visitor saw.

**Variation numbers.** In this tool the control is `0`, Variation 1 is `1` and
Variation N is `N`. The tool converts them itself; do not add 1. The campaign
report, `update_campaign_config` and `rollout_campaign_variation_tool` number
the control `1` instead, so never copy an ID between this tool and those.

When you do not know the campaign ID or the page URL, find it with
`get_campaigns_overview_tool`, or ask the user for the URL. Do not guess one.

## Audience

To look at one audience (mobile visitors, a country, a browser, a saved
segment), describe it in `segment_description` in one plain sentence, such as
"mobile visitors from the US". Describe who the visitors are, not what they did
later in the visit. For a comparison (mobile against desktop), make one call per
audience with the same dates.

## Reading the result

The result is a table of page elements with their share of clicks, and the share
of those clicks that were dead, rage or error clicks. In the page mode it also
has screenshots.

- **Dead click**: a click on something that does nothing. Many dead clicks on an
  image, a heading or a price usually mean visitors expect it to be a link or a
  button.
- **Rage click**: several fast clicks in the same place. A sign of frustration:
  something is slow, broken or looks clickable but is not.
- **Error click**: a click followed by a page error. Often a real bug; pass it to
  the site's developers.
- **Click share** is the element's share of all clicks recorded on the page. It
  is not the share of visitors who clicked it. Do not present it as a click rate
  or a conversion rate. When the user asks what percent of visitors clicked
  something, quote a per-visitor rate only if the result gives one; otherwise say
  this result does not have it.
- Low clicks on the main call to action, with heavy clicks on navigation or
  secondary links, suggests visitors are looking around rather than acting.
- A heatmap shows where clicks went, not why. Treat each finding as something to
  test or to check in recordings, not as proof.

For a campaign with all variations, the result is split into visitors who
converted and who did not. The useful findings are the differences: what
converters clicked that others did not, and what one variation's visitors
clicked or ignored compared with the control.

## Writing it up

- Name elements as a visitor sees them ("the Add to cart button", "the hero
  image"), not by the selector in the result.
- Give each finding the evidence in a sentence, with the number woven in:
  "Visitors kept clicking the product photo, and most of those clicks did
  nothing."
- Order findings by how close they are to the goal of the page, then by size.
- End with one or two changes worth testing. For a test, use the
  wingify-ab-testing skill.
- State the date range and audience you used.
- If the result is empty, say so, and offer a longer date range. Do not invent
  findings.

## Related

- What individual visitors did, step by step: wingify-session-recordings skill.
- Whether a variation is winning: wingify-campaign-results skill.
