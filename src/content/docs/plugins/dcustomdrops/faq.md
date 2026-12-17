---
title: "FAQ & Troubleshooting"
description: "A mob pays nothing."
---

**A mob pays nothing.**
Run `/cd debug` and kill it again; the reason is printed: spawned by a spawner, a grinder kill, AFK, a condition, or
simply a missed chance. `/cd test mob <NAME>` shows the odds with your tool and permissions.

**A mined ore paid nothing.**
It was placed by a player, it was mined with Silk Touch (`silk-touch: deny`), or another plugin cancelled the break.
`/cd debug` names which.

**The coins show in the action bar but the balance is a second behind.**
That is the batching that keeps CleanCoins from slowing the server down; see [Coins](/plugins/dcustomdrops/features/coins/).

**`/cd info` says `none (CleanCoins not installed)`.**
CleanCoins is missing or failed to enable. Coin rewards are off until it runs; item drops work.

**An ItemsAdder / Nexo / Oraxen / MMOItems item does not drop.**
Its plugin must be installed and have loaded its items. `/cd give <you> itemsadder:ns:id` tells you whether the item
can be made.

**I changed a file and nothing happened.**
`/cd reload`. If the reload says a file is not valid YAML, the previous drops are still active: fix the line shown by
`/cd problems`.

**Do my old CustomDrops vouchers still work?**
Yes. Vouchers players already have are handled by the Vouchers plugin as before. New coin drops go straight into the
balance.

**Players with mob farms get no coins now.**
Grinder protection: a mob that took most of its damage from falling, lava or cramming pays nothing. Lower or switch
it off per mob or for all mobs with `min-player-damage` (0 = off).

**Can I give different rewards in different worlds or regions?**
Yes, with `conditions: { worlds: [...] }` or `conditions: { regions: { deny: [...] } }` on a source or a single drop,
and `multipliers.worlds` for a per-world multiplier.

**Does it need a database?**
No. Everything is in the YAML files, the mobs' and chunks' own data, and CleanCoins.
