---
title: "Multipliers & Boosters"
description: "Three things can raise rewards: a player's permission tier, the world, and a server-wide booster. They"
---

Three things can raise rewards: a player's **permission tier**, the **world**, and a server-wide **booster**. They
combine into one coin multiplier and one item multiplier.

```yaml
# settings.yml
multipliers:
  permission-tiers:
    coins: [1.25, 1.5, 2, 3]
    items: [1.25, 1.5, 2]
  worlds:
    world_nether: { coins: 1.5, items: 1.0 }
  stacking: multiply        # multiply | add | highest
  affects:
    coins: amount           # amount (more coins) | chance (coins more often)
    items: chance           # chance (items more often) | amount (bigger stacks)
  max-total: 10
```

## Permission tiers

`dcustomdrops.multiplier.coins.2` gives ×2 coins, `dcustomdrops.multiplier.items.1.5` gives ×1.5 items, for every
value listed in `permission-tiers`. The highest tier a player has wins. These permissions are not given to operators
automatically. Tiers are cached per player for a minute.

## Stacking

With a ×2 tier, a ×1.5 world and a ×3 booster:

| `stacking` | Result |
| --- | --- |
| `multiply` | 2 × 1.5 × 3 = **9** |
| `add` | 1 + 1 + 0.5 + 2 = **4.5** |
| `highest` | **3** |

`max-total` caps the result.

## Boosters

```
/cd booster start coins 2 1h
/cd booster start all 1.5 30m
/cd booster status
/cd booster stop coins
```

Durations: `90s`, `30m`, `2h`, `1d`, `1h30m`. A booster is announced to everyone, shows a boss bar with the time
left (both switchable in `settings.yml › booster`) and **survives restarts** (`boosters.yml`).
