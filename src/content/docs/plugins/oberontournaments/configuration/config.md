---
title: "config.yml"
description: "Each tournament file can override the time keys, scoring.multipliers, announcements. and"
---

| Key | Default | Meaning |
|---|---|---|
| `command.name` / `aliases` / `take-over` | `tournament` / `[tournaments, tourney]` / `false` | the command (restart to change) |
| `time.timezone` | `""` (server zone) | Java zone id that decides when days, weeks and months begin |
| `time.week-start` | `MONDAY` | first day of a weekly tournament |
| `time.start-time` | `"00:00"` | local time days, weeks and months begin at (a file's `start-time` wins) |
| `time.month-start-day` | `1` | day of the month a monthly tournament begins, 1-28 (a file's `month-start-day` wins) |
| `time.check-seconds` | `5` | how often ends, warnings and rollovers are checked |
| `scoring.multipliers` | `{}` | permission → factor for tournaments without their own `multipliers` — see [points](/plugins/oberontournaments/features/tournaments/#multipliers) |
| `scoring.note` | `""` | free text, ignored |
| `leaderboard.refresh-seconds` | `10` | how often the top lists are rebuilt from the database |
| `leaderboard.depth` | `100` | places tracked per tournament; below that a player is unranked |
| `leaderboard.page-size` | `10` | lines per page of `/tournament top` |
| `storage.flush-seconds` | `30` | how often online scores are written (also on quit, before an end and at shutdown) |
| `announcements.*` | | see [automatic messages](/plugins/oberontournaments/features/announcements/) |
| `anti-abuse.*` | | see [anti-abuse](/plugins/oberontournaments/features/anti-abuse/) |
| `discord.*` | off | see [Discord webhook](/plugins/oberontournaments/features/announcements/#discord-webhook); `discord.not-enough-entrants` is new in 1.1.0 |
| `bedrock.forms` | `true` | Bedrock players get native forms (needs Floodgate) |

Each tournament file can override the time keys, `scoring.multipliers`, `announcements.*` and
`discord.enabled` / `webhook-url` / `color` for itself — see [tournament files](/plugins/oberontournaments/configuration/tournament-files/#every-key).
New keys are added to an existing `config.yml` on the next start; your values are kept.

```yaml
scoring:
  multipliers:
    group.vip: 1.5
    group.mvp: 2
```

Online players' scores change instantly in memory; the leaderboard shows their own line at once and
everyone else's within `refresh-seconds`.

## Presentation

Like every OberonCore plugin, an optional `Presentation:` block routes message categories to chat, the
action bar or both, with sounds (see the OberonCore docs).
