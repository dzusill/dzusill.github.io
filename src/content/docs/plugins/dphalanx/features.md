---
title: "Features"
description: "Every feature is gated by a per-tenant flag (admin panel → Server → Discord) and by the plugin's config.yml, so you can roll them out one at a time. The…"
---

Every feature is gated by a per-tenant flag (admin panel → *Server → Discord*) **and** by the plugin's `config.yml`, so you can roll them out one at a time. The riskier ones (rewards, remote console, ban role) ship **off**.

## 💬 Chat sync

Minecraft chat is mirrored to a Discord channel and vice-versa.

- **MC → Discord**: each line is sent to the `CHAT` channel. If you set a channel **webhook**, the line renders with the player's name and skin avatar, and their **LuckPerms rank + faction** as the label (`[Owner] Steve [Knights]: hello`). Mentions and markdown in player text are neutralised so chat can't ping `@everyone` or break formatting. If a chat filter changed the line, Discord gets the filtered text; a cancelled line is not relayed. If a faction or party plugin does not cancel its private lines, set `chat-sync.public-only: true` so that lines most online players cannot see are skipped too.
- **Discord → MC**: messages in the `CHAT` channel appear in game as `[Discord] Name: message`. Discord text is inserted as literal text — it can never be interpreted as a color/format code.
- **Presence**: join/leave lines and server start/stop notices (to `SERVER_STATUS`, or `CHAT` if unset). If the server crashes, the API posts an "offline" note when the plugin's heartbeat lapses.

## 🛡️ Staff & admin chat

`/staffchat` toggles you into a private staff channel: your normal chat is rerouted to everyone with the staff permission **and** mirrored to the `STAFFCHAT` Discord channel (which you lock to staff roles in Discord). `/staffchat <message>` sends one line without toggling. `/adminchat` is the same for admins. Turning either on leaves ticket chat. If you lose the permission while it is on, your next line is dropped (never shown in public chat) and the mode turns itself off.

## 🎫 Tickets

A ticket system modeled on PlexTickets, usable from **both** sides:

- **Panels** — a Discord embed with buttons or a dropdown, posted with `/panel publish`. Each button/option is a **category**.
- **Categories** (in the database) — name, emoji, button color, the Discord category ticket channels spawn under, support roles, required roles, a channel-name template, a welcome message, and up to **5 modal questions** asked when opening.
- **Opening** — in Discord, click a panel button → fill the modal → a **private channel** opens (only you + support roles can see it). In Minecraft, `/ticket create <category>` runs a short chat wizard asking the same questions. The plugin caches the category list to disk, so ticket creation survives a website outage.
- **In the ticket** — Claim 🙋, Close 🔒, and Close-Request ⏳ buttons; `/priority`, `/ticket-user add|remove`. Replies flow both ways: staff replies in Discord show privately to the player in game; the player replies with `/ticket reply` or from the channel.
- **Lifecycle** — optional auto-close on inactivity (with a warning first), staff close-requests the player confirms, and configurable working hours.
- **Closing** — the channel is deleted and a full **HTML transcript** (built from stored messages) is posted to `TICKETS_CLOSED`. The opener is then DM'd a **1–5 star rating** prompt; ratings land in `REVIEWS`.
- **Offline players** — staff replies are queued and delivered when the player next joins ("you have N unread ticket replies").

## 🚩 Reports

`/report <player> <reason>` (60-second cooldown) posts an embed to the `REPORTS` channel with reporter, target, reason, and server time.

## 💡 Suggestions

`/suggest <text>` (in game with a 60-second cooldown, or via the bot) posts to `SUGGESTIONS` with 👍/👎 reactions. Staff run `/suggestion approve|deny|implement <id> [reason]` — the embed recolors and the suggester is notified.

## 📊 Stats

The plugin pushes a stats snapshot (playtime, kills, deaths, balance, rank, faction, first join) on join/quit and every few minutes. In Discord, a linked player runs `/stats` for an ephemeral embed — it works even while the server is offline ("as of <time>").

## 🔗 /discord

Shows a clickable invite in game (from the tenant's Discord invite URL).

## 🖥️ Remote console

Run server commands from Discord with `/console <command>`. Quadruple-gated: the plugin config must allow it, the command must pass the plugin's blacklist, the Discord user must have the console role, and the API flag must be on. Every command is audited; a queued command that isn't delivered within 5 minutes expires (so a stale `stop` never fires after a reconnect). Off by default.

## 🎁 Rewards

A one-time **link reward** plus **daily** and **monthly** claimables for linked players. Rewards are lists of console commands in the plugin config (`%player%` is substituted). `/claim [daily|monthly]` in game, or a Discord slash command (delivered on next join). One claim per period is guaranteed even under concurrent clicks, and every claim is paid once: a player who leaves before the payout gets it on the next join or `/claim` (which also collects rewards claimed on Discord), and a payout the website has not confirmed yet is remembered in `plugins/dPhalanx/paid-claims.txt`. Off by default.

## 🔨 Ban → Discord role

When a linked player is **banned in Minecraft**, dPhalanx grants them a configured **"banned" Discord role**. You set that role's Discord permissions so a banned member can see only your appeal/ticket channel — they can still open a ticket to appeal, but nothing else. Unban removes the role; a temporary ban removes it automatically when it expires.

Detection: **AdvancedBan** is hooked automatically (via its Bukkit punishment events); **vanilla/EssentialsX** bans are caught via a command fallback that compares the server ban list before and after the command, so only a ban that really changed is reported. (LiteBans support is a small follow-up — ask if you use it.) Off by default.

## 🕵️ Anti-cheat bridge (dSusMenu)

With **dSusMenu** installed, dPhalanx carries its anti-cheat traffic to and from Discord. dSusMenu finds the bridge through the Bukkit ServicesManager (`me.dzusill.dphalanx.bridge.PhalanxBridge`) and publishes case levels, client detections, punishments, staff actions, case status changes, case exports and system errors; dPhalanx posts each to the API (`POST /api/v1/anticheat/events`), which routes it to the anti-cheat Discord channels. Delivery is asynchronous, bounded and retried (see [`anticheat-bridge`](/plugins/dphalanx/configuration/)), so an API outage never slows the server.

The **Freeze / Kick / Ban** buttons on a Discord alert come back as a `sus.action` WebSocket event. dPhalanx runs each request at most once (de-duplicated by request id; a redelivered request gets its earlier answer posted again instead of running twice), hands it to dSusMenu on the main thread, and reports the outcome to `POST /api/v1/anticheat/actions/{requestId}/result`. A request that arrives after its `expiresAt` is skipped without an answer — the website has already replied that it expired. If dSusMenu is not running it answers "dSusMenu is not running" itself, so the Discord button never hangs. dSusMenu re-checks the staff member's Minecraft permission before acting.

## 🎖️ Rank → role sync

Already handled by [dWebLink](/plugins/dweblink/) + the API's rank-role mapping — a player's LuckPerms group grants the mapped Discord role. dPhalanx doesn't duplicate it.
