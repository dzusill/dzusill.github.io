---
title: "Anti-abuse"
description: "Everything here is on by default and set in config.yml under anti-abuse."
---

Everything here is on by default and set in `config.yml` under `anti-abuse`.

## Placed blocks

`placed-blocks.enabled: true` remembers every block a player places that some tournament could count, in
the chunk's own data (so it survives restarts). With `natural-blocks-only: true` in a BLOCK_BREAK
tournament, breaking such a block counts nothing. The mark moves with the block when a piston pushes it or
when sand and gravel fall, and disappears when the block is broken, burnt or blown up.

## Place-break loops

`block-place.subtract-on-break: true`: breaking a player-placed block takes one point back from the
breaker in BLOCK_PLACE tournaments. Placing and breaking the same block over and over gains nothing.

## Player kills

- `player-kill.pair-cooldown: 10m` — killing the same player again within 10 minutes does not count.
  The cooldown is per direction: a revenge kill counts.
- `player-kill.same-address: true` — kills between players connected from the same address never count.
- Killing yourself never counts.

## Mob kills

- `mob-kill.ignore-spawn-reasons: [ SPAWNER, TRIAL_SPAWNER ]` — mobs from spawners never count (also after
  a restart).
- `mob-kill.count-tamed: false` — killing tamed wolves, cats and horses does not count.
- Only kills where a player landed the killing blow count.

## Playtime

`playtime.afk-after: 5m` — a player who has not looked around, chatted, typed a command or interacted
for 5 minutes earns no playtime. Being moved by water, pistons or minecarts is not activity, so AFK pools
earn nothing. Add your AFK area's WorldGuard region to the tournament's `exclude-regions` too.

## Staff

`oberontournaments.exempt` keeps staff off every leaderboard and out of every prize. It is not given to
ops automatically.
