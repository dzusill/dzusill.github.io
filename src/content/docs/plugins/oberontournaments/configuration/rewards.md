---
title: "rewards.yml"
description: "Named prize sets that any tournament can use by name."
---

Named prize sets that any tournament can use by name.

```yaml
sets:
  weekly-champion:
    display: "<#F11800>$100,000 <#AAAAAA>+ <white>5x Crate Key"
    actions:
      - "command: eco give %player% 100000"
      - "join-command: crates givekey %player% koth-crate 5"
      - "broadcast: <prefix><white>%player%</white> is this week's %tournament% champion!"
      - "message: <prefix><#39B54A>You won <white>%tournament%</white>!"
    note: "First place of a weekly tournament."
```

| Key | Meaning |
|---|---|
| `display` | one line in menus, Bedrock forms and the winners broadcast |
| `actions` | what the winner gets — see [action types](/plugins/oberontournaments/features/prizes/#action-types) |
| `note` | free text for you; ignored by the plugin |

The shipped sets — `daily-champion`, `daily-runner-up`, `daily-third`, `weekly-champion`,
`weekly-runner-up`, `weekly-third`, `monthly-champion`, `top-ten`, `event-winner` — are **placeholders**
until the final prize list is set: the amounts and the crate id `koth-crate` are stand-ins.

`chance` and `min-score` are set where a set is used (the tournament's `rewards` entry), not in the set
itself, so one set can be certain in one tournament and a lottery in another — see
[prizes](/plugins/oberontournaments/features/prizes/#chance-and-minimum-score-per-entry).

A set you delete stays deleted after updates. A tournament that names a missing set loads anyway and
warns in the console; that place then pays only its own `actions`.
