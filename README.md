# qpost-mcp

MCP server & plugin for [QPost](https://qpost.dev) — lets AI agents (Claude, Codex, Cursor, and custom MCP clients) schedule and publish video, image, and text posts to YouTube, TikTok, Instagram, LinkedIn, and Bluesky (with free multi-account support per platform) through QPost's hosted API.

## Quick Start (1-Click OAuth 2.1 — No API Key Needed)

Connect your YouTube, TikTok, Instagram, LinkedIn, and Bluesky accounts (including multiple accounts per platform) at [qpost.dev/accounts](https://qpost.dev/accounts), then pick the setup that matches your client.

### 1. Plugin Bundle (MCP Connector + `/qpost` Skill for Claude & Codex)

Install the QPost plugin to get both the hosted MCP connector (`https://qpost.dev/mcp`) and the `/qpost` workflow skill:

```bash
claude plugin marketplace add arslan2012/qpost-mcp
claude plugin install qpost
```

In **Codex** or **Claude Desktop**:
- Add `arslan2012/qpost-mcp` under **Plugins** (or add `https://qpost.dev/mcp` under **Connectors / MCPs**).
- Click **Connect** — a browser window opens to sign in via OAuth 2.1 and authorize your client automatically. No manual API key copy-pasting required.

### 2. Hosted Streamable HTTP (OAuth 2.1, nothing to install)

If you only want the MCP tools without the plugin bundle:

```bash
claude mcp add --transport http qpost https://qpost.dev/mcp
```

`https://qpost.dev/mcp` serves RFC 9728 / RFC 8414 OAuth 2.1 discovery metadata, dynamic client registration (`/oauth/register`), and PKCE consent (`/oauth/authorize`). Revoke any connected client anytime in [QPost API Keys](https://qpost.dev/api-keys).

### 3. API Key Header (Headless / CI / Custom Clients)

For non-interactive scripts, CI pipelines, or clients without MCP OAuth 2.1 support, generate a key at [qpost.dev/api-keys](https://qpost.dev/api-keys) and pass `x-api-key` (or `Authorization: Bearer`):

```bash
claude mcp add --transport http qpost https://qpost.dev/mcp \
  --header "x-api-key: YOUR_API_KEY"
```

### 4. Local (stdio) via npx (for uploading local files by path)

Use this to run the MCP bridge on your machine so `create_post` can read local files directly via `mediaPath` while QPost handles publishing:

```bash
claude mcp add qpost -e QPOST_API_KEY=your_key_here -- npx -y qpost-mcp
```

```json
{
  "mcpServers": {
    "qpost": {
      "command": "npx",
      "args": ["-y", "qpost-mcp"],
      "env": {
        "QPOST_API_KEY": "your_key_here"
      }
    }
  }
}
```

`QPOST_BASE_URL` defaults to `https://qpost.dev`. Running this MCP bridge locally still uses QPost's hosted publishing service.

## Tools

| Tool | Description |
|---|---|
| `list_connected_accounts` | List all connected YouTube/TikTok/Instagram/LinkedIn/Bluesky accounts (`id`, `label`, `status`, `autoRefresh`) |
| `get_account_stats` | Get account-level TikTok stats (followers, following, likes, video count) |
| `create_post` | Create and publish (or schedule/draft) a post across TikTok, Instagram (Reels, Post, or Story via `postType`), YouTube, LinkedIn, and Bluesky. Pass optional `account` (handle/name) or `accountId` per platform, or omit both to publish to all connected accounts on that platform |
| `list_posts` | List posts, optionally filtered by status or platform |
| `get_post` | Get a single post by ID, including async TikTok/Instagram status and public URL |
| `get_post_stats` | Views, likes, comments and shares for a published post, plus its public URL |
| `update_post` | Update a post's caption, schedule, timezone, or status |
| `delete_post` | Delete a post |
| `retry_post` | Retry a failed post |

## Built-in Prompts & `/qpost` Skill

The hosted MCP server exposes reusable workflow prompts (`qpost`, `publish-video`, `tiktok-draft`, `check-stats`, `retry-failed`), and the plugin bundle ships [`skills/qpost/SKILL.md`](skills/qpost/SKILL.md) so you can run `/qpost` directly in Claude or Codex.

### Media handling differs by transport

The local stdio server can read files from your machine, so `create_post` accepts `mediaPath` as well as `mediaUrl`. The hosted endpoint cannot reach your disk — it takes `mediaUrl` / `imageUrls`, or `mediaBase64` with an optional `mediaFilename` to set the MIME type.

Full request/response shapes and per-platform metadata options (YouTube category/privacy, TikTok privacy level and `DRAFT_TO_INBOX`, Instagram `postType` for Reels, Post, or Story, etc.) are documented at [qpost.dev/docs](https://qpost.dev/docs) — this server is a thin wrapper over that same REST API.

Both the stdio server and the hosted endpoint speak MCP 2026-07-28 and still accept clients on 2025-era protocol versions. The stdio server needs Node 20+.

## Publishing from n8n?

Use the [tested n8n video-to-draft workflow](https://qpost.dev/guides/n8n-tiktok-instagram-youtube/?ref=github-mcp). It uses built-in HTTP Request nodes, works without a community package, and saves a draft before you publish. The page includes the downloadable JSON and the settings to change.

For TikTok app-review restrictions, see [self-hosted publishing options](https://qpost.dev/guides/self-hosted-tiktok-publishing/?ref=github-mcp).

## Support

Questions, bugs, or feedback? Email [support@qpost.dev](mailto:support@qpost.dev) or open an issue in this repo.

## Local development

```bash
npm install
npm run dev   # runs src/index.ts directly via tsx
npm run build # compiles to dist/
```

## License

MIT
