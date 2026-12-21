---
title: "Placeholders"
description: "PlaceholderAPI expansion oberontournaments, registered when PlaceholderAPI is installed. Everything is"
---

PlaceholderAPI expansion `oberontournaments`, registered when PlaceholderAPI is installed. Everything is
answered from memory and the leaderboard snapshot, never the database, so scoreboards can refresh freely.

Form: `%oberontournaments_<id>_<field>%`, e.g. `%oberontournaments_mining_rank%`. Ids with `-` or `_`
work (`%oberontournaments_slayer-event_time_left%`).

| Field | Value |
|---|---|
| `name` | the tournament's name (colours as legacy codes) |
| `status` | Running / Ended - next round soon / Waiting for the next round / Not running / Disabled (`messages.yml status`) |
| `time_left` | `3h 12m` (with `active-duration`: until scoring stops); `not running`, or `until staff end it` for a manual run without an end |
| `time_left_seconds` | seconds until the end, `0` when not running |
| `entrants` | players in the current round |
| `score` | the player's score this round |
| `rank` | the player's place, `-` when unranked (`placeholders.unranked`) |
| `joined` | `true` / `false` |
| `player_<n>` | name at place n, `-` when empty |
| `score_<n>` | score at place n, `0` when empty |
| `objective` | Mining, Building, ... (`messages.yml objectives`) |
| `schedule` | Daily, Weekly, Monthly, Recurring (`INTERVAL`), Event |

While a tournament is not running (ended early, or a manual one between events), `player_<n>`,
`score_<n>` and `rank` show the last results until the next round starts. These last results are kept in
memory: after a restart they are empty until the next round.

Example scoreboard lines:

```
&c&lMining Rush &7%oberontournaments_mining_time_left%
&7You: &f%oberontournaments_mining_rank% &8(%oberontournaments_mining_score%)
&71. &f%oberontournaments_mining_player_1% &8%oberontournaments_mining_score_1%
```
