---
title: "clients.yml and reasons.yml"
description: "The rules for client detection. Each rule under rules: has:"
---

## clients.yml

The rules for [client detection](/plugins/dsusmenu/features/client-detection/). Each rule under `rules:` has:

| Key | What it does |
| --- | --- |
| `match.brand` | Regex against the client brand (case-insensitive) |
| `match.channels` | List of regexes against the plugin channels the client registered |
| `match.protocol` | `[min, max]` protocol numbers, `-1` = open end |
| `confidence` | `CONFIRMED`, `SUSPICIOUS` or `INCONCLUSIVE` |
| `action` | `LOG`, `FLAG` (adds a client flag to the score) or `KICK` |
| `reason` | Kick message (MiniMessage), also shown in the profile |

A rule matches when any of its `match` entries matches. If several rules match, the strongest action wins. For example:

```yaml
rules:
  meteor:
    match:
      brand: meteor
      channels: ['^meteor']
    confidence: CONFIRMED
    action: KICK
    reason: '<red>Prohibited client (Meteor).'
```

### Banned mods

Each entry under `mods:` is one mod, found by the texts it brings or the plugin channels it registers:

| Key | What it does |
| --- | --- |
| `name` | Shown to the player and to staff |
| `keys` | Translation keys of the mod, exactly as in its file (capital letters matter) |
| `min-matches` | How many of the keys the client must know (default 1) |
| `channels` | Regexes against its plugin channels. One match is enough, `min-matches` does not apply. `[]` = do not look at them |
| `action` | `KICK` (default), `FLAG` or `LOG` |
| `confidence` | As above (default `CONFIRMED`) |
| `reason` | Own kick message. Without it `mod-kick-message` is used |

```yaml
mods:
  seedcrackerx:
    name: SeedCrackerX
    keys: [finder.buriedTreasures, finder.desertTemples, tmachine.lookingForPillarSeed]
    min-matches: 2
    action: KICK
```

To add a mod:

1. Open the mod's jar as a zip and open `assets/<mod>/lang/en_us.json`.
2. Copy one to three keys, the part left of the colon. Choose keys with a short text that contain the mod's name.
3. If the keys are generic, like SeedCrackerX's, use more of them and raise `min-matches`.
4. If the mod talks to servers, add its channel too, like `channels: ['^xaerominimap:']`. The console line `Client check of <player>` shows the channels a client registered.
5. Run `/sus reload`. Players are checked the next time they join.

To allow a mod, delete its entry or set `action: LOG`.

The rest of the file:

| Key | What it does |
| --- | --- |
| `known-brands` | Regexes of normal brands. A player with one of these brands and no matching rule is not recorded at all |
| `unknown-brand` | `confidence` / `action` / `reason` for a brand that matches neither a rule nor `known-brands` (default: LOG) |
| `no-brand` | Same, for a client that sent no brand at all (default: LOG) |
| `mod-kick-message` | Kick screen for a banned mod. `{mod}` = every banned mod that was found |
| `no-mod-answer` | `confidence` / `action` / `reason` for a client that does not answer the mod check, hides its mods, or is older than 1.19.4 (default: LOG with a staff alert) |

Timing is in `config.yml`: `client-scan.mod-check` (`enabled`, `timeout-ticks`, `attempts`).

Rules and mods you delete stay deleted, and so do their `match` entries. A broken regex is reported in the console and that entry is skipped.

## reasons.yml

The presets offered in the action menus. **Custom…** always lets staff type their own, unless you set `custom-allowed: false`.

```yaml
reasons:
  kick: [Investigation in progress, Suspicious client, Please rejoin]
  ban:  [Cheating (Kill Aura), Cheating (Reach), …, Prohibited client]
  mute: [Spam, Toxicity, Advertising]
durations: [1h, 6h, 1d, 3d, 7d, 30d, permanent]
custom-allowed: true
```

`permanent` stands for a permanent ban or mute. Every other entry is a duration, like `12h` or `1d12h`.
