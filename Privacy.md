# Privacy Policy — Simple Poll Bot (Simple Solutions™)

**Simple Solutions™** operates **Simple Poll Bot** and the web dashboard at [pollbot.win](https://pollbot.win). This Privacy Policy explains exactly what data we store, why we store it, how it is protected, and how you can request its removal.

## 1. What Information Is Stored?

**Simple Poll Bot** **does not** enable Discord's `MessageContent` intent and **never** reads or logs ordinary chat messages in your servers. We only store data required to run polls, render live results, authenticate dashboard sessions, and honor voter perks:

- **Server & Configuration Data (`guilds`, `guild_settings`)**: Discord server ID (`guild_id`), server name, server icon URL, member count, preferred language (`locale`), bot join/leave timestamps, and server-level `/config` settings (such as `allow_poll_buttons` and role-based `vote_weights`). *(Channel names are not stored.)*
- **Poll & Vote Data (`polls`, `votes`)**: Discord message ID (`message_id`), channel ID (`channel_id`), server ID (`guild_id`), poll creator user ID (`creator_id`), poll title, poll description, poll option labels, poll configuration (`settings` such as public/private results, min/max selections, role restrictions, close-button/export/thread flags, and scheduled auto-close timestamps), and individual vote rows (`user_id`, selected `option_index`, vote `weight`, and `created_at` timestamp).
- **User Profiles & Bot-List Votes (`users`, `botlist_votes`)**: Discord user ID, username, discriminator, avatar URL, and vote webhook records received when you vote for **Simple Poll Bot** on listing platforms (Top.gg and DiscordForge, including vote timestamp and vote counts) to unlock voter features.
- **Web Dashboard Sessions & Cookies (`dashboard_sessions`)**: Only if you sign into [pollbot.win](https://pollbot.win) via Discord OAuth2 (`identify` and `guilds` scopes): an `httpOnly` session cookie (`pollbot_session`, expiring after 7 days) and a CSRF protection cookie, backed server-side by your Discord OAuth2 access/refresh tokens, token expiry timestamps, and a short-lived cache of your Discord server list (`cached_guilds`) to avoid Discord API rate limits. Expired sessions are purged automatically.
- **Operational Usage Metrics (`usage_events`, `global_stats`)**: High-level action events (whether an action came from `bot` or `dashboard`, `event_type`, `guild_id`, `user_id`, and timestamp) alongside aggregate global counters (`total_polls`, `total_votes`, and `peak_active_servers`).

## 2. Why We Store This Information & How We Use It

All stored data is used strictly to operate and improve **Simple Poll Bot**:

- Validating votes per user so duplicate or out-of-bounds votes cannot occur, and applying configured role weights accurately.
- Rendering live-updating poll images, enforcing scheduled poll closures, and generating poll result views and CSV exports.
- Authenticating server managers and voters on the [pollbot.win](https://pollbot.win) dashboard so they can manage polls and view voting history.
- Unlocking premium/voter features (such as `/view` breakdowns and server analytics) after a Top.gg or DiscordForge vote.

## 3. Data Sharing & Security

- **No Sale of Data**: **Simple Solutions™** never sells, rents, or trades your personal or server data to third parties.
- **Access Controls**: Database tables containing polls, votes, users, guilds, and dashboard sessions are protected by PostgreSQL Row-Level Security (RLS) restricted to backend service credentials; only anonymized global aggregate counters (`global_stats`) are publicly readable.

## 4. Data Retention & Removal Requests

- Server administrators and poll creators can close or delete polls directly from Discord or the [pollbot.win](https://pollbot.win) dashboard (deleting a poll cascades and removes its associated votes).
- Logging out of the dashboard invalidates your active session, and expired dashboard sessions are automatically deleted.
- To request complete deletion of your user or server data, join our official [Support Discord](https://discord.gg/MYRqdNFQfk) and open a support ticket with your Discord User ID or Server ID.

`Last Update: November 2026.`
