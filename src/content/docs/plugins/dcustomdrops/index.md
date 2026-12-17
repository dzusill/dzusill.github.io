---
title: "dCustomDrops"
description: "dCustomDrops gives players rewards for killing mobs, mining blocks, harvesting crops and fishing: CleanCoins"
---

**dCustomDrops** gives players rewards for killing mobs, mining blocks, harvesting crops and fishing: **CleanCoins
coins**, spawn eggs and fully custom items. Every mob, ore, block, crop and catch is configured on its own, in plain
YAML, with chances in percent and amounts as ranges.

It is built on [DzusillCore](https://github.com/dzusill/DzusillCore) and runs on Paper and Spigot from 1.21.1 to 26.x
with a single jar.

---

## What it does

- **Coins straight into CleanCoins.** No second currency, no voucher items, no placeholder tricks: rewards go into
  the player's CleanCoins balance through CleanCoins' own API.
- **Every source, individually.** Any mob, any block (ores, stone, logs, crops), any fishing catch. As many drops per
  source as you like, weighted pools, reusable reward bundles.
- **Custom items.** Name, lore, enchantments, attributes, model data, PDC; or the vanilla `/give` component syntax;
  or an exact copy of the item in your hand (`/cd item save`); or items from ItemsAdder, Nexo, Oraxen and MMOItems.
- **Conditions.** World, WorldGuard region, biome, permission, tool, time of day, online players.
- **Anti-farm built in.** Spawner, spawn-egg and breeding mobs, player-placed blocks, mob grinders, AFK players and
  creative mode get nothing unless you allow it.
- **Multipliers and boosters.** Permission tiers, per world, server-wide timed boosters with a boss bar.
- **Fast.** One map lookup per event when nothing is configured; coins are batched into one CleanCoins save per second.

## Files at a glance

| File | Holds | Plugin updates |
| --- | --- | --- |
| `settings.yml` | features, coin batching, multipliers, boosters, notifications, AFK | new keys added, your values kept |
| `messages.yml` | every text | new keys added |
| `mobs.yml` | mob rewards | never touched |
| `ores.yml` | block rewards (ores, stone, logs, crops, any block) | never touched |
| `fishing.yml` | fishing rewards | never touched |
| `custom-items.yml` | custom items | never touched (`/cd item save` appends) |
| `rewards.yml` | reusable reward bundles | never touched |

## A taste

```yaml
# mobs.yml
mobs:
  "*":                      # every mob
    coins: { chance: 5, amount: 1-3 }
    spawn-egg: { chance: 0.5 }
  ZOMBIE:
    drops:
      - item: custom:zombie_blade
        chance: 0.1
        delivery: inventory
        broadcast: true
```

Next: [Requirements](/plugins/dcustomdrops/getting-started/requirements/) → [Installation](/plugins/dcustomdrops/getting-started/installation/) →
[Quick Start](/plugins/dcustomdrops/getting-started/quick-start/).
