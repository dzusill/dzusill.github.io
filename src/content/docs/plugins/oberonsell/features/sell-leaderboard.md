---
title: "Sell Leaderboard"
description: "An all-time ranking of who has earned the most from selling. One player head per row, ranked by lifetime"
---

```
/selltop        (alias /sellleaderboard)
```

An all-time ranking of who has earned the most from selling. One player head per row, ranked by lifetime
earnings.

Needs `oberonsell.selltop`, granted to everyone by default. With nobody on the board yet the command
replies with `top.empty` instead of opening an empty menu.

## What it ranks

Every player record in the player store (SQLite by default, or `playerdata.yml`), not just the ones
currently online. A player is on the board if they have earned anything **or** sold anything; rows worth
nothing and holding nothing are left off.

What counts is a player's lifetime total: everything sold through OberonSell, plus — when
[SmartSpawner](#smartspawner-sales) is installed — what they sold from their spawners.

Ties break in this order: money, then items sold, then name (case-insensitively). Money is compared exactly
rather than as a `double`, so two players a cent apart at the top of a long-running board do not collapse
into a tie.

A malformed hand-edited row is skipped rather than taking the whole leaderboard down.

## The page

`gui/sell-top.yml`:

```yaml
rows: 6
title: "<#C21807>💲 <b><gradient:#C21807:#F11800>Sell Top</gradient></b>"
top-limit: 45

grid-filler:
  item: "BLACK_STAINED_GLASS_PANE"
  name: " "

bottom-row:
  filler-item: "GRAY_STAINED_GLASS_PANE"
  filler-name: " "

entry:
  material: "PLAYER_HEAD"
  name: "<#C21807>#{rank} {player}"
  lore:
    - "<#AAAAAA>Amount: <#C21807>{items}"
    - "<#AAAAAA>Money Earned: <#00FC00>${money}"
```

| Key | Default | What it does |
|---|---|---|
| `rows` | `6` | Page height, clamped to `1`–`6` |
| `title` | `Sell Top` | Any colour dialect |
| `top-limit` | `45` | How many ranks to draw. Clamped to `1`–`(rows − 1) × 9` |
| `grid-filler.item` / `.name` | glass | Fills the ranked area below the last real row. Blank for none |
| `bottom-row.filler-item` / `.filler-name` | glass | Fills the bottom row |
| `entry.material` | `PLAYER_HEAD` | Icon per rank. A skull is textured with that player's head |
| `entry.name`, `entry.lore` | see above | The icon's text |

Tokens on `entry.name` and `entry.lore`: `{rank}`, `{player}`, `{items}`, `{money}`.

The page does **not** paginate — `top-limit` is the whole board, and it cannot exceed the slots above the
bottom row.

> `{money}` is already formatted by your economy plugin and may include its currency symbol. The shipped
> lore writes a `$` in front of it; drop that if your economy adds one of its own.

## Keeping staff off the board

Grant `oberonsell.selltop.exempt` to anyone who should not be ranked — staff, the owner, a test account:

```
lp group admin permission set oberonsell.selltop.exempt true
```

- They are left out of `/selltop` and every `%oberonsell_top_*%`, `%oberonsell_page_*%` and
  `%oberonsell_position_*%` placeholder, on both boards (money and items).
- The ranks below them close up: if the owner was #1, the player who was #2 is now #1.
- Their own `%oberonsell_position_money%` renders as `leaderboard.empty-value` (blank by default);
  `%oberonsell_position_raw_money%` is `0`.
- Nothing else changes. They sell, earn, keep their history and multipliers, and `%oberonsell_sold_total%`
  still shows their own total.

The node is off by default and is **not** part of `oberonsell.*`, so an op stays on the board unless you grant
it by name. LuckPerms resolves wildcards itself, though: a group holding `*` — or `oberonsell.*`, with its
default `apply-wildcards: true` — matches this node too. To keep such a group ranked, set
`oberonsell.selltop.exempt` to `false` on it.

The board is built in the background and includes offline players, so the permission is remembered with each
player's record:

- **Online players** are read on join, on quit, once a minute and on every sale. A node granted or revoked
  mid-session applies within a minute plus the board's refresh.
- **Offline players** are checked through [LuckPerms](https://luckperms.net) shortly after startup and every
  five minutes: everyone on the board, and everyone hidden from it. Staff who have not joined since you granted
  the node disappear without logging in, and come back the same way if you revoke it. A node limited to one
  world is only read while the player is online.
- **Without LuckPerms**, an offline player keeps whatever they had when they last left.

## SmartSpawner sales

With [SmartSpawner](https://modrinth.com/plugin/smart-spawner-plugin) installed, selling a spawner's loot from
its own menu counts toward `/selltop` and the placeholders too. Nothing to set up; turn it off with
`integrations.smartspawner.count-in-selltop: false` in [`config.yml`](/plugins/oberonsell/configuration/config/).

- The amount counted is exactly what SmartSpawner paid, its own multipliers included. OberonSell's
  multipliers are **not** applied on top, and nothing is paid twice.
- The items sold count toward the items board.
- Each sale adds one line to `/sellhistory`, shown as *Zombie Spawner*, *Skeleton Spawner* and so on.
- These sales do **not** advance the [sell multiplier](/plugins/oberonsell/features/sell-multipliers/) ladders — those are earned by
  selling through OberonSell.
- A sale another plugin cancels is not counted.

## Placeholders

The whole board is also available as `%oberonsell_top_*%`, `%oberonsell_page_*%` and
`%oberonsell_position_*%` placeholders. See [Placeholders](/plugins/oberonsell/placeholders/).

## Storage

The board is read from whichever player store is live — SQLite by default, or `playerdata.yml`. See
[`storage`](/plugins/oberonsell/configuration/config/#storage).
