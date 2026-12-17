---
title: "Installation"
description: "Restart the server. Do not use /reload or PlugMan: replacing plugins under a running Paper server breaks class"
---

## 1. Drop in the jars

```
plugins/
├── DzusillCore.jar      <- required framework, 1.14.6 or newer
├── dCustomDrops.jar
└── CleanCoins.jar       <- for coin rewards (you probably have it already)
```

## 2. Restart

Restart the server. Do not use `/reload` or PlugMan: replacing plugins under a running Paper server breaks class
loading.

On start the console says which coin path is in use:

```
[dCustomDrops] Loaded drops for 85 mobs, 24 blocks (…), 4 catches (+ *), 2 custom items in 40 ms.
[dCustomDrops] Coins are paid through CleanCoins 1.1.0.
```

## 3. Check

Run `/cd info`. It shows the coin provider (`CleanCoins (API, bulk save)`), how many sources are loaded, the AFK
source, whether WorldGuard regions are active, running boosters and every integration with its version.

Then run `/cd problems`: it lists anything in the drop files that could not be read, with the exact place.

## Files created on first start

`settings.yml`, `messages.yml`, `mobs.yml`, `ores.yml`, `fishing.yml`, `custom-items.yml`, `rewards.yml` and, once a
booster runs, `boosters.yml`. The five drop files ship with commented examples and are yours from then on: plugin
updates never change them.

Coming from the old CustomDrops plugin? See [Migrating from CustomDrops](/plugins/dcustomdrops/getting-started/migrating-from-customdrops/) before you
start editing.
