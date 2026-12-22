---
title: "Knockout brackets"
description: "mode: BRACKET turns a tournament file into a single-elimination cup of one-on-one fights. Players sign"
---

`mode: BRACKET` turns a tournament file into a single-elimination cup of one-on-one fights. Players sign
up, the bracket is drawn, winners go on, the last one wins. 2 to 64 players. Schedules, prizes, names,
icons, announcements and Discord work as in every other tournament.

## Set up a cup

1. Make an arena. Stand where each player should start, looking at the other start:

   ```
   /tournament arena create duel1
   /tournament arena spawn1 duel1
   /tournament arena spawn2 duel1
   ```

   Every arena is one fight at a time; with three arenas three fights run at once. Both starts must be in
   the same world. `/tournament arena list` shows which ones are ready.
2. Put a file into `plugins/OberonTournaments/tournaments/`, e.g. `duel-cup.yml`:

   ```yaml
   mode: BRACKET
   name: "<gradient:#C21807:#F11800>Duel Cup</gradient>"
   schedule: MANUAL
   duration: 3h
   bracket:
     signup-duration: 15m
   entry:
     min-entrants: 4
     max-entrants: 32
   rewards:
     "1":
       sets: [ event-winner ]
     "2":
       sets: [ daily-runner-up ]
     "3-4":
       sets: [ daily-third ]
   ```

   New installations already have this file, switched off (`enabled: false`). When you update from an
   older version, the plugin does not touch your `tournaments` folder: create the file yourself.
3. `/tournament reload`, then `/tournament start duel-cup` — or use `WEEKLY`, `INTERVAL`... and it starts
   on its own.

## How a cup runs

1. **Sign-up.** Everyone is told, and joins with `/tournament join <id>`, the menu or the form. Reminders
   go out before it closes. With fewer than `entry.min-entrants` the cup is cancelled and nothing is paid.
   Staff with `oberontournaments.exempt` can't enter.
2. **Draw.** The best seeds are kept apart: 1 and 2 can only meet in the final. When the number of players
   is not 2, 4, 8, 16, 32 or 64, the best seeds skip the first round.
3. **Matches.** Both players are called and have `ready-time` to get ready. Then they are moved to a free
   arena, held at their starts for the `countdown`, and fight. Afterwards both return to where they were.
4. **Rounds.** The next round begins `break-between-rounds` after the last match of the round before. The
   match for third place is played before the final.
5. **End.** When the final is decided the tournament ends and pays. If its time runs out first, every
   match not played yet goes to the better seed.

`/tournament bracket <id>` or the *Bracket* button shows all matches round by round. The finished bracket
stays there until the next draw.

## In the arena

- Players fight with **their own gear**. Nobody dies: the blow that would kill ends the fight, so nothing
  is dropped, no death message is sent and no kill or death is counted. A totem of undying works and is
  used up. What a player uses up (food, potions, arrows, durability) stays used up.
- Only the opponent, the player's own actions and the surroundings (falling, fire, lava) can hurt a
  fighter. Spectators and mobs can't, and fighters can't hurt others.
- Commands are blocked except `allowed-commands` and `/tournament`. `/tournament leave <id>` gives up.
- Whoever ends up further than `max-distance` from the middle is put back; teleports out are stopped.
  Ender pearls inside the arena work.
- If WorldGuard forbids PvP where the arena is, allow it there or set `force-pvp: true`.
- With OberonCombat installed, arena fights don't put players in combat.

Protect the arena itself (building, item drops) with your region plugin; the plugin does not.

## Who wins

| What happens | Winner |
|---|---|
| A killing blow, or a fatal fall, fire, void... | the other player |
| `time-limit` runs out | by `on-timeout`; a tie goes to the better seed |
| One player is offline when the ready time ends | the one who is there |
| Both are offline | the better seed |
| A player disconnects and is not back within `reconnect-time` | the other player |
| A player gives up (`/tournament leave`) or staff remove them | the other player |
| `/tournament advance <id> <player>` | that player |

After a **server restart** the cup continues: decided matches count, a match that was being fought is
called again. Players who were in an arena are back where they stood before the match, also after a crash.

## Places

1 the winner, 2 the other finalist, 3 and 4 from the match for third place (without it, the loser to the
winner of the cup is third). Then everyone by the round they went out in; among those, whoever lost to the
player who got further is ranked higher. No place is shared. `rewards.all` and `rewards.participation`
work: everybody in the draw took part, also without a win. `%score%` is the number of matches won.

## Settings

All under `bracket:` in the tournament file; every key is optional.

| Key | Default | Meaning |
|---|---|---|
| `signup-duration` | `15m` | sign-up time from the start, at least `10s` |
| `signup-reminders` | `[ 10m, 5m, 1m ]` | time left at which everyone is reminded; `[]` = never |
| `seeding` | `RANDOM` | `RANDOM`, `JOIN_ORDER`, or `TOURNAMENT:<id>`: the last results of a score tournament, players without a result behind them |
| `third-place-match` | `true` | the losers of the semi-finals fight for place 3 |
| `break-between-rounds` | `30s` | also between the draw and round 1 |
| `match.type` | `ARENA` | `KILL`: no arena; the first of the two to kill the other anywhere wins. A real death, with whatever your server does on death; no commands are blocked |
| `match.gear` | `OWN` | the players' own items, the only choice in this version |
| `match.arenas` | `[]` (all) | arenas this tournament may use |
| `match.ready-time` | `60s` | from the call to the start |
| `match.countdown` | `5s` | in the arena before the fight |
| `match.time-limit` | `5m` | at least `10s` |
| `match.on-timeout` | `DAMAGE` | `DAMAGE` (dealt to the opponent), `HEALTH` (left) or `SEED` |
| `match.reconnect-time` | `30s` | `0` = a disconnect loses at once |
| `match.heal-before` / `heal-after` | `true` | full health and food, fire out |
| `match.max-distance` | `128` | blocks from the middle between the two starts; `0` = no limit |
| `match.force-pvp` | `false` | opponents can hit each other even if another plugin stops it |
| `match.blocked-commands` | `[ "*" ]` | `"*"` = all |
| `match.allowed-commands` | `[]` | exceptions |
| `match.start-commands` / `win-commands` / `lose-commands` | `[]` | console commands per player: `%player% %uuid% %opponent% %round%` (round number) |

Of the other keys, `objective`, `filter`, `points`, `max-score`, `multipliers`, `entry.auto-join` and
`entry.min-score` are not used. `entry.min-entrants` is at least 2, `entry.max-entrants` at most 64.

For a scheduled cup, leave enough time: the plugin warns in the console and in `/tournament debug` when a
full bracket may not fit into the period. If the server was off during the whole sign-up of a scheduled
cup, that round is skipped and the next one starts on time.

## Texts, menu, placeholders

Every text is in `messages.yml` under `bracket`, the menu in `gui.yml` under `bracket`, the sounds in
`sounds.yml` (`match-called`, `countdown`, `fight`, `won`, `lost`). A tournament file can replace them for
itself under `messages:` and `sound:`. Placeholders: `round`, `opponent`, `match_status` and
`signup_time_left`, see [placeholders](/plugins/oberontournaments/reference/placeholders/).
