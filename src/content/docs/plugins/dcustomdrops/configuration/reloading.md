---
title: "Reloading & Problems"
description: "Reloads settings.yml, messages.yml and all five drop files, and applies multiplier, AFK and coin-batching changes"
---

## `/cd reload`

Reloads `settings.yml`, `messages.yml` and all five drop files, and applies multiplier, AFK and coin-batching changes
at once. No restart needed for config changes.

```
Reloaded: 85 mobs, 24 blocks, 2 custom items in 38 ms. 0 warning(s).
```

## Nothing breaks on a typo

- A file that is **not valid YAML** (a missing quote, a bad indent) is refused as a whole and the **previous drops
  stay active**. The reload says so, and `/cd problems` shows the YAML error.
- A **single bad value** (a chance of `abc`, an unknown item) is skipped and reported; everything else loads.
- An **unknown key** (`chanse:`) is reported with a hint: `unknown setting, did you mean 'chance'?`

## `/cd problems [page]`

Everything the last load found, with the exact place:

```
⚠ mobs.yml › mobs › ZOMBIE › drops[2] › chance: chance is in percent and cannot exceed 100; using 100
⚠ mobs.yml › mobs › ZOMBEE: unknown mob 'ZOMBEE' (typo, or added in a newer Minecraft version); skipped
ℹ mobs.yml › mobs › COPPER_GOLEM: mob 'COPPER_GOLEM' does not exist on this Minecraft version; skipped
```

The same problem in many mobs (a bad value under `*`) is shown once: `mobs.yml › mobs › ZOMBIE (+79 more) › …`.
The console prints the same list on start.

## Plugin updates

A new version needs a restart. `settings.yml` and `messages.yml` get the new keys; the drop files are never changed.
