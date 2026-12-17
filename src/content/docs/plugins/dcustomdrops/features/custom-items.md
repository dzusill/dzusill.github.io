---
title: "Custom Items"
description: "Items are defined in custom-items.yml and used as item: custom:<id> in any drop, or given with"
---

Items are defined in `custom-items.yml` and used as `item: custom:<id>` in any drop, or given with
`/cd give <player> <id>`. A drop can also define an item inline or reference another plugin directly.

## Four ways to define an item

### 1. Structured

```yaml
items:
  zombie_blade:
    material: IRON_SWORD
    name: "<gradient:#6fcf3a:#2e7d32>Zombie Blade</gradient>"
    lore:
      - "<gray>Torn from the hands of the horde."
    enchantments: { sharpness: 3, unbreaking: 2 }
    attributes:
      - { attribute: attack_damage, amount: 2, operation: add_number, slot: mainhand }
    unbreakable: true
    custom-model-data: 1001
    item-model: myserver:zombie_blade      # 1.21.2+
    flags: [HIDE_ATTRIBUTES]
    pdc: { "myserver:tier": epic }
    glint: true
    max-stack-size: 1
    damage: 10
    color: "#ff8800"                       # leather armour
```

- `name` and `lore` use MiniMessage (`<gold>`, `<gradient:…>`, `<#ff8800>`) or `&` colour codes. Text is not italic
  unless you make it so.
- Attribute names work in both the old (`generic.attack_damage`) and the new (`attack_damage`) spelling; operations
  `add_number`, `add_scalar`, `multiply_scalar_1` (or `add_value`, `add_multiplied_base`, `add_multiplied_total`);
  slots `mainhand`, `offhand`, `hand`, `head`, `chest`, `legs`, `feet`, `armor`, `any`.
- `spawn-egg: ZOMBIE` instead of `material` makes that mob's spawn egg.
- A property this server version cannot apply is skipped with a warning; the rest of the item still works.

### 2. Vanilla components

```yaml
  lucky_egg:
    components: 'minecraft:chicken_spawn_egg[minecraft:custom_name="Lucky Egg",minecraft:enchantment_glint_override=true]'
```

The same syntax as `/give`, so everything Minecraft supports on your version works.

### 3. Snapshot of a real item

Hold the item and run:

```
/cd item save boss_helmet
```

The exact item, with every component, all NBT/PDC and items from other plugins, is appended to `custom-items.yml`
(your comments stay). Snapshots are upgraded automatically on newer Minecraft versions; a snapshot saved on a newer
version than the server runs cannot be read and is reported.

### 4. Another plugin's item

```yaml
  ruby:
    ref: itemsadder:myserver:ruby
```

| Plugin | Reference |
| --- | --- |
| ItemsAdder | `itemsadder:namespace:id` |
| Nexo | `nexo:id` |
| Oraxen | `oraxen:id` |
| MMOItems | `mmoitems:TYPE:ID` |

The item is asked from the plugin on every drop, so it is always the plugin's current version. If the plugin is
missing or has not loaded its items yet, the drop is skipped (never dropped as air) and `/cd give` tells you why.

## Inline in a drop

```yaml
drops:
  - item: itemsadder:myserver:ruby
  - item: { material: GOLD_INGOT, name: "<gold>Bounty" }
```

`/cd item list` lists every custom item.
