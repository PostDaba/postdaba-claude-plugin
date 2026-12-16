# PostDaba for Claude

Plan, write and schedule posts for your own social media channels from a conversation with Claude. The plugin adds the PostDaba connector and five workflows that know how to use it.

## What you can ask

| Workflow | Ask, for example |
|---|---|
| `schedule-post` | "Write a LinkedIn post about our new service and schedule it for Tuesday at 9:00, Paris time." |
| `plan-week` | "Plan next week's posts for Instagram and LinkedIn. Save them as drafts." |
| `repurpose-content` | "Turn this article into posts for X, Threads and LinkedIn." |
| `check-calendar` | "What's scheduled this week, and what's missing?" |
| `review-results` | "How did my posts do this month? What should I do more of?" |

Claude saves drafts unless you ask it to schedule or publish. A draft is never published by itself.

## Before you start

1. Create a PostDaba account at https://app.postdaba.com. Every plan works, Free included.
2. Connect at least one social media channel in PostDaba.
3. Install the plugin and connect PostDaba when Claude asks. You sign in on PostDaba's own page. There is no API key to copy.

In Claude Code, run `/mcp`, choose `postdaba` and sign in.

## What it sends, and where

- The plugin itself is text: workflows and the connector's address. It runs no code on your computer and collects nothing.
- When Claude uses PostDaba, it sends the posts, dates, media links and choices you asked for to `app.postdaba.com`, and reads your channels, calendar, media library and analytics from there. Access covers the one workspace you were in when you signed in.
- PostDaba publishes to a social network only through the channels you connected, and only for posts you schedule or publish.
- Remove the access any time in PostDaba: Settings, AI assistants.

Privacy Policy: https://postdaba.com/privacy. Terms of Service: https://postdaba.com/terms.

## Good to know

- The length, media and settings a post needs depend on each network. Claude reads those rules before it writes.
- Each workspace has an hourly limit on what AI assistants can do, set by its plan.
- Deleting a published post removes it from PostDaba only. It stays on the social network.

## Help

Guide: https://postdaba.com/mcp/claude. Support: support@postdaba.com.

PostDaba is a product of BEQODIA LTD (company number 15908740, England and Wales). The files in this repository are under the MIT license. The PostDaba name and logo are not. Claude is a trademark of Anthropic. PostDaba is not affiliated with or endorsed by Anthropic.
