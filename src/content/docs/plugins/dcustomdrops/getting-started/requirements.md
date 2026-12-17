---
title: "Requirements"
description: "None of the optional plugins is ever required at start-up; each is used only when it is installed and enabled."
---

| | Version |
| --- | --- |
| Server | Paper or Spigot **1.21.1 – 26.x** (one jar for all) |
| Java | 21+ (26.x servers need Java 25) |
| DzusillCore | **1.14.6** or newer (required) |
| CleanCoins | 1.1.0 (for coin rewards) |

## Optional

| Plugin | What it adds |
| --- | --- |
| CleanCoins | Coin rewards. Without it, coin rewards are switched off with a console warning; item drops keep working. |
| PlaceholderAPI | `%dcustomdrops_...%` placeholders and PlaceholderAPI placeholders inside reward messages. |
| WorldGuard | `regions:` conditions. Without it, region conditions are ignored. |
| EssentialsX | Its `/afk` state is used for AFK detection; otherwise dCustomDrops detects idle players itself. |
| ItemsAdder, Nexo, Oraxen, MMOItems | Their items can be dropped by reference (`itemsadder:ns:id`, `nexo:id`, …). |

None of the optional plugins is ever required at start-up; each is used only when it is installed and enabled.
