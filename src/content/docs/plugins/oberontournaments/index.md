---
title: "OberonTournaments"
description: "Daily, weekly, monthly and event tournaments with live leaderboards and prizes by place, and knockout"
---

Daily, weekly, monthly and event tournaments with live leaderboards and prizes by place, and knockout
cups with one-on-one fights, built on OberonCore.

Every tournament is its own file. It counts one thing — ores mined, blocks placed, items crafted, mobs
or players killed, damage dealt, fish caught, active minutes or votes — for everyone who is in it, ranks
them live, and pays the top places when it ends. Recurring tournaments start the next round on their own;
event tournaments run when staff start them.

## What it does

- **Tournaments as files.** `tournaments/<id>.yml`: name, description, icon, schedule, objective,
  filters, points, entry rules and prizes. Almost every global setting (time zone, start time, messages,
  sounds, Discord) can be overridden per file. Nine examples ship (mining, building, crafting, mob hunting, PvP,
  fishing, playtime, a manual slayer event and a knockout cup). See [tournament files](/plugins/oberontournaments/configuration/tournament-files/).
- **Flexible timing.** Daily, weekly, monthly, every N hours or days, or manual; any start time, any time
  zone, and optional active windows (e.g. every day 18:00-20:00).
- **Knockout brackets.** Sign-up, draw with seeds and free rounds, fights in your own arenas without
  deaths or lost items, third-place match; continues after a restart. See
  [knockout brackets](/plugins/oberontournaments/features/brackets/).
- **Points per material or mob**, permission multipliers (VIP x1.5) and a score cap.
- **Ten objectives** with filters: materials and entity types (with `*` wildcards), worlds, WorldGuard
  regions, Survival only, natural blocks only. See [tournaments](/plugins/oberontournaments/features/tournaments/).
- **Anti-abuse on by default.** Placed blocks never count as mined (followed through pistons and
  falling); place-break loops gain nothing; PvP kills of the same player within 10 minutes or between
  accounts on one address do not count; spawner mobs and tamed animals do not count; AFK minutes do not
  count. See [anti-abuse](/plugins/oberontournaments/features/anti-abuse/).
- **Prizes by place.** One place or a range (`4-10`), everyone else (`all`), everyone who played
  (`participation`), each with an optional chance and minimum score, built from named reward sets in
  `rewards.yml`. Optional minimum and maximum number of players.
  Console commands, commands that wait until the winner is online, messages and broadcasts. A prize is
  never paid twice — not by a second `/tournament end`, not by a restart. Offline winners get theirs at
  the next join. See [prizes](/plugins/oberontournaments/features/prizes/).
- **Automatic messages.** Start, warnings before the end, the end with the winners, "someone overtook
  you", the score on the action bar, and an optional Discord webhook. See
  [announcements](/plugins/oberontournaments/features/announcements/).
- **Menus and Bedrock forms.** `/tournament` opens a hub of every tournament; each has a detail view
  with the top 10, the prizes, your place and join / leave. Bedrock players get native forms (Floodgate).
- **PlaceholderAPI** `%oberontournaments_<id>_<field>%` for scoreboards, holograms and tab. See
  [placeholders](/plugins/oberontournaments/reference/placeholders/).

## Requirements

- Paper 1.21 or newer (tested on 26.3), Java 21
- OberonCore 1.14.6 or newer
- Optional: PlaceholderAPI (placeholders), WorldGuard (region filters), VotingPlugin (VOTE tournaments),
  Floodgate (Bedrock forms)
