# GoHighLevel MCP Server

[![sprites-ai/gohighlevel-mcp-server MCP server](https://glama.ai/mcp/servers/sprites-ai/gohighlevel-mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/sprites-ai/gohighlevel-mcp-server)

The Sprites MCP server connects a GoHighLevel sub-account to Claude, ChatGPT and any MCP client, beside Meta and Google Ads. Sprites reads contacts, opportunities by pipeline and calendar appointments, so a lead ad is judged on the appointments and won deals it produced, not on the lead alone. Sprites only reads GoHighLevel and changes nothing in it.

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![MCP: remote](https://img.shields.io/badge/MCP-remote-6E56CF) ![Transport: streamable HTTP](https://img.shields.io/badge/transport-streamable%20HTTP-informational) ![Auth: OAuth](https://img.shields.io/badge/auth-OAuth-success) ![Hosted by Sprites](https://img.shields.io/badge/hosted%20by-Sprites-111111)

**Server URL:** `https://mcp.sprites.ai/mcp` · streamable HTTP · OAuth sign-in · 6 read tools · 14 write tools · every write approved by you

> The server is hosted by [Sprites](https://www.sprites.ai) at `https://mcp.sprites.ai/mcp`. This repository holds
> its documentation, client configs, MCP Registry metadata and a small local launcher (`bin/server.js`) for
> clients that only run local stdio servers.

## What's new

| Date | Change |
|---|---|
| 2026-12-04 | Local stdio launcher (`npx -y github:sprites-ai/gohighlevel-mcp-server`) and a Claude Desktop bundle (`.mcpb`) in Releases |
| 2026-11-27 | Initial public release of connector docs and configs |

## Works with

- **Claude**: claude.ai and Claude Desktop, custom connector (renders approval cards)
- **Claude Code**: `claude mcp add`
- **ChatGPT**: developer mode app (Plus, Pro, Business, Enterprise, Edu) (renders approval cards)
- **Codex**: `codex mcp add` or `config.toml`
- **Cursor**: `mcp.json`
- **Gemini CLI**: `settings.json`
- **GitHub Copilot (VS Code)**: `.vscode/mcp.json`, agent mode
- **Google Antigravity**: `mcp_config.json`
- **Windsurf**: `mcp_config.json`
- **Lovable**: Connectors, Custom MCP
- **Grok**: grok.com/connectors, Custom
- **Cline**: Remote Servers, Streamable HTTP
- **Devin**: Customize, MCPs
- **Replit Agent**: Integrations, MCP Servers

Any other client that speaks remote MCP over streamable HTTP with OAuth should work with the same URL.

## Quick start

1. **Connect GoHighLevel in Sprites.** Sign up at [sprites.ai](https://www.sprites.ai) and connect GoHighLevel and your ad accounts once in the Sprites integrations menu. Start a trial from the Sprites site.
2. **Add the server to your client** with the URL `https://mcp.sprites.ai/mcp` (one endpoint for every client and every channel).
3. **Sign in.** Your client opens the Sprites consent screen. Sign in with the account your channels are connected to and approve.
4. **Ask.** Try: "With Sprites, set a goal of 60 booked GoHighLevel appointments this month and track it against our Meta spend."

## Run it as a local server (stdio)

Most clients take the server URL directly (see Setup by client below). For a client that only launches
local servers, run the launcher in this repository. It needs Node.js 18 or newer, bridges stdio to
`https://mcp.sprites.ai/mcp`, and opens the Sprites sign-in in your browser the first time.

```bash
npx -y github:sprites-ai/gohighlevel-mcp-server
```

As a client config (Claude Desktop `claude_desktop_config.json`, Cursor `mcp.json`, Windsurf and others):

```json
{
  "mcpServers": {
    "sprites": {
      "command": "npx",
      "args": ["-y", "github:sprites-ai/gohighlevel-mcp-server"]
    }
  }
}
```

**Claude Desktop bundle.** Download `gohighlevel-mcp-server-1.1.0.mcpb` from the
[latest release](https://github.com/sprites-ai/gohighlevel-mcp-server/releases/latest) and double-click it to install.

## Try it on Glama

The [Glama listing](https://glama.ai/mcp/servers/sprites-ai/gohighlevel-mcp-server) shows every tool the server exposes and its quality score.

## Setup by client

### Gemini CLI extension

```bash
gemini extensions install https://github.com/sprites-ai/gohighlevel-mcp-server
```

Installs the hosted server from this repository's `gemini-extension.json`. Run `/mcp auth sprites` inside Gemini CLI to sign in.


### Claude (claude.ai and Claude Desktop)

Works on Free (one custom connector), Pro, Max, Team and Enterprise.

1. Settings, then Customize, then Connectors. On Team and Enterprise an Owner adds it once under Organization settings, Connectors.
2. Click **+**, then **Add custom connector**. Name it `Sprites` and paste `https://mcp.sprites.ai/mcp`. Leave Advanced settings empty.
3. Click **Connect**, sign in to Sprites and approve.

Claude draws the Sprites approval card in the chat, so you can edit a budget or a headline in place and approve it.

### Claude Code

```bash
claude mcp add --transport http sprites https://mcp.sprites.ai/mcp
```

Then type `/mcp` inside Claude Code to finish the browser sign-in.

### ChatGPT

Plus, Pro, Business, Enterprise and Edu, on the web app. Not available on Free.

1. Settings, Security and login: turn on **Developer mode**. On Business and Enterprise an admin has to allow it first.
2. Settings, **Plugins** (formerly Connectors), then **+** to create an app.
3. Name `Sprites`, MCP server URL `https://mcp.sprites.ai/mcp`, Authentication **OAuth**. Tick the trust box and click Create.
4. Connect the app and sign in to Sprites.

### Cursor

`~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one repo):

```json
{
  "mcpServers": {
    "sprites": {
      "url": "https://mcp.sprites.ai/mcp"
    }
  }
}
```

Cursor discovers the Sprites authorization server from the endpoint and opens a browser to sign in.

### Codex

```bash
codex mcp add sprites --url https://mcp.sprites.ai/mcp
codex mcp login sprites
```

Or by hand in `~/.codex/config.toml`:

```toml
[mcp_servers.sprites]
url = "https://mcp.sprites.ai/mcp"
auth = "oauth"
```

### VS Code and GitHub Copilot

`.vscode/mcp.json`. The top-level key is `servers`, not `mcpServers`, and a remote server needs `"type": "http"`:

```json
{
  "servers": {
    "sprites": {
      "type": "http",
      "url": "https://mcp.sprites.ai/mcp"
    }
  }
}
```

Run **Auth** above the entry, sign in, then switch Copilot Chat to **Agent** mode. Ask mode does not call MCP tools.

### Gemini CLI

`~/.gemini/settings.json`. Use `httpUrl`; a `url` entry is treated as SSE:

```json
{
  "mcpServers": {
    "sprites": {
      "httpUrl": "https://mcp.sprites.ai/mcp"
    }
  }
}
```

Restart the CLI; the first call opens the sign-in. Check with `gemini mcp list`.

### Other clients

| Client | How |
|---|---|
| Windsurf | `~/.codeium/windsurf/mcp_config.json` with `"serverUrl": "https://mcp.sprites.ai/mcp"` |
| Google Antigravity | `~/.gemini/config/mcp_config.json` with `"serverUrl": "https://mcp.sprites.ai/mcp"` (`url` and `httpUrl` are skipped) |
| Cline | Remote Servers tab, transport Streamable HTTP; in the file, `"type": "streamableHttp"` |
| Lovable | Connectors, Custom MCP, paste the URL |
| Grok | grok.com/connectors, New Connector, Custom (paid tiers) |
| Devin | Customize, MCPs, Add custom MCP, transport HTTP, authentication OAuth |
| Replit Agent | Integrations, MCP Servers, Add MCP server, Test & Save |

Copy-ready files for each are in [`configs/`](configs/).

## What it can read

- Contacts added each day, read as leads
- Opportunities by pipeline: created, won and lost, with value and win rate
- Calendar appointments by the day they were booked, cancelled ones excluded
- Opportunities entering the stages you name, for teams that book outside GoHighLevel
- The sub-account’s timezone, so days are bucketed the way you read them

## What it can change (with your approval)

- None in GoHighLevel: the connection is read-only
- Ad-account changes it proposes arrive as approval cards first

Every change arrives as an approval with the before and after. In Claude and ChatGPT it is a card you can edit
in place. In clients without cards, Sprites returns the change written out with a gate id, and applies it only
after you confirm (`approve_change`). Nothing is applied by the model on its own.

## Permissions

- **Private Integration Token.** A token made in a sub-account under Settings → Private Integrations, with the scopes you tick.
- **Location ID.** The sub-account the token belongs to; a token only works for its own location.
- **Read scopes.** Locations, contacts, opportunities, calendars and calendar events, read only.
- **What Sprites asks for.** A sub-account Private Integration Token with read scopes for locations, contacts, opportunities, calendars and calendar events, and its Location ID. Nothing is written to GoHighLevel.
- **What you skip.** The token is held by Sprites, not pasted into your AI client’s config.
- **Your AI client never holds a platform credential.** It holds a Sprites OAuth token bound to `https://mcp.sprites.ai/mcp`.

## Tools

The server exposes 20 tools to the model: 6 read tools and 14 write tools. Write tools that touch an ad account or a site only propose; nothing reaches either until you approve it. The tools that do the GoHighLevel work:

| Tool | What it does on GoHighLevel |
|---|---|
| `run_task` | A goal set on GoHighLevel leads, booked appointments or won value, tracked beside ad spend. |
| `schedule_task` | A recurring check of that goal against what the ad accounts spent. |
| `optimize` | Budget and campaign changes in the ad accounts, each an approval card. |

CRM numbers are read inside Sprites beside your ad accounts; name the ad channel, or `all`, when you ask.

Every task tool takes the same input: `goal` (the request written to stand on its own: Sprites sees only this
string, not the chat), `title` (a short label), `channel`, and `today` (the user's local date, so "last 30 days"
resolves correctly). Long tasks return a run id; `task_status` collects the result and `cancel_task` stops it.

<details>
<summary>Full tool list (20 tools, plus <code>approve_change</code> on clients without cards)</summary>

| Tool | Type | What it does |
|---|---|---|
| `analyze` | read | Performance, reports, spend, revenue and Shopify sales questions, period comparisons, diagnosing a drop. Reads only. |
| `research` | read | Competitors and their ads, keyword research (paid or SEO), market and audience research, AI visibility. |
| `optimize` | write | Audits, wasted spend, scaling winners, moving budget. Reads, reports, and queues the recommended changes as approval cards. |
| `create_creative` | write | Ad copy, headlines and descriptions, and written concepts for image or video ads. Writes creative; does not generate images, video or audio. |
| `launch` | write | New campaigns, ad sets or ad groups, audiences, retargeting, duplicating a campaign, A/B tests, proposed as approval cards. |
| `change` | write | One named edit: budget, pause or enable, keywords or negatives, targeting, rename. Opens one approval card. |
| `schedule_task` | write | Recurring work that runs inside Sprites: weekly briefs, monitors, alerts, recurring content. |
| `write_seo_blog_post` | write | A researched blog post for your site, drafted in your CMS and published once approved. |
| `create_seo_page` | write | Create or edit a landing or service page, meta titles and descriptions, schema; a diff card before publishing. |
| `create_aeo_content` | write | Content meant to be cited by ChatGPT, Perplexity, Gemini or AI Overviews: answer, FAQ and comparison pages, llms.txt. |
| `run_task` | write | Anything else: setup, capability questions, cross-channel and multi-step jobs. |
| `linkedin_ads_report` | read | LinkedIn Ads performance: spend, leads, CPL, CTR, reach, period comparisons. |
| `linkedin_forecast` | read | LinkedIn's own forecast for up to 5 audiences: members, cost per lead, CPC and CTR over 30 days. Creates nothing. |
| `linkedin_ads_campaign` | write | Create a LinkedIn campaign: Sponsored Content, lead gen forms, message ads, retargeting. |
| `linkedin_abm_campaign` | write | LinkedIn account-based marketing: target account lists, company matched audiences. |
| `linkedin_ads` | write | Any other LinkedIn Ads task, routed by intent (audit, budget, pause, targeting, creative). |
| `account_status` | read | Which channels are connected in Sprites and how many credits are left. |
| `choose_business` | write | Select which Sprites business the tools work on, by name, or list your businesses. |
| `task_status` | read | Status and result of a Sprites task by its run id. |
| `cancel_task` | write | Stop a running task. |
| `approve_change` | write | Only on clients that do not render the approval card (Codex, Cursor, Claude Code and others): apply or decline a pending change by its gate id, after you confirm it. |

</details>

## Example prompts

1. With Sprites, set a goal of 60 booked GoHighLevel appointments this month and track it against our Meta spend.
2. Ask Sprites to add a goal on GoHighLevel won value for the quarter.
3. Use Sprites to track new GoHighLevel contacts as leads beside our Google Ads spend.
4. Every Monday, have Sprites check the booked-appointments goal against last week’s ad spend.
5. Have Sprites audit our Meta lead campaigns and propose budget changes for approval.

More in [`examples/prompts.md`](examples/prompts.md). Saying "with Sprites" or "use Sprites" helps clients that
rank their own built-in tools first (Cursor, Grok).

## FAQ

**Is this a server I have to host?**
No. It is a hosted remote MCP server. Paste `https://mcp.sprites.ai/mcp` into your client and sign in.

**How does it compare with other GoHighLevel MCP servers?**
HighLevel runs its own MCP servers, one endpoint per client, with HighLevel login and four tools that reach more than 700 actions across 38 areas, creates, updates and deletes included. Community GoHighLevel servers on GitHub and npm wrap the HighLevel API with a Private Integration Token you create yourself. Sprites reads contacts, opportunities and calendar appointments beside Meta and Google Ads, so booked appointments and won deals are matched to the spend that produced them. GoHighLevel is read-only; changes land in the ad accounts as approval cards.

**Is there an official GoHighLevel MCP server?**
Yes. HighLevel runs its own MCP servers, with a separate endpoint for Claude, ChatGPT and Codex, Cursor and Muse. You sign in with your HighLevel login and pick the sub-accounts. It exposes four tools that search, describe and run more than 700 actions across 38 areas, including creates, updates and deletes. Sprites is a separate MCP server that reads GoHighLevel beside your ad accounts and changes nothing in it.

**Which Sprites plan includes GoHighLevel?**
The pricing page lists CRM integration as a Scale plan feature and names HubSpot, Salesforce, Zoho CRM and Pipedrive on the card. GoHighLevel is connected the same way and is listed on the integrations page. The MCP server itself comes with every paid plan.

**Can Sprites change anything in GoHighLevel?**
No. Sprites reads contacts, opportunities and calendar appointments and asks only for read scopes. It cannot create contacts, move opportunities, send messages or delete records.

**How do I connect GoHighLevel?**
Paste a Private Integration Token and the Location ID of the sub-account on the Sprites integrations page. Create the token under Settings, then Private Integrations in that sub-account, with read scopes for locations, contacts, opportunities, calendars and calendar events. Sprites checks the token against the location before saving it.

**Does it cover every sub-account in my agency?**
A connection is one sub-account: a token and its Location ID. Connect the sub-account for the business you are reporting on.

**Which agents can I use it from?**
Claude, ChatGPT, Codex, Cursor and Grok, plus any other client that speaks remote MCP. GoHighLevel is connected once inside Sprites; the agent never holds your GoHighLevel token.

**Does it cover other channels?**
Yes. The same URL reaches Google Ads, Meta Ads, LinkedIn Ads, TikTok Ads, Reddit Ads, Microsoft Advertising,
Apple Ads, GA4, Search Console, Shopify, SEO and AI visibility, and Google Business Profile, for whatever is
connected in Sprites. See [ads-mcp-servers](https://github.com/sprites-ai/ads-mcp-servers).

**How much does it cost?**
The connector is included in every Sprites plan, and every plan starts with a short trial. See sprites.ai for current plans. GoHighLevel is billed by its own vendor as usual.

**The client says it has no tools, or every call is unauthorized.**
Remove the server, re-add it with exactly `https://mcp.sprites.ai/mcp`, and sign in again. Grants are bound to that one URL.

**How do I revoke access?**
Disconnect the connector in your client, or remove the connection in Sprites. The next tool call fails closed.

## Maintained by Sprites

This server is built and run by [Sprites](https://www.sprites.ai), an AI marketing agent for paid ads, SEO and AI visibility.

- Product page: [sprites.ai/mcp/gohighlevel](https://www.sprites.ai/mcp/gohighlevel)
- All Sprites MCP servers: [github.com/sprites-ai](https://github.com/sprites-ai)
- Issues with these docs or configs: open an issue here. Security reports: see [SECURITY.md](SECURITY.md).

Licensed under the [MIT License](LICENSE). The license covers the documentation and configuration files in this repository.
