---
title: "Migrating from CustomDrops"
description: "dCustomDrops can convert the configuration of the CustomDrops plugin (CustomDropsRevamped,"
---

dCustomDrops can convert the configuration of the CustomDrops plugin (`CustomDropsRevamped`,
`plugins/CustomDrops/config.yml`) in one command.

## Steps

1. Install dCustomDrops next to the old plugin and restart.
2. Preview the conversion, nothing is written:

   ```
   /cd import customdrops
   ```

   ```
   - 90 mobs and 3 blocks with 178 drops
   - 95 voucher drops became direct coins (1974 coins in total per hit)
   - 81 spawn eggs, 2 plain items, 0 custom items saved to custom-items.yml
   - AFK players: not rewarded (afk: deny)
   ```

3. Import:

   ```
   /cd import customdrops confirm
   ```

   `mobs.yml` and `ores.yml` are replaced (the previous ones are kept as `*.bak-<time>`), new custom items are added
   to `custom-items.yml`, and the drops reload.
4. Remove `CustomDrops.jar` and restart. From now on `/customdrops` also opens dCustomDrops.

## How things are converted

| Old CustomDrops | dCustomDrops |
| --- | --- |
| `chance: 0.01` (a fraction) | `chance: 1.0` (percent) |
| A Tweetzy **voucher** item worth N coins | a direct coin reward of N coins: no item, the balance goes up |
| The mob's own spawn egg | `spawn-egg: { chance }` |
| Another item with components | an exact snapshot in `custom-items.yml` |
| A plain item | `item: MATERIAL` |
| `effect: true`, colour and shape | `firework: { colors, shape }` |
| `spawnerDrops` / `eggDrops` / `placedDrops` off | the defaults (spawner, egg and placed blocks give nothing) |
| `afkDrops: false` | `afk: deny` |
| `checkPermission`, `checkItemUsed`, `checkSilkTouch`, Looting/Fortune modifiers | `conditions.permission`, `conditions.tools`, `silk-touch`, `looting` / `fortune` |

Old blocks get `silk-touch: allow`, because the old plugin paid regardless of Silk Touch.

Conditions the old plugin had and dCustomDrops does not (mob name, maximum players) are listed as warnings in the
preview.

## What changes for players

- Coins arrive in the balance at once instead of as a voucher to click.
- Mob grinders (mobs that took most of their damage from falling, lava or cramming) give nothing: see
  [Anti-Farm Protection](/plugins/dcustomdrops/features/anti-farm/).
