---
title: "messages.yml"
description: "Every text the plugin sends, in MiniMessage. <prefix> expands to the prefix value. New keys are added on update;"
---

Every text the plugin sends, in MiniMessage. `<prefix>` expands to the `prefix` value. New keys are added on update;
your texts are kept.

## Reward messages

| Key | Sent when | Placeholders |
| --- | --- | --- |
| `notify.coins-actionbar` | coins were earned (action bar, summed) | `%amount%`, `%player%` |
| `notify.item` | an item dropped (chat) | `%amount%`, `%item%`, `%source%`, `%player%`, `%chance%` |
| `notify.broadcast-item` | a rare item dropped (everyone) | same |
| `notify.broadcast-coins` | a rare coin reward (everyone) | `%amount%`, `%source%`, `%player%`, `%chance%` |

These four also resolve PlaceholderAPI placeholders when PlaceholderAPI is installed. A drop's own `message:` can be
one of your own keys from this file or MiniMessage text directly.

```yaml
notify:
  coins-actionbar: "<gold>+%amount% coins</gold>"
  item: "<prefix><gray>You found <white>%amount%x %item%</white> from <white>%source%</white>.</gray>"
```

## Admin messages

`reload.*`, `problems.*`, `info.*`, `give.*`, `test.*`, `item.*`, `booster.*` (including `booster.bossbar`, the boss
bar title with `%type%`, `%multiplier%`, `%time%`), `debug.*` and `import.*` belong to the commands of the same name.
