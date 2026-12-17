# Wingify skills for Claude and ChatGPT

Skills that help AI assistants use the Wingify connector well. The connector
gives the assistant tools to work with your Wingify account; these skills give
it the working method: which tool to call, in what order, what to check first
and what to confirm with you before anything changes on your site.

## Skills

| Skill | What it covers |
|---|---|
| `wingify-ab-testing` | Create and edit A/B tests and split URL tests |
| `wingify-personalization` | Create and manage personalization campaigns: experiences, targets (audiences), holdback, priority order |
| `wingify-variation-code` | Write variation and experience code that works on late-loading pages and single-page apps |
| `wingify-metrics` | Choose, create and attach metrics; custom events; primary and guardrail metrics |
| `wingify-campaign-launch` | Preview, QA mode, start, pause, schedule, roll out a winner |
| `wingify-campaign-results` | Reports, significance, sample size |
| `wingify-heatmaps` | Click heatmaps for a page or a campaign's variations: dead, rage and error clicks |
| `wingify-session-recordings` | Session recordings: journeys, drop-offs, friction, converters against non-converters |
| `wingify-third-party-connectors` | Tools you connected in Wingify, above all Google Analytics 4 reports, funnels and realtime |
| `wingify-feature-flags` | Feature flags, rules, environments and rollouts |

## Requirements

- A Wingify account.
- The Wingify connector (MCP server at `https://mcp.wingify.ai/mcp`),
  connected with your Wingify login. What the assistant can do depends on
  your role in Wingify: browsing needs Browse, creating campaigns needs Design,
  starting or pausing them needs Publish.
- For third-party connectors such as Google Analytics: the Wingz Advanced plan,
  "Connectors in MCP" switched on by an admin in Settings → Wingz, and the
  connector connected in Wingify.

## Layout

```
.claude-plugin/plugin.json   plugin manifest
.mcp.json                    points at the Wingify MCP server
skills/<name>/SKILL.md       one folder per skill
```

Each `SKILL.md` follows the open Agent Skills format, so the same folder works
with Claude and ChatGPT.

## Session recordings, heatmaps and visitor privacy

The heatmap and session recording skills only read data that Wingify has
already collected on your own website. The plugin does not start a recording,
change what is recorded, or record anyone; recording happens only where a
Wingify account owner has added Wingify to their site and turned recordings on.

Visitors to that site must be told. As the site owner you are responsible for
telling visitors, in your privacy policy and cookie or consent banner, that
their visits may be recorded and analysed, and for getting consent where the
law requires it. Wingify can run only after a visitor consents:
[Cookie consent and Wingify](https://help.wingify.com/hc/en-us/articles/58793866121881-Cookie-Consent-and-Wingify-s-Adherence).

Wingify anonymizes every key press by default, and you can hide all page text,
mask fields or exclude whole pages from recordings:
[Secure your visitors' data in session recordings](https://help.wingify.com/hc/en-us/articles/58760372362649-Secure-Your-Visitors-Data-in-Wingify-Session-Recordings).

The skills tell the assistant to report patterns across many sessions, not to
work out who a visitor is, and not to repeat personal details that appear in a
recording.

## Safety

The skills tell the assistant to create campaigns as drafts, and to ask you
before it starts, pauses, rolls out, deletes or changes anything that visitors
see. Nothing in this repository runs code on your site or holds credentials.

## License

Apache License 2.0. See [LICENSE](LICENSE). The license does not grant use of
the Wingify name or trademarks.
