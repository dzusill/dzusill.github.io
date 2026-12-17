---
title: "Placeholders"
description: "With PlaceholderAPI installed:"
---

With PlaceholderAPI installed:

| Placeholder | Value |
| --- | --- |
| `%dcustomdrops_booster_coins%` | running coin booster multiplier, `1` when none |
| `%dcustomdrops_booster_items%` | running item booster multiplier, `1` when none |
| `%dcustomdrops_booster_coins_time%` | time left of the coin booster (`1h 05m`), empty when none |
| `%dcustomdrops_booster_items_time%` | time left of the item booster, empty when none |
| `%dcustomdrops_multiplier_coins%` | the player's combined coin multiplier where they stand (tier × world × booster) |
| `%dcustomdrops_multiplier_items%` | the player's combined item multiplier |
| `%dcustomdrops_session_coins%` | coins the player earned from dCustomDrops since joining |

Reward messages (`notify.*` in messages.yml) also resolve any other PlaceholderAPI placeholder, e.g.
`%cleancoins_coins_formatted%`.
