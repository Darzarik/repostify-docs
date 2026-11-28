# Privacy Policy for Repostify

**Effective Date:** November 28, 2026  
**Last Updated:** November 28, 2026

This Privacy Policy explains how **Repostify** ("the Bot", "we", "our") collects, uses, stores, and deletes information when you invite, configure, or interact with Repostify on Discord.

By adding Repostify to a Discord server or using its commands, you acknowledge the practices described in this Privacy Policy.

---

## 1. Scope & Core Principle

Repostify is an automated content-forwarding bot for Discord. It is designed around **data minimization** and operates by default without privileged Discord Gateway intents (`Presence Intent`, `Server Members Intent`, and `Message Content Intent` are disabled by default).

We collect and store only the minimum technical identifiers and configuration parameters required to deliver posts to your designated Discord channels.

---

## 2. Information We Collect and Store

### A. Server (Guild) Configuration (`guild_settings`)
When an administrator interacts with `/menu` or configures server settings, we store:
- **Discord Guild ID**
- **Selected interface language** (locale preference)
- **Default target Channel ID** and optional **Bridge Inbox Channel ID**
- **Default formatting and anti-advertisement filter preferences**
- **Last updated timestamp**

### B. Feed Subscriptions (`subscriptions`)
When a server administrator connects a content source, we store:
- **Discord Guild ID** and **target Channel ID**
- **Optional Role ID** configured for post mentions
- **Bot-created Webhook ID and Webhook Token** (only when a webhook delivery mode is enabled)
- **Configured source details**: platform name, source URL/identifier, display name, avatar URL, and custom webhook profile settings
- **Delivery preferences and filters**: border color, display toggles (author, timestamp, source button), keyword allowlists/blocklists, repost/media/ad-filter flags, and a generated **relay token** for incoming webhook integration
- **Operational state**: subscription status, failure/backoff counters, and last processed timestamp

### C. Personal Forwarding Targets (`user_targets`)
When a user explicitly configures a personal forwarding destination for `/forward` or the `Repostify: Forward` context menu, we store:
- **Discord User ID**
- **Target Discord Guild ID** and **Target Channel ID**
- **Preferred delivery mode** and **locale**

### D. Deduplication and Edit-Sync Identifiers (`seen_posts`, `forwarded_messages`)
To prevent reposting the same content twice and to synchronize edits on forwarded Discord messages, we store:
- **External or source post IDs** and timestamps (`seen_posts`)
- **Target Discord Channel ID** and **forwarded Discord Message ID** (`forwarded_messages`)

We do **not** archive message text, embeds, or media files in the database.

---

## 3. Transient Data Processing (Not Persisted)

Certain features require temporary, in-memory processing without long-term storage:
- **Commands and Interactions**: When you run `/menu`, `/forward`, or `Repostify: Forward`, Discord sends interaction metadata (User ID, Guild ID, Channel ID, locale, and command options/target message) so Repostify can verify permissions and execute your request.
- **On-Demand & Channel Forwarding**: When forwarding a specific Discord message via `Repostify: Forward`, `/forward`, or an active Discord channel subscription / bridge (if configured), message text, embed fields, and media attachment URLs are processed transiently in memory to format and send the message to the target channel, then discarded.
- **External Feeds & Incoming Webhooks**: Public posts fetched from supported platforms (or pushed to a subscription's `/relay/<token>` or `/websub/youtube` endpoint) are processed transiently in memory for filtering and delivery.

---

## 4. Information We Do Not Collect

Repostify does **not** collect, store, or maintain:
- Historical archives of Discord server chat logs or Direct Messages
- Member lists, user online statuses/presences, or voice channel activity
- Passwords, authentication tokens of Discord users, or payment information
- Tracking cookies, advertising identifiers, or behavioral user profiles

---

## 5. How We Use Information

Stored and transient data is used strictly to:
1. Poll user-configured public sources and deliver new posts to selected Discord channels.
2. Apply user-configured content filters (keywords, reposts, media-only, ad filtering) and formatting options.
3. Verify Discord server membership and channel permissions before forwarding messages via `/forward`, `Repostify: Forward`, or channel subscriptions.
4. Prevent duplicate deliveries, enforce rate-limit cooldowns, and update edited forwarded messages.
5. Maintain service stability and prevent abuse (such as SSRF or unauthorized channel access).

We **never** sell, rent, or trade Discord user data, and we do **not** use Discord data to train machine learning or artificial intelligence models.

---

## 6. Third-Party Services and Data Sharing

To provide its core functionality, Repostify interacts with the following external services:
- **Discord API**: For receiving interactions, verifying permissions, managing bot webhooks, and delivering messages.
- **User-Configured Source Platforms**: Repostify sends outbound HTTP requests to fetch public feeds from platforms selected by server administrators (such as Telegram, VK, YouTube, X, Bluesky, Reddit, Twitch, Kick, TikTok, Instagram, GitHub, Boosty, or custom RSS/Atom URLs).
- **Media & Feed Compatibility Proxies**: When direct access is restricted by a third-party platform, Repostify may request public feed conversions or image/GIF proxying via public services (such as `wsrv.nl` for Telegram CDN images, `api.fxtwitter.com`, `tikwm.com`, `rsshub.rssforever.com`, `feed2json.org`, or `rss2json.com`). Only the public feed URL or public media URL is transmitted in these requests—no Discord User IDs, Guild IDs, or private Discord messages are shared with third-party feed services.

We may also disclose data only if strictly required by applicable law or valid legal process.

---

## 7. Data Retention and Deletion

We retain data only for as long as necessary to operate the Bot:
- **Deduplication Records**: `forwarded_messages` older than **30 days** are automatically purged every 6 hours. `seen_posts` entries older than **30 days** are automatically purged while keeping up to the **100 most recent post IDs** per active subscription to prevent duplicate reposts.
- **Subscription Deletion**: Server administrators can delete any subscription at any time in `/menu`, which immediately removes the subscription and cascades to delete all associated `seen_posts` and `forwarded_messages`.
- **Server Removal (`GuildDelete`)**: When Repostify is kicked or removed from a Discord server, all `guild_settings`, `subscriptions` (including `seen_posts` and `forwarded_messages`), and `user_targets` associated with that Guild ID are **automatically deleted**.
- **Channel Deletion (`ChannelDelete`)**: When a Discord channel is deleted, subscriptions targeting or sourcing that channel are disabled, channel references are cleared, and `user_targets` pointing to that channel are automatically deleted.
- **Manual Deletion Requests**: Users or server administrators may request deletion of any remaining configuration data (such as a personal `user_targets` entry) by opening an issue in the repository hosting this policy. Verified requests are fulfilled within **30 days**.

---

## 8. Data Security

We apply technical and organizational safeguards to protect stored configuration data:
- Data is stored in an isolated database (`SQLite`) inaccessible to other Discord servers or users.
- Strict permission and guild membership checks are enforced before accessing Discord channels or forwarding messages across contexts.
- Outbound URLs and webhook avatars are validated against private/local network ranges and unsafe redirects (SSRF protection).

While we take reasonable steps to protect data, no internet-connected system is 100% immune to risk.

---

## 9. Children's Privacy

Repostify is intended for use only by individuals who meet the minimum age required to use Discord under Discord's Terms of Service (generally **13 years of age or older**, or the higher minimum age of digital consent required in your country). We do not knowingly collect data from users under the applicable minimum age. If you believe a child under the required age has provided personal identifiers to the Bot, please contact us so we can remove that data.

---

## 10. Changes to This Policy and Contact

We may update this Privacy Policy from time to time to reflect changes in features, security practices, or legal/Discord platform requirements. The "Last Updated" date at the top indicates the latest revision.

For privacy inquiries, data access, or deletion requests, please open an issue in this GitHub repository or manage your server data directly via `/menu` and bot removal.

See also: [Terms of Service](./TERMS.md)
