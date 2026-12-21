---
title: "Prizes and payouts"
description: "In a tournament file:"
---

## Prizes by place

In a tournament file:

```yaml
rewards:
  "1":
    sets: [ weekly-champion ]
  "2":
    sets: [ weekly-runner-up ]
  "3":
    sets: [ weekly-third ]
  "4-10":
    sets: [ top-ten ]
    actions:
      - "message: <prefix>Thanks for playing, %player%!"
```

Each place or range takes named **sets** from [rewards.yml](/plugins/oberontournaments/configuration/rewards/) and/or its own
**actions**. `"1": daily-champion` (a set name as the value) is short for `sets: [ daily-champion ]`.
A `display:` line replaces the sets' text in menus.

## Everyone else, and everyone who played

Two more keys sit next to the places:

```yaml
rewards:
  "1":
    sets: [ weekly-champion ]
  "2-3":
    sets: [ weekly-runner-up ]
  all:                       # every qualified player whose place has no prize of its own
    actions: [ "command: eco give %player% 500" ]
  participation:             # everyone who scored more than 0, winners included
    actions: [ "message: <prefix>Thanks for taking part in %tournament%!" ]
```

| Key | Who |
|---|---|
| `"1"`, `"4-10"` | the player in that place |
| `all` | every *ranked* player (at least `entry.min-score`, not exempt) whose place no number or range covers — here places 4 and below |
| `participation` | every player with a score above 0, also those under `entry.min-score`, also the winners (who then get both) |

Menus and forms list `all` and `participation` after the places, labelled with `text.prize-all` and
`text.prize-participation` from `messages.yml`.

## Chance and minimum score per entry

Every entry (place, range, `all`, `participation`) takes:

```yaml
  "4-10":
    sets: [ top-ten ]
    chance: 50               # percent; 50 = a coin flip per player (default 100)
    min-score: 200           # only with at least 200 points (default 0)
```

- `chance` is rolled once per player and entry when the round ends. A player who wins several entries
  (a place and `participation`) gets a roll for each.
- `min-score` comes on top of the tournament's `entry.min-score`. A place prize whose `min-score` the
  player misses is simply not given (and `all` does not step in); the place is not passed to the next
  player.
- A place whose prize was lost to `chance` still counts as that player's place: `all` does not apply to
  it.

## Minimum number of players

`entry.min-entrants: 5` pays nothing unless at least 5 players qualified (reached `entry.min-score`, staff
left out). The end broadcast then lists the scores without prizes and adds
`announce.not-enough-entrants`.

## Action types

| Line | When |
|---|---|
| `command: eco give %player% 5000` | console command, the moment the tournament ends (works for offline winners if the command does) |
| `join-command: crates givekey %player% vote 1` | console command when the winner is online: at once, or at their next join |
| `message: <text>` | to the winner; an offline winner reads it at the next join |
| `broadcast: <text>` | to everyone online, once |

A line without a prefix is a `command:`. Placeholders: `%player% %uuid% %rank% %score% %tournament%
%tournament_id% %period%`.

Use `join-command` for anything that gives items or needs the player online. Waiting actions are kept in
the database, so they survive restarts.

## Never paid twice

Every paid place is written to a payout ledger in the database **before** anything is given, in the same
transaction as the actions that wait for an offline winner. A second `/tournament end`, a retry after a
crash and a restart all find the place taken and pay nothing again. The end broadcast and the Discord post
go out once per period.

If the server dies in the moment between recording a place and running its console commands, those
commands are lost rather than repeated; every payout is logged (`Paid place #1 of mining 2026-12-20 to
Steve (score 37, [#1]).`), so staff can fix it by hand.

Every player who wins anything has a place number of their own in the ledger: ranked players their rank,
players under `min-score` who win a `participation` prize the numbers after the last ranked place. A
chance roll is recorded with the place even when it is lost (`lost every chance roll; nothing given` in
the log), so a retry never rolls again.

## Who wins

- A player needs at least the tournament's `min-score` for a place or `all` (`participation` only needs a
  score above 0), and at least the entry's own `min-score`.
- With `entry.min-entrants`, enough players must qualify.
- Staff with `oberontournaments.exempt` are skipped; the next player takes the place.
- Ties go to whoever reached the score first.
