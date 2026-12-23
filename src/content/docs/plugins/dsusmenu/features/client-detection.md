---
title: "Client detection"
description: "A short moment after a player joins (client-scan.delay-ticks, 2 s), dSusMenu looks at what their client reported:"
---

A short moment after a player joins (`client-scan.delay-ticks`, 2 s), dSusMenu looks at what their client reported:

- the **client brand** (`vanilla`, `fabric`, `lunarclient`, `meteor-client`, …),
- the **plugin channels** its mods registered,
- the **protocol version** (the real one through ViaVersion),
- the **texts its mods bring** (see [Banned mods](#banned-mods)).

These are matched against the rules in [`clients.yml`](/plugins/dsusmenu/configuration/clients-and-reasons/). Each rule has a **confidence** (CONFIRMED, SUSPICIOUS or INCONCLUSIVE) and an **action**:

| Action | Effect |
| --- | --- |
| LOG | Stored in the player's profile only |
| FLAG | Also a "Client" flag that adds to the score (category `client`) |
| KICK | The player is kicked with the rule's reason |

Out of the box:

- Meteor, Wurst and LiquidBounce are **kicked** (CONFIRMED).
- A Freecam mod channel is **flagged** (SUSPICIOUS).
- Forge is **logged**.
- Common clients (vanilla, Fabric, Quilt, Lunar, Feather, Badlion, LabyMod, OptiFine) are not recorded at all.
- An unknown brand, or no brand at all, is only logged.

- SeedCrackerX, Meteor, Litematica, Xaero's Minimap and World Map, JourneyMap and VoxelMap are **kicked** when their texts or channels are found.

Notable detections also go to Discord. Staff with `dsusmenu.bypass.clientscan` are skipped.

## Banned mods

Most mods never tell the server that they are installed, but they do bring their own texts. dSusMenu asks the client to translate a few of those through a sign that only this client sees. The editor opens and closes in the same moment. A client with the mod sends the translated text back, a client without it does not.

- Mods that talk to servers also register plugin channels. Those are checked too, so Xaero's maps, JourneyMap, VoxelMap and Litematica can be found even when the client hides their texts.
- The list is `mods:` in [`clients.yml`](/plugins/dsusmenu/configuration/clients-and-reasons/#banned-mods). Add your own mods there, no update needed.
- The check runs about 2 s **after** the join, so a banned player is on the server for a moment before the kick.
- The kick screen names every banned mod that was found. Staff with `dsusmenu.alerts` get a chat alert, and it goes to Discord.
- If a menu is open, the check waits up to 15 s for it to close.
- A client that does not answer twice, or answers like one that hides its mods, is **reported to staff, not kicked** (`no-mod-answer`). A bad connection can cause this too. If it answered in part and a banned mod was in that part, the mod counts.
- Clients older than 1.19.4 (through ViaBackwards) cannot be asked. They are reported to staff the same way, and their channels are still checked.
- Needs Paper 1.21.5 or newer. Bedrock players are not asked.

### Why was a player not kicked?

Every check writes one line to the console:

```
Client check of Steve: fabric, 26.3, mod check answered, channels voicechat xaerominimap, found Xaero's Minimap - KICK
```

| `mod check` | Meaning |
| --- | --- |
| `answered` | The client answered normally. With `nothing found` it has none of the listed mods, or a mod that hides them |
| `no answer` | No complete answer after all attempts |
| `hides its mods` | It answered, but not like a normal client |
| `version too old to check` | Older than 1.19.4 |
| `not asked` | Bedrock, the check is off, or the server is older than Paper 1.21.5 |

`skipped, has dsusmenu.bypass.clientscan` means the player's permissions exempt them.

## What it can't do

All of this is what the client **says about itself**. A hacked client can send `vanilla` and register no channels. So:

- A match is evidence with a confidence, never proof.
- Nothing INCONCLUSIVE kicks or bans by default.
- A full list of installed mods is not possible without a client-side mod. Only the mods in `mods:` are looked for.
- Current Wurst and LiquidBounce keep their texts to themselves, so they are only found by their brand or channels.
- A mod without a language file, an X-ray resource pack, or a client built to hide its mods stays unseen.
- Mods such as ExploitPreventer block this check and still answer like a clean client. A listed mod that registers no channel, like SeedCrackerX, is not found then, and staff get no alert.
