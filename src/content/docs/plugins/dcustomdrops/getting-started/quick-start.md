---
title: "Quick Start"
description: "Five minutes from install to your first custom reward."
---

Five minutes from install to your first custom reward.

## 1. Coins for every mob

`mobs.yml`:

```yaml
mobs:
  "*":
    coins:
      chance: 5        # percent
      amount: 1-3
```

`/cd reload`, kill a zombie a few times, watch the action bar: `+2 coins`.

## 2. Turn coins off for one mob

```yaml
  VILLAGER:
    coins:
      enabled: false
```

## 3. Coins for diamonds, more with Fortune

`ores.yml`:

```yaml
blocks:
  "#minecraft:diamond_ores":
    coins:
      chance: 15
      amount: 5-10
      fortune: { mode: amount, per-level: 0.5 }
```

## 4. A rare custom sword

Hold the item in your hand and run `/cd item save zombie_blade`, then in `mobs.yml`:

```yaml
  ZOMBIE:
    drops:
      - item: custom:zombie_blade
        chance: 0.1
        delivery: inventory
        broadcast: true
        firework: lime:burst
```

## 5. Check before you go live

```
/cd test mob ZOMBIE 10000
```

simulates 10,000 kills with your permissions, world and held tool and prints how often each reward came out. Nothing
is given. `/cd debug` then shows, for your own real kills, why a reward did or did not happen.
