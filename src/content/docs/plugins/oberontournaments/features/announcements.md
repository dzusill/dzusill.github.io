---
title: "Automatic messages and Discord"
description: "Switches are in config.yml under announcements, texts in messages.yml under announce. An empty"
---

Switches are in `config.yml` under `announcements`, texts in `messages.yml` under `announce`. An empty
text sends nothing; `announce: false` in a tournament file keeps that tournament out of chat entirely.

| Message | When | Switch |
|---|---|---|
| `announce.start` | a calendar tournament's new round or a manual start | `announcements.start` |
| `announce.ending` | `ending-warnings` minutes before the end (default 60, 10, 1) | the list |
| `announce.end-header` / `end-line` / `end-none` / `end-footer` | the end, with the first `winners-shown` places and their prizes | `announcements.end` |
| `announce.not-enough-entrants` | after the winners, when fewer than `entry.min-entrants` qualified (no prizes) | `announcements.end` |
| `announce.overtaken` | to a player in the top `overtake.top` places who was just passed (at most once per `overtake.cooldown`) | `announcements.overtake.enabled` |
| `score.action-bar` | above the hotbar when your score rises | `announcements.score-action-bar` |

Example (end of a daily tournament):

```
Tournaments » Mining Rush has ended! (14 players)
  #1 Steve - 212 » $25,000 + 2x Crate Key
  #2 Alex - 187 » $15,000 + 1x Crate Key
  #3 Notch - 90 » $10,000
```

## Discord webhook

```yaml
discord:
  enabled: true
  webhook-url: "https://discord.com/api/webhooks/..."
  username: "Tournaments"
  color: "#C21807"
  title: "{tournament} has ended"
  description: "Final standings:"
  winner-line: "**#{rank}** {player} - {score}"
  winners-shown: 10
```

One embed per ended period, posted once (never again on a second `/tournament end` or after a restart).
Colour tags are stripped from the tournament name. `not-enough-entrants` (`{qualified}`, `{min_entrants}`)
is added when a round paid nothing because too few players qualified.

## Per-tournament overrides

A tournament file can replace any of these for itself. Whatever it leaves out stays global.

```yaml
announcements:             # same keys as config.yml 'announcements'
  start: true
  end: true
  winners-shown: 5
  ending-warnings: [ 30, 5 ]
  overtake:
    enabled: false
    top: 3
    cooldown: 60s
  score-action-bar: true
messages:                  # same keys as messages.yml 'announce'
  start: "<prefix>{tournament} <#AAAAAA>is on! Ends in <white>{time_left}"
  end-footer:
    - "<#7E7E7E>Next round tomorrow at 18:00."
  action-bar: "{tournament} <dark_gray>| <white>{score}"    # replaces score.action-bar
sound:                     # a sounds.yml alias or any sound key
  start: entity.ender_dragon.growl
  end: end                 # the sounds.yml alias 'end'
  warning: ""              # silence
discord:
  enabled: true            # missing = config.yml discord.enabled
  webhook-url: "https://discord.com/api/webhooks/..."   # missing = config.yml's
  color: "#FFAA00"
```

- `messages:` keys: `start`, `ending`, `end-header`, `end-line`, `end-line-no-prize`, `end-none`,
  `end-footer`, `overtaken`, `not-enough-entrants`, `action-bar`. A [knockout cup](/plugins/oberontournaments/features/brackets/) takes the keys
  of messages.yml `bracket` that are sent to players in the same way (`drawn`, `result`, `match-called`...),
  and its `start`, `end-line` and `end-line-no-prize` come from there. Each takes one line or a list, with the
  same placeholders as the global text; an empty text (`""`) sends nothing for this tournament only.
- `sound:` keys: `start`, `warning`, `end`, `overtaken`, `match-called`, `countdown`, `fight`, `won`, `lost`. A name that is no sounds.yml alias but looks like
  a sound key (`entity.player.levelup`, `minecraft:ui.toast.in`) is played at volume 1, pitch 1.
- `discord:` with `enabled: true` posts even when Discord is off in `config.yml`, as long as a URL is set
  (its own or the global one); `enabled: false` keeps one tournament out of a channel that is on.
- `announce: false` (the 1.0.0 key) still silences the tournament in chat completely.
