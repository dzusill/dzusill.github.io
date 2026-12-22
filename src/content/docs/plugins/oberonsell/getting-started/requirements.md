---
title: "Requirements"
description: "Spigot and CraftBukkit are not supported. OberonSell uses Paper's runtime command registration and"
---

## Server

| | |
|---|---|
| Software | Paper, Purpur or Folia **1.21+** |
| Java | **21** or newer |

Spigot and CraftBukkit are not supported. OberonSell uses Paper's runtime command registration and
Adventure text, neither of which exists on plain Spigot.

## OberonCore (DzusillCore)

**Required.** OberonSell is a plugin *on* the framework, not a copy of it — the core jar must sit in
`plugins/` next to it. Without it the server refuses to enable OberonSell and logs
`Unknown/missing dependency: OberonCore`.

## Vault

**Also required, and a hard dependency.** With no economy provider there is nothing to pay players with, so
the plugin logs an error and disables itself rather than pretending to work:

```
[OberonSell] Vault economy not found — OberonSell needs one to pay players. Disabling.
```

Install Vault plus any Vault-compatible economy (EssentialsX Economy, CMI, and so on) and restart.

## ProtocolLib

**Required for [worth lore](/plugins/oberonsell/features/worth-lore/), nothing else.** Worth lore has exactly one way of
working — it decorates the copy of an item sent to the client, so the item on the server is never modified
— and that needs ProtocolLib. There is no fallback to drop back to. Without it installed, worth lore logs
why and shows nothing; every other part of the plugin — selling, pricing, every menu and command — runs
exactly the same.

```
[OberonSell] worth-lore.enabled is true but ProtocolLib is not installed. Worth lore has no fallback and
needs it — install ProtocolLib, or set worth-lore.enabled: false to stop seeing this.
```

`/oberonsell doctor` reports the same thing. With ProtocolLib present, startup instead logs:

```
[OberonSell] Worth lore is sent per player through ProtocolLib; items are never modified.
```

The prices-GUI search prompt (sign or dialog, see [`search.input`](/plugins/oberonsell/configuration/config/#search))
does not need ProtocolLib since 1.2.0 — it uses Paper's own API. Only worth lore requires ProtocolLib.

## Optional

| | What it adds |
|---|---|
| **LuckPerms** | `oberonsell.selltop.exempt` also applies to offline players — see [Keeping staff off the board](/plugins/oberonsell/features/sell-leaderboard/#keeping-staff-off-the-board). Any permission plugin works; without LuckPerms the node is read only while the player is online |
| **PlaceholderAPI** | All `%oberonsell_*%` [placeholders](/plugins/oberonsell/placeholders/). Without it the plugin works fine — they just aren't registered |
| **MMOItems / Oraxen / Nexo / ItemsAdder** | Readable price keys for their items. Not dependencies — see below |
| **SmartSpawner** | Its spawner sales count toward `/selltop` and the leaderboard placeholders — see [Sell Leaderboard](/plugins/oberonsell/features/sell-leaderboard/#smartspawner-sales). Tested against 1.9.0 |

### About custom-item plugins

MMOItems, Oraxen, Nexo and ItemsAdder need **nothing installed on our side** and are not dependencies —
they are soft dependencies for load order only. Each writes its item id into the item's persistent data,
which plain Bukkit can read. See [Custom Items](/plugins/oberonsell/features/custom-items/).

## What it does *not* need

- **A price feed.** Prices come from [`prices.yml`](/plugins/oberonsell/configuration/prices/) alone, and it ships with
  the full migrated table already in it. Nothing external supplies or moves a price.
- **A database.** Storage is YAML only — there is no SQLite or MySQL backend yet. Player records live in
  `playerdata.yml`.
- **A permissions plugin** — not required, though you will want one for the
  `oberonsell.multiplier.<value>` rank perks.
