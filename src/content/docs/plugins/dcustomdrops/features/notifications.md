---
title: "Notifications & Effects"
description: "All texts are in messages.yml (notify.) and accept MiniMessage, %player%, %item%, %amount%, %source%,"
---

## What players see

| Reward | Shown as | Setting (`settings.yml › notifications`) |
| --- | --- | --- |
| Coins | one action bar line adding up everything earned in a short window: `+25 coins` | `coins-actionbar`, `actionbar-window-ticks` (default 30) |
| Items | a chat line: `You found 1x Zombie Blade from Zombie.` | `item-chat` |
| Rare drops | a message to the whole server | `rare-broadcast-below-chance` (default 0.1%) or `broadcast: true` on the drop |
| A drop's own `message:` | that message instead of the default | — |

All texts are in `messages.yml` (`notify.*`) and accept MiniMessage, `%player%`, `%item%`, `%amount%`, `%source%`,
`%chance%` and, when PlaceholderAPI is installed, any PlaceholderAPI placeholder.

## Effects per drop

```yaml
drops:
  - item: NETHER_STAR
    chance: 0.05
    sound: entity.player.levelup              # or { name: ..., volume: 1, pitch: 1.2 }
    particle: happy_villager                  # or { type: ..., count: 20 }
    firework: gold:star                       # or { colors: [gold, "#ff8800"], shape: star, flicker: true }
```

- **Sounds** use Minecraft sound keys and are played to the rewarded player.
- **Particles** that need extra data (colour, block) cannot be used here; the file check says so.
- **Fireworks** burst at the drop location and never hurt anyone. Shapes: `ball`, `ball-large`, `star`, `burst`,
  `creeper`; colours by name (`lime`, `aqua`, …) or hex.

Effects can also be grouped under `effects:`.
