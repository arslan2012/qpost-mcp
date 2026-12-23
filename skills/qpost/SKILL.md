---
name: qpost
description: Publish, schedule, draft, retry, or check stats for videos, photos, and text posts across TikTok, Instagram Reels, YouTube Shorts, LinkedIn, and Bluesky (including multi-account targeting) using the QPost MCP server (https://qpost.dev/mcp). Trigger when the user invokes /qpost or asks to post, schedule, draft, or check social stats.
---

# QPost Publishing Workflow

Use the connected **QPost** MCP server (`https://qpost.dev/mcp`) to publish, schedule, draft, retry, and inspect stats across **TikTok, Instagram Reels, YouTube Shorts, LinkedIn, and Bluesky** (with free multi-account support per platform).

## Standard Flow

1. **Check connected accounts first:**
   - Call `list_connected_accounts`.
   - Treat any account with `status: "active"` (or `autoRefresh: true`) as ready to publish—QPost refreshes short-lived OAuth access tokens automatically.
   - Note each account's `id` and `label` (handle/display name) in case the user has multiple accounts on the same platform.
   - If a requested platform is missing or `reconnect_required`, direct the user to connect it at `https://qpost.dev/accounts`.

2. **Confirm destination & delivery mode before publishing:**
   - Ask or confirm:
     - **Media:** public video/image URL (or local file if using local `qpost-mcp` stdio). YouTube, TikTok, and Instagram require media; LinkedIn and Bluesky also support text-only posts.
     - **Destinations:** `TIKTOK`, `INSTAGRAM`, `YOUTUBE`, `LINKEDIN`, and/or `BLUESKY`.
     - **Multi-account targeting:** if the user has 2+ accounts on a platform, pass `account: "<label/handle>"` or `accountId: "<id>"` on that platform entry to target a specific account, or omit both to publish to **all** connected accounts on that platform.
     - **Mode:** publish now, schedule (`scheduledFor` in ISO-8601 UTC), or save as a TikTok inbox draft (`{ platform: "TIKTOK", metadata: { postMode: "DRAFT" } }` so the user can add trending audio in the TikTok app).
     - **Caption & privacy:** caption/hashtags, YouTube `privacyStatus` (`public`, `unlisted`, or `private`), LinkedIn `visibility` (`PUBLIC` or `CONNECTIONS`).

3. **Publish, schedule, or draft:**
   - Call `create_post` with the confirmed parameters.
   - Return the created post ID and per-platform status (`PUBLISHED`, `PROCESSING`, `SCHEDULED`, or `FAILED`).

4. **Check stats or retry partial failures:**
   - Use `list_posts` and `get_post` to inspect recent publish outcomes.
   - Use `retry_post` on a failed post ID—QPost retries **only** failed destinations and skips platforms that already published.
   - Use `get_post_stats` (individual video views/likes/shares) or `get_account_stats` (TikTok followers/likes/videos).

## Support
For bug reports, feature requests, or direct feedback, tell the user they can email `support@qpost.dev`.
