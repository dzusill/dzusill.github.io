---
title: "Drops & Pools"
description: "Every entry under drops: is rolled on its own. A drop gives exactly one thing:"
---

## Drops

Every entry under `drops:` is rolled on its own. A drop gives exactly one thing:

```yaml
drops:
  - item: DIAMOND            # an item (see Custom Items for every form)
    amount: 1-2
    chance: 2.5              # percent: 100 = always, 0.5 = one in 200
  - coins: 10-20             # CleanCoins coins
    chance: 1
  - commands: ["give %player% emerald 1", "say %player% got lucky"]
    chance: 0.1
```

| Key | Meaning |
| --- | --- |
| `item` / `coins` / `commands` / `nothing` | what the drop gives (`nothing: true` only makes sense in pools) |
| `amount` | items: how many (`3`, `1-3`, `{min: 1, max: 3}`); amounts above a stack are split into stacks |
| `chance` | percent, default 100 |
| `delivery` | `ground` (default, where the mob died or the block broke) or `inventory` (full inventory: at the player's feet) |
| `conditions` | extra [conditions](/plugins/dcustomdrops/features/conditions/) for this drop |
| `looting`, `fortune` | `true` (+50% amount per level), or `{ mode: amount\|chance, per-level: 0.5 }` |
| `silk-touch` | `allow`, `deny`, `only` for this drop |
| `message` | a key from messages.yml or MiniMessage text; placeholders `%player%`, `%item%`, `%amount%`, `%source%`, `%chance%` |
| `broadcast` | announce to the whole server |
| `sound`, `particle`, `firework` | see [Notifications & Effects](/plugins/dcustomdrops/features/notifications/) |

Ground items of mobs go into the death event's own drop list, so grave and stacker plugins treat them like vanilla
drops.

### Drop defaults

`defaults.drop` is merged under every drop of the file:

```yaml
defaults:
  drop:
    delivery: inventory
```

## Pools

A pool picks entries **by weight** instead of rolling each one:

```yaml
pools:
  - chance: 20          # the pool rolls at all 20% of the time
    rolls: 1            # how many entries it picks (a range works too)
    unique: false       # true: one roll never picks the same entry twice
    entries:
      - { item: DIAMOND, weight: 1 }
      - { item: EMERALD, amount: 1-2, weight: 3 }
      - { coins: 10-20, weight: 2 }
      - { nothing: true, weight: 4 }
```

Weights 1 + 3 + 2 + 4 = 10: diamond 10%, emerald 30%, coins 20%, nothing 40% (of the 20% of rolls where the pool
fires). Entries ignore `chance`; everything else of a drop works.

## Reward bundles (`rewards.yml`)

```yaml
rewards:
  rare-loot:
    coins: { chance: 50, amount: 2 }
    drops:
      - { item: DIAMOND, chance: 0.5 }
    pools: [ ... ]
```

Add them to any source with `rewards: [rare-loot]`. Change the bundle once and every source using it changes.

## Rounding

Multipliers and Looting/Fortune can make fractions (1 coin × 1.5). dCustomDrops rounds them randomly in proportion,
so 1.5 coins pays 2 half of the time and 1 the other half: the average is exactly what you configured.
