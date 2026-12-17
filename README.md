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
| `wingify-campaign-results` | Reports, significance, sample size, heatmaps and session recordings |
| `wingify-feature-flags` | Feature flags, rules, environments and rollouts |

## Requirements

- A Wingify account.
- The Wingify connector (MCP server at `https://mcp.wingify.ai/mcp`),
  connected with your Wingify login. What the assistant can do depends on
  your role in Wingify: browsing needs Browse, creating campaigns needs Design,
  starting or pausing them needs Publish.

## Layout

```
.claude-plugin/plugin.json   plugin manifest
.mcp.json                    points at the Wingify MCP server
skills/<name>/SKILL.md       one folder per skill
```

Each `SKILL.md` follows the open Agent Skills format, so the same folder works
with Claude and ChatGPT.

## Safety

The skills tell the assistant to create campaigns as drafts, and to ask you
before it starts, pauses, rolls out, deletes or changes anything that visitors
see. Nothing in this repository runs code on your site or holds credentials.
