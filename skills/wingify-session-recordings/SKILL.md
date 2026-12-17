---
name: wingify-session-recordings
description: Read Wingify session recordings to explain how visitors moved through a site or a campaign variation, where they hesitated or gave up, and what converters did differently. Use when the user asks what visitors did, why they dropped off, how people navigated, to find sessions with a problem, or to look at recordings for a campaign or a variation. Read-only; recordings are a sample, not site-wide counts.
---

# Wingify session recordings

Tool names may appear with a prefix (for example `Wingify:get_recording_data_tool`).
Match on the name.

One tool does this: `get_recording_data_tool`. It never changes anything. It
returns a written story for each session, a link to each recording, and the page
journeys those sessions took (for example "1-home → 2-product → 3-cart").

## Is this the right data?

Recordings answer "what did visitors do, and where did they struggle". They do
not answer "how many": the tool returns a sample of sessions. For a count, a
rate or a trend (page views, visitors, conversion rate), recordings are the wrong
source. For a campaign's conversion numbers use the wingify-campaign-results
skill. For site traffic numbers, Google Analytics may be connected: see the
wingify-third-party-connectors skill.

When the user says "sessions" and it is unclear whether they want counts or
recordings, ask which they mean before calling.

## Pick the scope

| The user asks about | Call with |
|---|---|
| A campaign, all variations | `campaign_id` |
| One variation, or the control | `campaign_id` and `variation_id` |
| The site, a page or an audience | no `campaign_id`; describe it in `segment_description` |

- **Variation numbers.** The control is `0`, Variation 1 is `1`. The tool
  converts them itself; do not add 1. When the user names a variation or the
  control, `variation_id` is required. The campaign report numbers the control
  `1`, so never copy an ID between the two.
- **Goal.** By default sessions are split by the campaign's primary metric. For
  another metric pass `metric_id` as a number ("M2" becomes `2`).
- **Dates.** `start_time` and `end_time` as `YYYY-MM-DD`. Without them the tool
  uses the last 30 days.
- **Audience and filters.** Put who the visitors are, how they arrived, the page,
  or a report filter (number of pages, session length) in `segment_description`
  as one short plain sentence, such as "mobile visitors who landed on the pricing
  page". Keep it to one audience. For a page, give its URL when you have it.
- **Short sessions.** `minimum_recording_duration` (seconds) drops very short
  visits, which rarely show behaviour.

## How many to fetch

Make one call per audience. Use `limit` = the number the user asked for,
otherwise the default 50. That is usually enough to see patterns.

Fetch another page only when the user asked for more sessions than you have, or
the first page is too small to answer. Then repeat the call with every filter
unchanged and `offset` set to the next offset the response states. Do not work
out the offset yourself. A line saying more recordings are available is not by
itself a reason to fetch more.

For a comparison (two variations, mobile against desktop), make one call for
each side with the same dates, goal and limit.

## Reading the result

- Count evidence within the sample: "7 of 40 sessions reopened the size guide".
  Never present those counts as site-wide rates.
- Look for repeated patterns, not single odd sessions: the same hesitation, the
  same loop between two pages, the same form field abandoned.
- Signs of friction: going back and forth between pages, long pauses before a
  step, repeated clicks, errors shown, a form started and left, leaving right
  after a price or shipping cost appears.
- With a campaign, compare converters with non-converters, and each variation
  with the control: which friction did a variation add or remove?
- If the stories mention another campaign, keep the session but say that part
  belongs to a different test.
- Recordings explain the numbers; they do not prove a winner. Pair a finding with
  the report when you talk about results.

## Visitor privacy

Recordings show real people using the user's website. Report patterns across
sessions, not individuals. Do not try to work out who a visitor is, and do not
repeat names, emails, addresses or other personal details that appear in a
recording; describe them generically ("the visitor entered an email").

## Writing it up

- Lead with the two or three patterns that matter most: those blocking the goal
  first, then the most frequent.
- Back each pattern with "N of M sessions" and links to two or three example
  recordings, using the links exactly as the result gives them. Do not invent or
  rebuild links.
- Describe pages and elements as a visitor sees them.
- End with one or two changes worth testing, and the count behind each.
- State the dates, audience and number of sessions you looked at.
- If there are no sessions, say so and offer a longer range or a broader
  audience. Do not invent behaviour.

## Related

- Where clicks land on one page: wingify-heatmaps skill.
- Whether a variation is winning: wingify-campaign-results skill.
- Turning a finding into a test: wingify-ab-testing skill.
