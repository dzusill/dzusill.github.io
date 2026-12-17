---
title: "Commands & Permissions"
description: "/dcustomdrops, short /cd. /customdrops works too once the old CustomDrops plugin is removed."
---

`/dcustomdrops`, short `/cd`. `/customdrops` works too once the old CustomDrops plugin is removed.

| Command | Permission | What it does |
| --- | --- | --- |
| `/cd info [player]` | `dcustomdrops.admin.info` | version, coin provider and queue, loaded sources, AFK source, WorldGuard, boosters, integrations; for a player: multipliers, CleanCoins balance, AFK state |
| `/cd reload` | `dcustomdrops.admin.reload` | reload every file ([Reloading](/plugins/dcustomdrops/configuration/reloading/)) |
| `/cd problems [page]` | `dcustomdrops.admin.reload` | what the last load found, with exact places |
| `/cd give <player> <item> [amount]` | `dcustomdrops.admin.give` | give a custom item (`id`) or any reference (`DIAMOND`, `itemsadder:ns:id`, …) |
| `/cd test <mob\|block\|fish> <name> [rolls]` | `dcustomdrops.admin.test` | simulate a source (default 1,000 rolls, max 100,000) with your permissions, world, tool and multipliers; gives nothing |
| `/cd test <mob\|block\|fish> <name> give` | `dcustomdrops.admin.test` | roll once for real and deliver it to you, with the full trace |
| `/cd item save <id>` | `dcustomdrops.admin.item` | save the item in your hand to custom-items.yml |
| `/cd item list` | `dcustomdrops.admin.item` | list the custom items |
| `/cd booster start <coins\|items\|all> <multiplier> <duration>` | `dcustomdrops.admin.booster` | start a server-wide booster |
| `/cd booster stop <coins\|items\|all>`, `/cd booster status` | `dcustomdrops.admin.booster` | stop / show boosters |
| `/cd debug` | `dcustomdrops.admin.debug` | toggle: see why each of your own kills, breaks and catches paid or not |
| `/cd import customdrops [confirm]` | `dcustomdrops.admin.import` | convert the old CustomDrops config ([Migrating](/plugins/dcustomdrops/getting-started/migrating-from-customdrops/)) |

## Permissions

| Permission | Default | Meaning |
| --- | --- | --- |
| `dcustomdrops.admin.*` | op | every admin command |
| `dcustomdrops.multiplier.coins.<x>` | nobody | coin multiplier tier, `<x>` one of `multipliers.permission-tiers.coins` (e.g. `…coins.2`) |
| `dcustomdrops.multiplier.items.<x>` | nobody | item multiplier tier |
| `dcustomdrops.bypass.afk` | nobody | never counted as AFK |

Tier permissions are registered as "nobody by default", so operators do not get the highest multiplier
automatically.
