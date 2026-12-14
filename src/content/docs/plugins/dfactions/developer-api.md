---
title: "Developer API: Territory Access"
description: "Since 1.4.0, dFactions publishes TerritoryAccessApi on Bukkit's services manager. It lets"
---

Since **1.4.0**, dFactions publishes `TerritoryAccessApi` on Bukkit's services manager. It lets
another plugin ask the same question dFactions asks before a chest or door opens in claimed land:
*may this player use things here?* The first user is the spawner addon, which protects spawners
in claims and logs war raids.

The package `me.dzusill.dfactions.api.territory` uses only JDK and Bukkit types. It has no
Adventure and no database models, so you can compile against it with every transitive dependency
excluded.

## Dependency

```xml
<dependency>
    <groupId>me.dzusill</groupId>
    <artifactId>dfactions</artifactId>
    <version>1.4.0</version>
    <scope>provided</scope>
    <exclusions>
        <exclusion>
            <groupId>*</groupId>
            <artifactId>*</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

Add `softdepend: [dFactions]` (or `depend`) to your `plugin.yml`.

## Getting the provider

```java
RegisteredServiceProvider<TerritoryAccessApi> rsp =
    Bukkit.getServicesManager().getRegistration(TerritoryAccessApi.class);
TerritoryAccessApi api = rsp == null ? null : rsp.getProvider();
```

The provider is replaced on every `/fa reload` and removed when dFactions disables. **Look it up
on each use; don't cache it.** If it is missing, fail closed.

## Methods

| Method | What it does |
|---|---|
| `AccessResult check(Player, Location)` | The access verdict for the location's chunk, plus the claim owner and the player's faction ids. |
| `boolean wgSyncWouldUnlockBreak(Player, Block)` | Whether WorldGuard-sync mode would un-cancel a WG-denied break here. Always `false` when WG-sync is off. |
| `Optional<String> factionName(String factionId)` | Display name of a faction. |
| `Optional<String> factionOf(UUID player)` | The faction a player (online or not) belongs to. Reads the database on the calling thread. |
| `boolean anyClaimIn(String world, int minChunkX, int minChunkZ, int maxChunkX, int maxChunkZ)` | Whether any chunk in the inclusive range is claimed (system zones included). `true` on a lookup error (fails closed). For rare checks, not per-tick listeners. |
| `void forEachOnlineMember(String factionId, Consumer<Player>)` | Looks up members off the main thread, then runs the action on each online member's own thread (region thread on Folia). |
| `void recordAudit(String factionId, UUID actor, SpawnerAuditAction, String detail)` | Queues an entry for the faction's `/f audit` log. Written asynchronously in batches, never on the calling thread. |

Call `check` and `wgSyncWouldUnlockBreak` from the thread that owns the location (the main
thread on Paper). Decisions are cached for one second per player and chunk. The cache is cleared
on claim, unclaim, war start and end, join, leave, disband, relation changes and `/fa bypass`.

## Verdicts

| Verdict | Meaning | dFactions' own rule |
|---|---|---|
| `BYPASS` | Player has `factions.bypass` | allow |
| `OVERRIDE` | Admin override (`/fa bypass`) is on | allow |
| `WILDERNESS` | Unclaimed chunk | allow |
| `SYSTEM_ZONE` | Safezone or Warzone | deny (you may choose otherwise) |
| `OWN` | The player's own faction's claim | allow |
| `ACTIVE_WAR` | Player's faction is at **active** war with the owner | allow |
| `DENY_NO_FACTION` | Claimed chunk, player has no faction | deny |
| `DENY_OUTSIDER` | Any other faction: allies, war preparation, cooldown | deny |
| `DENY_ERROR` | Lookup failed | deny |

`Verdict.isDeny()` is `true` for the three `DENY_*` values.

## Audit actions

`SpawnerAuditAction.LOOT` and `MINE` are stored as `spawner-raid-loot` and `spawner-raid-mine`.
They appear in the Activity Log menu and can be filtered with `/f audit --action=spawner-raid-loot`.

## Extension providers (claim restrictions, protection overrides)

Package `me.dzusill.dfactions.api.extension` (JDK and Bukkit types only) lets another plugin plug
rules into dFactions at runtime. Register in your `onEnable`, unregister in `onDisable`:

```java
FactionsExtensions.registerClaimRestriction(this, (world, chunkX, chunkZ) ->
    nearMyArena(world, chunkX, chunkZ) ? Optional.of("<gray>too close to the arena") : Optional.empty());
FactionsExtensions.registerProtectionOverride(this, location -> insideMyArena(location));
// onDisable
FactionsExtensions.unregisterAll(this);
```

Providers are static, so they survive `/fa reload`. Providers of a disabled plugin are ignored. A
provider that throws is logged and treated as "no opinion". With nothing registered both hooks are
no-ops. Both are called on the main thread and must be cheap (no chunk loads, no I/O).

**`ClaimRestriction`** — return a MiniMessage reason to refuse claiming a chunk. Asked on
`/f claim` (and the claim GUI / auto-claim), on the chunk `/f create` auto-claims, and on TeamsAPI
claims. Admin claims (`/fa claim`, safezone, warzone) and predefined faction seeds are not
restricted. The player sees `claim.restricted` / `create.restricted` with `{reason}`.

**`ProtectionOverride`** — return `true` for a location where dFactions' combat protection is off
(a full-PvP arena). Checked at the **victim's** location. Inside such a place dFactions skips:

| Rule | Inside an override |
|---|---|
| Home-turf protection (safe in your own claim) | off |
| Level-gap block (`factions.pvp.level-gap-block`) | off |
| War PvP lock | off |
| Safezone no-PvP, claim owner's `pvp` flag | off |
| Same-faction friendly fire (`friendly-fire` flag) | **stays** |
| Build, container, entity, explosion, fire, liquid, piston protection of claimed land | **stays** (an override never opens a base) |
| Purchased shields | unaffected (they only block war declarations) |
