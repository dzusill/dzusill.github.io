---
title: "settings.yml"
description: "New keys from plugin updates are added automatically; your values are kept. The drop content lives in its own files"
---

New keys from plugin updates are added automatically; your values are kept. The drop content lives in its own files
and is never touched by updates.

```yaml
features:            # switch whole features off without editing the drop files
  mobs: true
  blocks: true
  crops: true
  fishing: true
  coins: true
  spawn-eggs: true

coins:
  flush-interval-ticks: 20     # coins are paid to CleanCoins in one batch per interval; 0 = every reward on its own
  max-per-reward: 100000       # safety cap for one reward after multipliers

multipliers:                   # see Multipliers & Boosters
  permission-tiers:
    coins: [1.25, 1.5, 2, 3]
    items: [1.25, 1.5, 2]
  worlds:
    world_nether: { coins: 1.0, items: 1.0 }
  stacking: multiply           # multiply | add | highest
  affects: { coins: amount, items: chance }
  max-total: 10

booster:
  bossbar: true
  bossbar-color: YELLOW        # PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE
  broadcast: true

notifications:
  actionbar-window-ticks: 30   # coins earned within this window are summed into one action bar line
  coins-actionbar: true
  item-chat: true
  rare-broadcast-below-chance: 0.1   # drops at or below this chance (percent) are announced to everyone

afk:
  provider: auto               # auto (EssentialsX if installed, else idle detection) | essentials | internal | off
  idle-seconds: 300

creative-rewards: false
debug: false                   # log every reward decision to the console
```

`multipliers.worlds` is yours: worlds you delete there do not come back with an update.
