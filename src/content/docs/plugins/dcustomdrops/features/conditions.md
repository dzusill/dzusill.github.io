---
title: "Conditions"
description: "A source and every single drop or pool can have conditions:. All of them must hold."
---

A source and every single drop or pool can have `conditions:`. All of them must hold.

```yaml
conditions:
  worlds: [world, world_nether]            # or { allow: [...], deny: [...] }
  regions: { deny: [spawn, pvp-arena] }    # WorldGuard region ids
  biomes: [plains, minecraft:desert]
  permission: vip.drops
  tools: [DIAMOND_SWORD, NETHERITE_SWORD, "#minecraft:swords", custom:zombie_blade, hand]
  time: night                              # any | day | night
  min-players: 5                           # players online
```

| Condition | Notes |
| --- | --- |
| `worlds`, `regions`, `biomes` | a list means "only these"; `{ allow, deny }` for both; names are case-insensitive. A location inside several regions is denied if any of them is denied. |
| `regions` | needs WorldGuard; without it region conditions are ignored (shown in `/cd info`). |
| `permission` | the rewarded player must have it. Operators have every permission they are not denied. |
| `tools` | the item in the main hand: a material, an item tag (`#minecraft:pickaxes`), a custom item (`custom:id`, `itemsadder:…`) or `hand` for an empty hand. One match is enough. |
| `time` | the world's time: day is 0–12300 and 23850–24000. |

`/cd test` and `/cd debug` name the first condition that failed, e.g. `condition not met: permission vip.drops`.
