---
title: "Integrations"
description: "dFactions integrates with many popular plugins. Every integration is optional — the plugin"
---

dFactions integrates with many popular plugins. **Every integration is optional** — the plugin
starts and runs correctly with none installed. Each hook detects its provider at startup and
disables itself gracefully if absent. Toggles live under `integrations:` in `config.yml`.

## Vault (economy)

```yaml
integrations: { vault: true }
```

Enables faction create/claim costs, bank, tax, interest, shield purchases and warp costs. Install
[Vault](https://www.spigotmc.org/resources/vault.34315/) + an economy plugin (e.g. EssentialsX
Economy). Without it, money features no-op.

## PlaceholderAPI

```yaml
integrations: { placeholderapi: true }
```

Registers the `dfactions` expansion — see [Placeholders](/plugins/dfactions/placeholders/).

## WorldGuard & WorldEdit

```yaml
integrations:
  worldguard: true
  worldguard-sync-regions: false   # restart required when toggling
```

With `worldguard-sync-regions: true`, faction claims are mirrored as WorldGuard
`ProtectedCuboidRegion`s so WG handles block protection natively.

## EssentialsX

```yaml
integrations: { essentialsx: { enabled: false } }
```

When enabled, `/f home` teleports through EssentialsX, which applies its own teleport cooldown and
can still refuse the teleport. The stand-still warmup before `/f home` and `/f warp` is dFactions'
own (`factions.<home|warp>.warmup-seconds`) and runs first; EssentialsX does not add a second delay
on top of it.

## dynmap

```yaml
integrations: { dynmap: true }
```

Renders faction territory on your dynmap web map.

## LWC / LWCX

```yaml
integrations:
  lwc:
    enabled: true
    require-build-rights-to-create: true
    remove-if-no-build-rights: true
    remove-on-claim-change: true
```

Coordinates chest/door protections with faction build rights.

## ChestSort / dChestSort

```yaml
integrations:
  chestsort:
    enabled: true
```

Makes `/f chest` sortable with ChestSort or dChestSort (sort on open and the ChestSort hotkeys); the
sorted order is saved when the chest closes. dFactions marks the team chest through
`ChestSortAPI.setSortable`, which both plugins ship. Read-only chest views are never sorted. No-op
when neither plugin is installed.

## Phalanx Discord bridge

Posts faction events to the phalanx-mono web API as structured JSON, which builds the Discord
message and delivers it via the Phalanx bot — message formatting lives server-side, not in this
config.

```yaml
integrations:
  phalanx:
    enabled: false
    api-url: "https://your-phalanx-host"
    api-key: "your-bot-api-key"
    tenant-slug: "default"
    event-path: "/api/v1/factions/event"
    events:
      faction-lifecycle: true   # create, disband, level-up, prestige
      relations: true           # mutual ally/truce established, enemy declared
      wars: true                # declared, started, ended
      bank: true                # deposits/withdrawals at or above the threshold below
    bank-milestone-threshold: 50000.0
```

The `events.*` toggles are purely a client-side courtesy to skip pointless HTTP calls for
categories you don't want announced — whether an event actually posts to Discord (and to which
channel) is controlled server-side in phalanx-mono. On each enabled event, the plugin sends an
async `POST` to `{api-url}{event-path}` with `Authorization: Bearer <api-key>` and
`X-Tenant-Slug: <tenant-slug>`. The receiving endpoint must exist on your phalanx-mono deployment.

### Statistics event stream

The same credentials also carry the [statistics platform](/plugins/dfactions/features/statistics/) — season
leaderboards, player and faction profiles and the skill ranking. **Opt-in and off by default.**

```yaml
integrations:
  phalanx:
    stats:
      enabled: false
      event-path: "/api/v1/factions/stat-events"
      push-interval-seconds: 30
      batch-size: 500
      max-backoff-seconds: 900
      request-timeout-seconds: 15
      accept-leaderboard-mirror: true
      stale-after-minutes: 60
```

Batches of raw observations are `POST`ed to `{api-url}{event-path}` with the same
`Authorization: Bearer <api-key>` and `X-Tenant-Slug: <tenant-slug>` headers as above, plus an
`X-Batch-Uid` used for deduplication. Delivery is at-least-once — a batch whose response was lost
is re-sent with identical event ids — so the receiving side deduplicates and a repeat is a normal,
silent outcome.

The response may carry a leaderboard mirror, which is applied to `ranked_rating` and
`ranked_position`. That mirror contains **only a position and a rating**: no weight, no reason and
no flag, because a player who could tell their results had been discounted would simply adjust
until they stopped being discounted.

Turning this off does not stop recording. The local log fills either way and resumes from its
watermark once re-enabled, so nothing from the meantime is lost. If the API is unreachable, events
accumulate locally and nothing else on the server is affected.

See [The Statistics Website](/plugins/dfactions/website-statistics/) for the read endpoints and what the site shows.

## TeamsAPI

If present, dFactions exposes its faction/member/relation data through TeamsAPI adapters for other
plugins. Internal behavior never *requires* TeamsAPI — it's purely an outward bridge.

## Ez-suite

`softdepend` / `loadbefore` are declared for EzEconomy, EzCountdown, EzShops, EzAuction, EzRTP and
EzClean so load order is correct when present. None are required.
