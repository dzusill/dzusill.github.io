---
title: "Menus, Bedrock forms, messages and sounds"
description: "Two menus."
---

## gui.yml

Two menus.

**`hub`** (`/tournament`) — every tournament. A tournament sits in its file's `icon.slot`, or in the next
free slot of `auto-slots`, in the order `hub.sort` picks:

| `hub.sort` | Order of tournaments without a fixed slot |
|---|---|
| `ORDER` (default) | each file's `sort-order` (lower first), then file name — file-name order when no file sets `sort-order` |
| `STATUS` | running, then waiting / ended, then not running, then disabled |
| `TIME_LEFT` | running ones ending soonest first, then the others starting soonest first |
| `NAME` | tournament name A-Z, colours ignored |

Ties always fall back to `sort-order`, then the file name. A file with `hidden-when-inactive: true` is
left out of the hub (and the Bedrock hub form) while it is not running.

The item (material, glow, model data) comes from the file; name and lore come from `hub.tournament`,
unless the file's `icon` has its own `name` / `lore` (same placeholders). `{state_info}` is replaced by
the lines of `hub.state-info.<state>` (`active`, `ended`, `idle`, `waiting`, `disabled`; a gui.yml without
`waiting` uses the `ended` lines). Tournaments you are in glow (`joined-glow`). Buttons: `info`, `close`.

**`detail`** (click a tournament) — `info` (description, status, time left, players, minimum score),
`me` (your place and score), the top 10 in `top-slots` (`top-entry` / `top-empty`), one item per prize
bracket in `reward-slots` (`reward-entry`), `join` / `leave` (with `join.unavailable` when it is not
running), `back`, `close`. A tournament that is not running shows its last results until the next round.

Tournament placeholders in both menus: `{name} {id} {status} {time_left} {next_start} {objective}
{schedule} {entrants} {score} {rank} {joined} {min_score} {max_score} {min_entrants} {max_entrants}
{leader} {leader_score} {player}`. The same placeholders work in the `entry.*` messages
(`entry.full` uses `{max_entrants}`).

Items take `material` (or `head:<name>`), `slot`/`slots`, `name`, `lore`, `amount`, `custom-model-data`,
`glow`, `flags`, `sound`. Any item under `items` with a name the menu does not know is a decoration.
Menus are take-only: nothing can be put in or taken out.

## Bedrock forms

With Floodgate installed and `bedrock.forms: true`, Bedrock players get native forms: a button per
tournament (`forms.hub.button`), then the tournament's text — status, your place, top 10, prizes — with
Join / Leave and Back. Every text is in `messages.yml` under `forms`. If a form cannot be sent, the chest
menu opens instead.

## messages.yml

Every text a player reads, in MiniMessage. `<prefix>` expands to the prefix; an empty text sends
nothing. Sections: `help`, `entry`, `top`, `start`, `end`, `points`, `remove`, `announce`, `score`,
`text` (words used inside other texts), `status`, `objectives`, `schedules`, `placeholders`, `forms`.
New in 1.1.0: `entry.full`, `entry.no-rejoin`, `announce.not-enough-entrants`, `text.prize-separator`,
`text.prize-all`, `text.prize-participation`, `status.waiting`, `schedules.interval` (added to an existing
file on the next start).

## sounds.yml

Aliases: `click` (menu buttons), `start`, `warning`, `end` (to everyone online), `overtaken`. Any sound
key the server knows, with `volume` and `pitch`; a blank `sound` silences that alias. A tournament file
can pick another alias or sound key per event (`sound.start` ...), see
[per-tournament overrides](/plugins/oberontournaments/features/announcements/#per-tournament-overrides).
