---
title: "Tournament files"
description: "One file per tournament in plugins/OberonTournaments/tournaments/. The file name is the id"
---

One file per tournament in `plugins/OberonTournaments/tournaments/`. The file name is the id
(`mining.yml` → `/tournament top mining`, `%oberontournaments_mining_rank%`): lower case letters, digits,
`-` and `_`, at most 32 characters. After editing, run `/tournament reload`.

The plugin never rewrites these files. Every key added in 1.1.0 is optional: a file from 1.0.0 keeps
working exactly as before. The shipped `mining.yml` lists every optional key, commented out, at the bottom.

```yaml
enabled: true
mode: SCORE
name: "<gradient:#C21807:#F11800>Mining Rush</gradient>"
description:
  - "<#AAAAAA>Mine ores to climb the board."
  - "<#7E7E7E>Placed blocks never count."
schedule: DAILY            # DAILY, WEEKLY, MONTHLY, INTERVAL, MANUAL
duration: 2h               # MANUAL only: default length; "0" = until /tournament end
objective: BLOCK_BREAK
filter:
  include: [ "*_ORE", "ANCIENT_DEBRIS" ]
  exclude: []
  worlds: []
  exclude-worlds: []
  regions: []
  exclude-regions: []
  survival-only: true
  natural-blocks-only: true
entry:
  auto-join: true
  permission: ""
  min-score: 10
announce: true
icon:
  material: DIAMOND_PICKAXE
  slot: 10                 # slot in the hub; -1 or missing = next free auto-slot
  glow: false
  custom-model-data: -1
rewards:
  "1":
    sets: [ daily-champion ]
  "2":
    sets: [ daily-runner-up ]
  "3":
    sets: [ daily-third ]
  "4-10":
    sets: [ top-ten ]
```

## Every key

"config.yml" in the default column means: when the key is missing, the global value from `config.yml`
applies.

### Basics

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | `false` stops it and hides it from "running" counts; scores are kept |
| `mode` | `SCORE` | `SCORE`, or `BRACKET` for a [knockout cup](/plugins/oberontournaments/features/brackets/) |
| `bracket.*` | - | `BRACKET` only: see [its settings](/plugins/oberontournaments/features/brackets/#settings) |
| `name` | the id | MiniMessage, shown in menus, forms, chat and placeholders |
| `description` | none | lines of MiniMessage for menus and forms |
| `schedule` | required | `DAILY`, `WEEKLY`, `MONTHLY`, `INTERVAL` or `MANUAL` — see [schedules](/plugins/oberontournaments/features/tournaments/#schedules) |
| `duration` | `0` | `MANUAL` only: default length of a run (`90m`, `2h`, `1d`); `0` = until `/tournament end` |
| `objective` | required (`SCORE`) | what is counted — see [objectives](/plugins/oberontournaments/features/tournaments/#objectives) |
| `filter.*` | count everything | see [filters](/plugins/oberontournaments/features/tournaments/#filters) |
| `announce` | `true` | `false` keeps this tournament out of every automatic chat message |

### Time

| Key | Default | Meaning |
|---|---|---|
| `timezone` | config.yml `time.timezone` | Java zone id: `Europe/Prague`, `America/New_York`, `UTC` |
| `week-start` | config.yml `time.week-start` | `WEEKLY`: the day a week begins |
| `month-start-day` | config.yml `time.month-start-day` (1) | `MONTHLY`: the day of the month a period begins, 1-28 |
| `start-time` | config.yml `time.start-time` (`"00:00"`) | the local time a day, week or month begins, `"HH:mm"` |
| `active-duration` | `0` (whole period) | scoring stops this long after each start; the rest of the period waits |
| `every` | required for `INTERVAL` | length of an `INTERVAL` period, whole minutes, at least `5m`: `3d`, `12h`, `90m` |
| `anchor` | `"2026-01-01"` at `start-time` | `INTERVAL`: any one period start, `"2026-12-20 18:00"` |

How these combine, and the period keys they produce: [schedules](/plugins/oberontournaments/features/tournaments/#schedules).

### Points

| Key | Default | Meaning |
|---|---|---|
| `points` | `1` per action | what one action is worth, by material or entity type — see [points](/plugins/oberontournaments/features/tournaments/#points) |
| `max-score` | `0` (no limit) | the most points one player can reach in one period |
| `multipliers` | config.yml `scoring.multipliers` | permission → factor; the highest factor a player holds applies |

### Entry

| Key | Default | Meaning |
|---|---|---|
| `entry.auto-join` | `true` | everyone allowed is in automatically |
| `entry.permission` | `""` (everyone) | only holders can enter |
| `entry.min-score` | `0` | a player needs at least this much to be ranked and win a place |
| `entry.min-entrants` | `0` (no minimum) | fewer qualified players at the end = no prizes at all |
| `entry.max-entrants` | `0` (unlimited) | with `auto-join: false`: the most players who can join a period |
| `entry.exempt-permission` | `""` | holders never score in and can't join this tournament |
| `entry.allow-rejoin` | `true` | `false`: a player who left this period can't join it again |
| `entry.join-commands` | `[]` | console commands when a player joins by command, menu or form |
| `entry.leave-commands` | `[]` | console commands when a player leaves by command, menu or form |

Details: [entry](/plugins/oberontournaments/features/tournaments/#entry).

### Prizes

| Key | Default | Meaning |
|---|---|---|
| `rewards."<place>"` / `"<from>-<to>"` | none | prize for a place or a range of places |
| `rewards.all` | none | every qualified player whose place has no prize of its own |
| `rewards.participation` | none | everyone who scored more than 0, winners included |
| `rewards.<key>.sets` | `[]` | named sets from `rewards.yml` |
| `rewards.<key>.actions` | `[]` | extra action lines |
| `rewards.<key>.display` | the sets' display lines | text in menus |
| `rewards.<key>.chance` | `100` | percent chance this entry is given, rolled once per player |
| `rewards.<key>.min-score` | `0` | the player needs at least this score for this entry |

Details: [prizes](/plugins/oberontournaments/features/prizes/).

### Messages, sounds, Discord

| Key | Default | Meaning |
|---|---|---|
| `announcements.start` / `end` / `winners-shown` / `ending-warnings` / `overtake.enabled` / `overtake.top` / `overtake.cooldown` / `score-action-bar` | config.yml `announcements.*` | this tournament's own switches |
| `messages.<key>` | messages.yml `announce.<key>` | this tournament's own texts: `start`, `ending`, `end-header`, `end-line`, `end-line-no-prize`, `end-none`, `end-footer`, `overtaken`, `not-enough-entrants`, `action-bar`; for a knockout cup also the keys of messages.yml `bracket` |
| `sound.<event>` | the sounds.yml alias of the same name | `start`, `warning`, `end`, `overtaken`, and `match-called`, `countdown`, `fight`, `won`, `lost`: a sounds.yml alias or a sound key |
| `discord.enabled` | config.yml `discord.enabled` | post this tournament's results |
| `discord.webhook-url` | config.yml `discord.webhook-url` | another channel for this tournament |
| `discord.color` | config.yml `discord.color` | embed colour `#RRGGBB` |

Details: [per-tournament overrides](/plugins/oberontournaments/features/announcements/#per-tournament-overrides).

### Hub

| Key | Default | Meaning |
|---|---|---|
| `icon.material`, `slot`, `glow`, `custom-model-data`, `flags`, `amount` | `PAPER`, auto | the item in the hub |
| `icon.name`, `icon.lore` | gui.yml `hub.tournament` | replace the hub text for this tournament only |
| `hidden-when-inactive` | `false` | the hub leaves it out while it is not running |
| `sort-order` | `0` | hub order for tournaments without a fixed slot, lower first (see gui.yml `hub.sort`) |

## Examples

### Daily mining 18:00-20:00, diamond ore worth 5

```yaml
mode: SCORE
name: "<gold>Evening Mining"
schedule: DAILY
start-time: "18:00"
active-duration: 2h
objective: BLOCK_BREAK
filter:
  include: [ "*_ORE", "ANCIENT_DEBRIS" ]
  natural-blocks-only: true
points:
  "*_ORE": 1
  DIAMOND_ORE: 5
  DEEPSLATE_DIAMOND_ORE: 5
  ANCIENT_DEBRIS: 10
entry:
  min-score: 10
rewards:
  "1":
    sets: [ daily-champion ]
```

At 18:00 the round starts (start broadcast), at 20:00 it ends and pays; until 18:00 the next day the hub
shows it as waiting, with the time to the next start.

### Weekly PvP with VIP x1.5

```yaml
mode: SCORE
name: "<red>Bloodbath"
schedule: WEEKLY
objective: PLAYER_KILL
multipliers:
  group.vip: 1.5
  group.mvp: 2
rewards:
  "1":
    sets: [ weekly-champion ]
```

A VIP's kill is worth 1.5, an MVP's 2 (a player with both gets 2: factors don't stack). `group.<name>`
works with LuckPerms, which gives every member of a group that permission.

### A participation prize

```yaml
rewards:
  "1":
    sets: [ event-winner ]
  "2-3":
    sets: [ daily-runner-up ]
  participation:
    min-score: 5
    actions: [ "command: eco give %player% 250" ]
```

Everyone with at least 5 points gets $250, the top 3 included.

### Every 3 days, with a lottery for everyone else

```yaml
schedule: INTERVAL
every: 3d
anchor: "2026-12-01 12:00"
rewards:
  "1":
    sets: [ weekly-champion ]
  all:
    chance: 25
    actions: [ "join-command: crates givekey %player% vote 1" ]
```

### Sign-up event for 20 players

```yaml
schedule: MANUAL
duration: 1h
entry:
  auto-join: false
  max-entrants: 20
  min-entrants: 4
  allow-rejoin: false
  join-commands: [ "lp user %player% permission settemp event.arena true 1h" ]
```

## Shipped examples

| File | Schedule | Objective | Notes |
|---|---|---|---|
| `mining.yml` | daily | BLOCK_BREAK | ores only, natural blocks only; lists every optional key |
| `builder.yml` | weekly | BLOCK_PLACE | torches, carpets, scaffolding, TNT excluded |
| `crafting.yml` | daily | CRAFT | planks, sticks, ingots, storage blocks excluded |
| `monster-hunter.yml` | weekly | MOB_KILL | hostile mobs only |
| `pvp.yml` | weekly | PLAYER_KILL | pair cooldown + same-address guard |
| `fishing.yml` | daily | FISH | fish only, no junk or treasure |
| `playtime.yml` | monthly | PLAYTIME | AFK minutes never count |
| `slayer-event.yml` | manual (2h) | DAMAGE_DEALT | started by staff |
| `duel-cup.yml` | manual (3h) | - | knockout cup, off until you make an arena |

Examples are copied only when the `tournaments` folder does not exist. Updating the plugin never changes
your files; the commented keys in the jar's examples are for reading.

## Problems

A file with a mistake is skipped or partly ignored, and named in the console and in `/tournament debug`:

- skipped: an unknown schedule, objective or mode, broken YAML, `INTERVAL` without a valid `every`, an
  unreadable `anchor`;
- in a `BRACKET` file: score keys that do not apply, unknown choices and unreadable durations under
  `bracket` (the default applies), a bracket that may not fit into the period, a seeding tournament that
  does not exist;
- the key is ignored (the default applies): an unknown `timezone` or `week-start`, an unreadable
  `start-time` or `active-duration`, `month-start-day` outside 1-28 (clamped), `every` on another
  schedule, `active-duration` on `MANUAL`, `max-entrants` with `auto-join: true`, points or factors that
  are not numbers (or negative), unknown `messages.*` or `sound.*` keys, a `chance` outside 0-100
  (clamped);
- loads with a warning: a reward key that is not a place, range, `all` or `participation` (that entry is
  skipped), a reward set that is not in `rewards.yml`, overlapping places, region filters without
  WorldGuard.

Changing a recurring tournament's schedule or timing (`DAILY` to `WEEKLY`, a new `start-time`, another
`timezone`) changes its period key: at the next check the current period ends and is paid, and the period
the new settings describe starts with empty scores.
