<p align="center"><img src="icon.png" width="80" alt="UGC API logo"></p>

# Social media MCP server by UGC API

**Post and schedule to TikTok, Instagram, Facebook, YouTube, LinkedIn, Bluesky and Telegram from Claude, ChatGPT, Cursor or any MCP client.** One remote MCP server for every platform and every account, with reports that show which clip won.

```
https://ugcapi.dev/mcp/v2
```

Nothing to install or host, and no developer apps to register. Add the URL as a remote MCP server, sign in with your email (a one-time code; new accounts get 10 free posts) and approve access. It uses Streamable HTTP and OAuth 2.1 with dynamic client registration and PKCE.

[Website](https://ugcapi.dev) · [MCP docs](https://ugcapi.dev/docs/mcp/) · [Claude plugin](https://github.com/ugcapi/plugin) · [Agent skill](https://github.com/ugcapi/agent-skill) · [n8n node](https://github.com/ugcapi/n8n-nodes-ugcapi) · [All integrations](https://github.com/ugcapi)

## Setup

| Client | How to connect |
| --- | --- |
| Claude (web and desktop) | Settings → Connectors → Add custom connector → `https://ugcapi.dev/mcp/v2` |
| Claude Code | `claude mcp add --transport http ugcapi https://ugcapi.dev/mcp/v2`, then `/mcp` to sign in. Or install the [plugin](https://github.com/ugcapi/plugin) |
| ChatGPT | Settings → connectors → new connector with the URL and OAuth. [Guide](https://ugcapi.dev/agents/chatgpt/) |
| Cursor | `~/.cursor/mcp.json`: `{"mcpServers":{"ugcapi":{"url":"https://ugcapi.dev/mcp/v2"}}}` |
| VS Code | `.vscode/mcp.json`: `{"servers":{"ugcapi":{"type":"http","url":"https://ugcapi.dev/mcp/v2"}}}` |
| Windsurf | `mcp_config.json`: `{"mcpServers":{"ugcapi":{"serverUrl":"https://ugcapi.dev/mcp/v2"}}}` |
| Gemini CLI | `settings.json`: `{"mcpServers":{"ugcapi":{"httpUrl":"https://ugcapi.dev/mcp/v2"}}}`, then `/mcp auth ugcapi` |
| Codex CLI | `~/.codex/config.toml`: `[mcp_servers.ugcapi]` with `url = "https://ugcapi.dev/mcp/v2"`, then `codex mcp login ugcapi` |

Scripts and tools without OAuth can send an API key as `Authorization: Bearer ugc_live_…`.

## What you can ask

- "Post this video to my TikTok, as an Instagram Reel and Story, and as a YouTube Short: https://…/clip.mp4"
- "Draft a LinkedIn post for this image and schedule it for Tuesday at 9:00."
- "Schedule these 20 videos across my 3 TikTok accounts, 2 a day at 10:00 and 18:00 New York time, starting Monday. Show me the plan first."
- "How did we do this week? Which platform and caption won?"
- "What failed and why? Retry what can be retried."
- "Create a link so a new creator can connect their Instagram account."

## Platforms

| Platform | What the server can post | Guide |
| --- | --- | --- |
| TikTok | Videos, photo posts with music, drafts | [TikTok MCP server](https://ugcapi.dev/agents/tiktok-mcp-server/) |
| Instagram | Reels, trial Reels, carousels, images, Stories | [Instagram MCP server](https://ugcapi.dev/agents/instagram-mcp-server/) |
| Facebook Pages | Reels, photo posts, Stories | [Facebook posting](https://ugcapi.dev/platforms/facebook-posting-api/) |
| YouTube | Shorts, including slideshows turned into a Short with music | [YouTube Shorts](https://ugcapi.dev/platforms/youtube-shorts-upload-api/) |
| LinkedIn profiles | Videos and up to 20 images | [LinkedIn MCP server](https://ugcapi.dev/agents/linkedin-mcp-server/) |
| Bluesky | Videos up to 3 minutes and up to 4 images | |
| Telegram channels and groups | Videos, photos and albums up to 10 | |

## Tools

30 tools on `/mcp/v2`. Read-only tools are marked as such, and tools that cancel or delete are marked destructive.

| Tools | What they do |
| --- | --- |
| `get_account_overview`, `list_accounts`, `get_creator_info` | Connected accounts, plan use, and what each account may post |
| `create_connect_link`, `tag_account` | A link a creator opens to connect their own account, and account groups |
| `upload_media_from_url`, `list_media`, `update_media`, `delete_media` | Your media library |
| `publish_post`, `update_post`, `cancel_post`, `retry_post`, `delete_published_post` | Post now or later, then edit, cancel, retry or remove |
| `list_posts`, `get_post` | Results per account, public URLs and error reasons |
| `preview_campaign`, `create_campaign`, `list_campaigns`, `cancel_campaign` | Many posts over many accounts on a schedule, previewed first |
| `create_review_link`, `get_review_comments` | Client approval for a post or campaign |
| `get_results_summary`, `get_report`, `get_campaign_report`, `schedule_report`, `get_stats` | "How did we do?", by platform, account, clip or caption, with emailed reports |
| `list_clips`, `get_clip_performance` | One clip compared on every platform it went to |
| `explain_failures` | Why posts failed and what to change |

Clients that support MCP Apps also show results as an inline card. `https://ugcapi.dev/mcp` is the address used by directory listings; it has the same posting tools, without `get_results_summary` and `explain_failures`.

## Safety

Posting publishes to real social accounts, so agents are told to confirm the accounts, caption and time with you first. You always choose who can see a TikTok post. Connections go through each platform's official API and login page, and nobody shares a password.

## Pricing

Unlimited posts from $19 a month for 5 accounts, $39 for 20, or $79 for up to 200. MCP, the [REST API](https://ugcapi.dev/docs/quickstart/) and the dashboard are in every plan. Start with 10 free posts. [See pricing](https://ugcapi.dev/pricing/).

## Links

[Privacy](https://ugcapi.dev/privacy/) · [Terms](https://ugcapi.dev/terms/) · Support: [hello@ugcapi.dev](mailto:hello@ugcapi.dev)

This repository holds the public listing (`server.json` for the [official MCP Registry](https://registry.modelcontextprotocol.io)); UGC API hosts the server itself. MIT license.
