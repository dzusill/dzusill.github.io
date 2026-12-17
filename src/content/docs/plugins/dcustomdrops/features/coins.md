---
title: "Coins (CleanCoins)"
description: "Coin rewards go straight into the player's CleanCoins balance. dCustomDrops has no currency of its own and never"
---

Coin rewards go straight into the player's **CleanCoins** balance. dCustomDrops has no currency of its own and never
changes balances through placeholders.

## Configuring coins

On any source:

```yaml
coins:
  chance: 5          # percent
  amount: 1-3
  # enabled: false   # no coins from this source, even if "*" or a group gives some
```

`coins: 10` is short for "always 10". Coins can also be a normal drop or a pool entry (`- coins: 10-20`), so one
source can have several coin rewards with different chances. `coins.max-per-reward` in `settings.yml` caps a single
reward after multipliers.

## How coins reach CleanCoins

CleanCoins writes its whole `saves.yml` to disk on every deposit; with thousands of players that takes 10–30 ms
each time. Paying every kill separately would make a busy server stutter, so dCustomDrops:

1. **shows the coins at once** (action bar: `+25 coins`),
2. adds up what each player earned during `coins.flush-interval-ticks` (default 20 ticks = 1 second),
3. writes everything into CleanCoins **with one save** per second (2,000 rewards from 100 players: about 30 ms),
4. pays immediately when a player leaves, when CleanCoins is being disabled and on shutdown.

So the balance shown by `/coins` follows within about a second. A crash (not a normal stop) can lose at most one
interval of coins. `flush-interval-ticks: 0` pays every reward on its own.

The single save uses CleanCoins' own loaded data and its own save method; dCustomDrops checks at start-up that
CleanCoins still works that way. If a CleanCoins update changes it, dCustomDrops switches to CleanCoins' public
`addCoins` per player (spread over several ticks so it never freezes one), and if even that changed, to the
`/coins give` command. `/cd info` shows which path is active:

| `/cd info` says | Meaning |
| --- | --- |
| `CleanCoins (API, bulk save)` | normal: one save per second |
| `CleanCoins (API)` | public API per player |
| `CleanCoins (/coins give fallback)` | the API changed; coins of offline players wait until they join |
| `none (CleanCoins not installed)` | coin rewards are off; item drops still work |

If CleanCoins is missing or disabled, coin rewards are not rolled at all and the console says so once.
