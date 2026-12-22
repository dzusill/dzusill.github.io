---
title: "Commands and permissions"
description: "Name and aliases are set in config.yml (/tournament, /tournaments, /tourney)."
---

Name and aliases are set in `config.yml` (`/tournament`, `/tournaments`, `/tourney`).

## Players — `oberontournaments.use` (default: everyone)

| Command | Does |
|---|---|
| `/tournament` | opens the hub (a form on Bedrock); help from the console |
| `/tournament help` | the command list |
| `/tournament join <id>` | enter a tournament (needed when `auto-join: false`); refused when it is full (`entry.max-entrants`) or the player left this round and `entry.allow-rejoin` is false |
| `/tournament leave <id>` | leave; the score for this round is lost. In a knockout cup after the draw: give up |
| `/tournament bracket <id>` | the matches of a [knockout cup](/plugins/oberontournaments/features/brackets/) |
| `/tournament top <id> [page]` | the leaderboard in chat, with your own place |

## Staff — `oberontournaments.admin` (default: op)

| Command | Does |
|---|---|
| `/tournament start <id> [duration]` | starts a MANUAL tournament (`90m`, `2h`, `1h30m`, `1d`; default = its `duration`) |
| `/tournament end <id>` | ends the running period now and pays it (a calendar tournament waits for its next period) |
| `/tournament points <player> <id> <+n\|-n\|=n>` | adds, takes or sets points in the running period; works for offline players |
| `/tournament remove <player> <id>` | removes a player from this round (score 0, not re-entered automatically) |
| `/tournament advance <id> <player>` | knockout cup: the player wins their current match |
| `/tournament arena create\|spawn1\|spawn2\|delete <name>` | makes or deletes an arena; `spawn1` / `spawn2` set a start where you stand |
| `/tournament arena list` | all arenas and whether they are ready |
| `/tournament reload` | reloads every file, tournaments included |
| `/tournament debug [id]` | states, period keys, time left, hooks, file problems; with an id also its filters, time settings (zone, start time, interval, active window), points, max score, multipliers and entry rules |

## Other permissions

| Permission | Default | Meaning |
|---|---|---|
| `oberontournaments.exempt` | nobody | left out of every leaderboard and prize (staff) |
| tournament `entry.permission` | - | only holders can enter that tournament |
| tournament `entry.exempt-permission` | nobody (registered default false) | holders never score in or join that tournament |
| `multipliers` / `scoring.multipliers` nodes | nobody (registered default false) | the highest factor held multiplies the player's points |

Nodes named in `entry.exempt-permission` and `multipliers` are registered with default *false* when first
checked, so operators do not get them automatically. Give them through your permission plugin.
