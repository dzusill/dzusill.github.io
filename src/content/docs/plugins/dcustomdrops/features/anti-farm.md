---
title: "Anti-Farm Protection"
description: "Rewards are for playing, not for farms. Everything below is on by default and can be changed per source."
---

Rewards are for playing, not for farms. Everything below is on by default and can be changed per source.

| Protection | Default | Change it with |
| --- | --- | --- |
| **Spawner mobs** (also trial spawners) | no reward | `sources: { spawner: true, trial-spawner: true }` |
| **Spawn-egg, dispenser and bred mobs** | no reward | `sources: { spawn-egg: true, dispenser: true, breeding: true }` |
| **Summoned mobs** (commands, other plugins) | no reward | `sources: { command: true }` |
| **Mob grinders**: less than 50% of the mob's damage came from players (fall, lava, cramming, other mobs) | no reward | `min-player-damage: 0` (off) or another percentage |
| **Player-placed blocks** (place an ore, break it, repeat) | no reward | `placed-by-player: allow` |
| **AFK players** | no reward | `afk: allow` |
| **Creative mode** | no reward | `creative-rewards: true` in settings.yml |
| **The same mob paying twice** | impossible | — |
| **Breaks cancelled by protection plugins** (WorldGuard, claims, mines) | no reward | — |

## How it works

- **Spawn origin** is stored on the mob itself, so it survives chunk unloads and restarts. A mob that transforms
  keeps its origin: the small slimes of a spawner slime are still spawner mobs, and a bred villager that turns into
  a zombie villager is still a bred mob.
- **Placed blocks** are remembered in the chunk's own data (no database), only for block types that have a reward,
  so building costs nothing. Pistons move the mark with the block. If the block at that spot is later replaced by
  something else (a mine reset, water), the old mark no longer counts.
- **Grinders**: every mob with a reward keeps a tally of who damaged it. A kill where players did less than
  `min-player-damage` percent pays nothing. The same tally decides boss damage sharing.
- **AFK**: EssentialsX's `/afk` state when EssentialsX is installed (`afk.provider: auto`), otherwise players who did
  not move, look around, chat or use a command for `afk.idle-seconds` (default 300). `dcustomdrops.bypass.afk` is never
  AFK.
- Block rewards are decided after every other plugin had its say, so a break that WorldGuard, a claim or a mine plugin
  cancelled never pays.

`/cd debug` tells you which protection stopped a reward, e.g. `nothing (spawned by spawner)` or
`nothing (grinder kill: only 12% player damage)`.
