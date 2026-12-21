---
title: "Tournaments, schedules and objectives"
description: "A recurring tournament never stops: when its period ends it is evaluated and paid, and the next period"
---

## Schedules

| Schedule | Runs | Period key |
|---|---|---|
| `DAILY` | from `start-time` (midnight) to the same time the next day | `2026-12-20` |
| `WEEKLY` | from `week-start` (Monday) at `start-time`, for 7 days | `2026-W51` |
| `MONTHLY` | from day `month-start-day` (the 1st) at `start-time`, for a month | `2026-12` |
| `INTERVAL` | every `every` (`3d`, `12h`, `90m`), counted from `anchor` | `I20261220-1700Z` |
| `MANUAL` | from `/tournament start <id> [duration]` until its duration ends or `/tournament end <id>` | `M20261220-153012` |

A recurring tournament never stops: when its period ends it is evaluated and paid, and the next period
starts with empty scores. Scores are stored per period key, so nothing is reset or deleted — older periods
stay in the database.

A server that was off over a period boundary ends the missed period at its next start. An end that was
interrupted (crash, database error) is finished at the next start, without paying anyone twice.

`/tournament end <id>` on a recurring tournament ends the current period early and pays it; the
tournament then shows *Ended - next round soon* until its next period begins.

### Time zone and start time

Every time is local to the tournament's `timezone` (missing: `time.timezone` in `config.yml`, empty: the
server's zone).

`start-time: "18:00"` moves the boundary: a `DAILY` tournament runs 18:00 to 18:00, a `WEEKLY` one from
Monday 18:00, a `MONTHLY` one from the 1st at 18:00. `month-start-day: 15` makes months run from the 15th
to the 15th (1-28, so every month has the day). `time.start-time` and `time.month-start-day` in
`config.yml` set the default for every file without its own.

### INTERVAL

```yaml
schedule: INTERVAL
every: 3d                    # whole minutes, at least 5m: 3d, 36h, 12h, 90m
anchor: "2026-12-01 12:00"   # any one period start; missing = 2026-01-01 at start-time
```

Periods repeat from the anchor forwards and backwards, so the anchor may be in the past or the future. An
`every` in whole days keeps the local clock time across daylight-saving changes (12:00 stays 12:00); any
other length steps in real hours, so after a clock change the local start time moves by an hour.

### Active window

`active-duration` makes a recurring tournament score only for part of each period:

```yaml
schedule: DAILY
start-time: "18:00"
active-duration: 2h          # 18:00-20:00 every day
```

At 18:00 the round starts (start broadcast, auto-join), at 20:00 it ends and is paid (end broadcast,
Discord). Until the next 18:00 it shows as *Waiting for the next round* with the time to the next start
(`{next_start}`, `status.waiting`), and nothing counts. The ending warnings count down to 20:00. An
`active-duration` as long as the period (or longer) means the whole period. A window that started and
ended while the server was off, or before the file existed, is skipped without an evaluation: nobody can
have played in it.

### Period keys

Keys depend only on the period's start, so every period of a tournament has its own key and a restart
always finds the same one:

| Schedule | Default | With a start time (here 18:00) | With month-start-day 15 |
|---|---|---|---|
| `DAILY` | `2026-12-20` | `2026-12-20T1800` (the day the period starts) | - |
| `WEEKLY` | `2026-W51` | `2026-W51T1800` | - |
| `MONTHLY` | `2026-12` | `2026-12-01T1800` | `2026-12-15`, `2026-12-15T1800` |
| `INTERVAL` | `I20261220-1700Z` (start in UTC) | | |
| `MANUAL` | `M20261220-153012` (start, local time) | | |

Week numbers follow ISO 8601 when weeks start on Monday (week 1 holds the year's first Thursday); with
another `week-start` the same rule applies to that day. `INTERVAL` keys use UTC so a clock change can never
produce the same key twice.

Daylight saving: a day with a clock change is 23 or 25 hours long, and its key is still its date. A
`start-time` that does not exist on the day the clocks go forward (02:30 in most of Europe) starts an hour
later that day (03:30). A `start-time` that happens twice when the clocks go back starts at the first one.

Changing `schedule`, `start-time`, `timezone`, `week-start`, `month-start-day`, `every` or `anchor` gives the
running period a different key: at the next check the old period is ended and paid, and the period the
new settings describe starts with empty scores. Example: a `DAILY` tournament at 12:00 gets
`start-time: "18:00"` — period `2026-12-20` is paid now, `2026-12-19T1800` runs until 18:00, then
`2026-12-20T1800` begins.

## Objectives

| Objective | Counts | Filters and points match |
|---|---|---|
| `BLOCK_BREAK` | blocks broken | block material |
| `BLOCK_PLACE` | blocks placed (breaking a placed block takes the points back) | block material |
| `CRAFT` | items crafted; a shift-click counts every item | result material |
| `ITEM_BREAK` | tools and armour worn out | item material |
| `MOB_KILL` | mobs killed by a player | entity type |
| `PLAYER_KILL` | players killed | `PLAYER` |
| `DAMAGE_DEALT` | damage dealt in half-hearts, overkill excluded | victim entity type |
| `FISH` | catches | caught item material |
| `PLAYTIME` | active minutes online | - |
| `VOTE` | votes through VotingPlugin | - |

Without VotingPlugin, a VOTE tournament can be fed by any plugin's reward command:
`tournament points %player% <id> +1`.

## Filters

```yaml
filter:
  include: [ "*_ORE", "ANCIENT_DEBRIS" ]   # empty = everything
  exclude: [ "COPPER_ORE" ]                 # always wins over include
  worlds: []                                # empty = every world
  exclude-worlds: [ "spawn" ]
  regions: [ "mine" ]                       # WorldGuard; empty = anywhere
  exclude-regions: [ "afk" ]
  survival-only: true
  natural-blocks-only: true                 # BLOCK_BREAK: placed blocks never count
```

Names are matched without case and may use `*`. Region filters need WorldGuard; without it they are
ignored and the console says so.

## Points

By default every action that passes the filter is worth 1 point (an item crafted, a half-heart dealt, an
active minute, a vote). `points` changes that:

```yaml
points:
  default: 1              # anything no rule below names
  "*_ORE": 1
  "DEEPSLATE_*_ORE": 2
  DIAMOND_ORE: 5
  COPPER_ORE: 0           # 0 = does not count at all
```

Which rule applies when several match:

1. A name without `*` beats every wildcard.
2. Among wildcards, the one with more letters besides `*` wins: `DEEPSLATE_*_ORE` beats `*_ORE`, which
   beats `*`.
3. On a tie, the rule written first wins.
4. Nothing matches: `default` (1 unless set).

Keys with `*` must be in quotes (YAML reads a bare `*` as something else). Names match without case.
For objectives without a subject (`PLAYTIME`, `VOTE`) only `default` matters, and `points: 2` alone is
short for `points: { default: 2 }` — 2 points per active minute, or per vote. Points are multiplied by the
amount: crafting 4 torches at `TORCH: 0.5` is 2 points; 3 half-hearts on a `WITHER: 2` rule is 6.

### Multipliers

```yaml
multipliers:
  group.vip: 1.5
  group.mvp: 2
```

Every point a player earns is multiplied by the **highest** factor among the permissions they hold;
factors do not stack, and a player with none of them gets x1. A file without `multipliers` uses
`scoring.multipliers` in `config.yml`; a file with its own list (even `multipliers: {}`) uses only that.
A factor below 1 works too (`group.alt: 0.5`).

Operators do not get these permissions automatically: the plugin registers each named node with default
*false*, so an op gets a multiplier only when it is given to them.

### Fractions

Scores are stored as whole numbers. A weight like 0.5 or a factor like 1.5 leaves a fraction, which is
kept in memory per player and period and added to their next action: two actions worth 0.5 make 1 point,
a VIP's two kills at x1.5 make 3. The fraction is dropped when the player leaves the server or the period
ends, so at most one point is lost per player and period.

### Max score

`max-score: 500` stops a player at 500 points per period; actions beyond that are not counted. Staff
`/tournament points` can still set any score. `0` = no limit.

Votes for offline players (VotingPlugin) count at `default` points rounded down, without multipliers
(no permission can be checked offline), and only in tournaments without `entry.permission` or
`entry.exempt-permission`. `max-score` applies to them too.

## Entry

```yaml
entry:
  auto-join: true          # everyone allowed is in automatically (at join, and when a round starts)
  permission: ""           # e.g. "tournaments.vip": only holders can enter
  min-score: 10            # at least this much to be ranked and win a place
  min-entrants: 0          # fewer qualified players at the end = no prizes; 0 = no minimum
  max-entrants: 0          # auto-join: false only: the most who can join a period; 0 = unlimited
  exempt-permission: ""    # holders never score in and can't join this tournament
  allow-rejoin: true       # false: who left this period can't join it again
  join-commands: []        # console commands on join
  leave-commands: []       # console commands on leave
```

With `auto-join: false` players enter with `/tournament join <id>` or the Join button. A player who
leaves (`/tournament leave <id>`) loses their score for the round and is not entered again automatically
until the next round; with `allow-rejoin: false` they also can't join it again by hand.

- **min-entrants** counts *qualified* players: those with at least `min-score` points, staff left out. With
  fewer, the round ends without prizes: the end broadcast lists the scores without prizes and adds
  `announce.not-enough-entrants`; the Discord post adds `discord.not-enough-entrants`.
- **max-entrants** is checked against the database (joins are written first), one join at a time, so two
  players can never take the last place together. A player who leaves frees their place.
- **exempt-permission** works like `entry.permission` turned around, for one tournament. The global
  `oberontournaments.exempt` keeps staff out of every tournament. Like multipliers, the node is
  registered with default *false*, so ops are not exempt unless given it.
- **join-commands / leave-commands** run as console commands when a player joins or leaves by
  `/tournament join` / `leave`, the menu or the Bedrock form — not on auto-join and not on staff
  `remove`. Placeholders: `%player% %uuid% %tournament% %tournament_id% %period%`. A leading `/` is
  dropped.

## Ranking

Highest score first. On a tie, whoever reached that score first ranks higher. Players with
`oberontournaments.exempt` (staff) are left out of every list and every prize; the next player moves up.

## Bracket mode

Not in this version. Tournament files take `mode: SCORE` (the default); the plugin is built so a match /
bracket mode can be added later without changing the files you already have.
