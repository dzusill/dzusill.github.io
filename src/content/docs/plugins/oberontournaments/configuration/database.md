---
title: "database.yml and data.yml"
description: "H2 by default: one file inside the plugin folder, nothing to install. MySQL / MariaDB and PostgreSQL work"
---

## database.yml

H2 by default: one file inside the plugin folder, nothing to install. MySQL / MariaDB and PostgreSQL work
too (`type: MYSQL`, host, port, database, username, password). Tables are created at startup:

| Table | Holds |
|---|---|
| `oberontournaments_scores` | one row per tournament, period and player: score, joined / left, when the score last rose |
| `oberontournaments_payouts` | the payout ledger: one row per paid place (place 0 = "period evaluated") |
| `oberontournaments_pending` | prize actions waiting for an offline winner |
| `oberontournaments_exempt` | who held `oberontournaments.exempt` when last online |

With `enabled: false` the plugin keeps everything in memory: scores, the ledger and waiting prizes are lost
on restart, and a period ended before a restart could be paid again after it. Keep it on.

## data.yml

Written by the plugin; safe to edit while the server is stopped.

| Key | Meaning |
|---|---|
| `periods.<id>` | the period each calendar tournament last ran in (so a restart over midnight ends the missed day) |
| `closed.<id>` | a period ended early with `/tournament end` |
| `manual.<id>` | a running manual tournament: key, start, planned end |
| `pending-ends` | ended periods whose payout has not finished; retried at the next start |
