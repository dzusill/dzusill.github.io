---
title: "Sources & Layering"
description: "A source is something that can reward a player: a mob type (mobs.yml), a block type (ores.yml) or a fishing"
---

A **source** is something that can reward a player: a mob type (`mobs.yml`), a block type (`ores.yml`) or a fishing
catch (`fishing.yml`). All three files share the same structure:

```yaml
defaults:        # settings every source in this file starts from
  ...
groups:          # named lists you can refer to as "#name"
  bosses: [WITHER, ENDER_DRAGON, WARDEN, ELDER_GUARDIAN]
mobs:            # "blocks:" in ores.yml, "catches:" in fishing.yml
  "*": { ... }           # every source
  "#bosses": { ... }     # a group
  "#minecraft:raiders": { ... }   # a Minecraft tag
  ZOMBIE: { ... }        # one source
```

Names are Bukkit names (`ZOMBIE`, `DIAMOND_ORE`) or `minecraft:` keys, case does not matter. A name that does not
exist on this Minecraft version (a 26.x mob on a 1.21.1 server) is skipped with an info line, not a warning, so one
file works on every version.

## How layers combine

```
defaults  →  "*"  →  "#group" / "#tag" entries (in file order)  →  the source itself
```

- **Sections merge key by key.** If `*` says `coins: { chance: 5, amount: 1-3 }` and `ZOMBIE` says
  `coins: { chance: 10 }`, zombies get chance 10 and amount 1-3.
- **Lists of `drops`, `pools` and `rewards` add up.** A zombie gets the drops of `*`, of every group it is in, and
  its own.
- **`inherit: false`** on a source drops the inherited lists and starts it clean.

In `ores.yml` and `fishing.yml`, `*` is used for everything that is not listed. In `mobs.yml`, `*` is expanded to
every living mob (each needs its own spawn egg).

## Source settings

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | master switch |
| `vanilla-drops` | `keep` | `clear` removes the vanilla drops of this mob or block |
| `afk` | `deny` | whether AFK players get rewards |
| `conditions` | — | see [Conditions](/plugins/dcustomdrops/features/conditions/) |
| `coins` | — | see [Coins](/plugins/dcustomdrops/features/coins/) |
| `spawn-egg` | — | mobs: chance of the mob's own spawn egg |
| `drops`, `pools`, `rewards` | — | see [Drops & Pools](/plugins/dcustomdrops/features/drops-and-pools/) |

### Mobs only

| Key | Default | Meaning |
| --- | --- | --- |
| `kill-credit` | `killer` | `killer` (last hit, also by arrow or pet), `damage-share` (everyone with enough damage), `top-damage` |
| `share` | `{ min-damage-percent: 10, coins: split }` | for `damage-share`: minimum share of player damage, and whether coins are `split` by damage or paid `each` in full |
| `sources` | natural, slime-split, other | which spawned mobs pay: `natural`, `spawner`, `trial-spawner`, `spawn-egg`, `breeding`, `dispenser`, `slime-split`, `command`, `other` |
| `min-player-damage` | `50` | percent of the damage that must come from players; `0` turns grinder protection off |
| `pet-credit` | `true` | a kill by a tamed wolf or cat counts for its owner |

### Blocks only

| Key | Default | Meaning |
| --- | --- | --- |
| `silk-touch` | `allow` | `deny`: nothing with Silk Touch, `only`: only with Silk Touch |
| `placed-by-player` | `deny` | blocks a player placed give nothing |
| `require-mature` | `true` | crops only count when fully grown |

## Example: bosses share the reward

```yaml
mobs:
  "#bosses":
    kill-credit: damage-share
    share: { min-damage-percent: 10, coins: split }
    coins: { chance: 100, amount: 100-250 }
```

Everyone who did at least 10% of the player damage gets their own roll; the coins are scaled by their share of the
damage.
