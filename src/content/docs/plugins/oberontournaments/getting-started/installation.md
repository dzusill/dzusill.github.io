---
title: "Installation"
description: "Loaded 8 tournament(s): builder, crafting, fishing, mining, monster-hunter, playtime, pvp, slayer-event."
---

1. Make sure OberonCore 1.14.6 or newer is in `plugins/`.
2. Put `OberonTournaments.jar` into `plugins/` and restart. Do not load it with PlugMan.
3. The console lists the tournaments it loaded:
   `Loaded 8 tournament(s): builder, crafting, fishing, mining, monster-hunter, playtime, pvp, slayer-event`.
   A file that could not be read is named on its own line and skipped; the others still run.
4. Open `rewards.yml`. The shipped sets are **placeholders** (`eco give`, `crates givekey %player%
   koth-crate`). Replace them with your real prizes.
5. Set your time zone in `config.yml` (`time.timezone`, e.g. `Europe/Prague`) — it decides when a day,
   week and month begin.
6. Optional: `/tournament debug` shows every tournament's state, current period, hooks and any problems
   found in the files.

The first start writes `config.yml`, `messages.yml`, `gui.yml`, `sounds.yml`, `rewards.yml`,
`database.yml`, the `tournaments/` folder with the eight examples and an H2 database file. Updates add
new keys to the config files without touching your values; a reward set you delete stays deleted.
The `tournaments/` folder is yours: examples are copied only when the folder does not exist, and the
plugin never rewrites a tournament file.

## Turning tournaments on and off

- Stop one: `enabled: false` in its file, then `/tournament reload`. Its scores are kept.
- Remove one: delete its file and `/tournament reload`.
- Add one: copy a file under a new name (the file name is the id), edit it, `/tournament reload`.

## Behind a proxy

The PvP same-address guard compares player addresses. Behind Velocity or BungeeCord the proxy must
forward real addresses; otherwise every player shares the proxy's address and no PvP kill counts — set
`anti-abuse.player-kill.same-address: false` until forwarding works.
