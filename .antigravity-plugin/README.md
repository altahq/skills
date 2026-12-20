# Alta

Run outbound sales campaigns in [Alta](https://www.altahq.com), the AI Revenue Workforce Platform, straight from a conversation in Antigravity.

This plugin pairs the Alta MCP server, which gives the agent your Alta account's tools, with a skill that tells it how to use them: which tools to call, in what order, and where to stop and let you decide.

## Before you start

You need an active Alta account. The plugin acts with your own user's permissions.

## What's inside

| Component | What it does |
| --- | --- |
| Alta MCP server (`mcp_config.json`) | Connects Antigravity to your Alta account at `https://api.altahq.com/mcp`. Tools cover prospect search, audiences, campaigns, email and LinkedIn messages, calls, meetings and tasks. |
| `campaign-creation` skill | Builds a draft outbound campaign end to end: audience, pitch, workflow, sending rep, launch. It pauses three times for your approval: after the audience, after the pitch, and after the workflow. |

## Sign in

1. Install the plugin from this repository, `https://github.com/altahq/skills`, following Antigravity's plugin install instructions.
2. Run `/mcp`, select the Alta server, and choose **Authenticate**.
3. Sign in with your Alta account in the browser window that opens. Alta uses OAuth 2.0 and registers Antigravity automatically, so there is no key or secret to enter.

## Using it

Ask for a campaign in plain words, for example:

- "Create a campaign targeting VPs of Sales at US SaaS companies with 50 to 500 employees."
- "Build an email and LinkedIn campaign for the audience I uploaded yesterday and assign it to Dana."

The campaign stays a draft in Alta until you explicitly ask to launch it, and you can open it in Alta at any point to review it there.

**Launching a campaign sends real outreach.** Alta contacts the campaign's prospects on the channels you chose (email, LinkedIn, calls and others).

## Data and privacy

- The plugin contains only Markdown, JSON and images. It runs no local code, scripts, or hooks, and installs no packages.
- All tool calls go to Alta's MCP server at `https://api.altahq.com/mcp` over HTTPS, authenticated with OAuth 2.0. No credentials are stored in the plugin.
- Data is handled under Alta's [Privacy Policy](https://www.altahq.com/privacy-policy) and [Terms of Service](https://www.altahq.com/terms-of-service).

## Support

Questions or problems: [support.altahq.com](https://support.altahq.com) or support@altahq.com.
