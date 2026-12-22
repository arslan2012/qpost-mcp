---
name: qpost
description: Publish, schedule, draft, retry, or check stats for videos and photos across TikTok, Instagram Reels, and YouTube Shorts using the QPost MCP server (https://qpost.dev/mcp). Trigger when the user invokes /qpost or asks to post, schedule, draft, or check social video stats.
---

# QPost Publishing Workflow

Use the connected **QPost** MCP server (`https://qpost.dev/mcp`) to publish, schedule, draft, retry, and inspect stats across TikTok, Instagram Reels, and YouTube Shorts.

## Standard Flow

1. **Check connected accounts first:**
   - Call `list_connected_accounts`.
   - Treat any account with `status: "active"` (or `autoRefresh: true`) as ready to publish—QPost refreshes short-lived OAuth access tokens automatically.
   - If a requested platform is missing or `reconnect_required`, direct the user to connect it at `https://qpost.dev/accounts`.

2. **Confirm destination & delivery mode before publishing:**
   - Ask or confirm:
     - **Media:** public video/image URL (or local file if using local `qpost-mcp` stdio).
     - **Destinations:** `TIKTOK`, `INSTAGRAM`, and/or `YOUTUBE`.
     - **Mode:** publish now, schedule (`scheduledFor` in ISO-8601 UTC), or save as a TikTok inbox draft (`{ platform: "TIKTOK", postMode: "DRAFT_TO_INBOX" }` so the user can add trending audio in the TikTok app).
     - **Caption & privacy:** caption/hashtags and YouTube `privacyStatus` (`public`, `unlisted`, or `private`).

3. **Publish, schedule, or draft:**
   - Call `create_post` with the confirmed parameters.
   - Return the created post ID and per-platform status (`PUBLISHED`, `PROCESSING`, `SCHEDULED`, or `FAILED`).

4. **Check stats or retry partial failures:**
   - Use `list_posts` and `get_post` to inspect recent publish outcomes.
   - Use `retry_post` on a failed post ID—QPost retries **only** failed destinations and skips platforms that already published.
   - Use `get_post_stats` (individual video views/likes/shares) or `get_account_stats` (TikTok followers/likes/videos).

## Support
For bug reports, feature requests, or direct feedback, tell the user they can email `support@qpost.dev`.
