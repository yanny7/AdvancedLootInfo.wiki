# LootJS

[LootJS](https://www.curseforge.com/minecraft/mc-mods/lootjs) lets pack authors modify loot with KubeJS scripts.
ALI ships an optional module that reads those script-driven modifications and shows them in the loot tree, so a
drop added, replaced or removed by a script is visible in the viewer instead of silently missing.

## Availability

The LootJS module is built for these Minecraft versions and loaders (see also the table on [Home](Home)):

| Minecraft | Loaders |
|---|---|
| 1.19.2 | Fabric, Forge |
| 1.20.1 | Fabric, Forge |
| 1.21.1 | NeoForge |
| 26.1.2 | NeoForge |

Nothing needs to be configured: install LootJS and ALI, and the script changes appear on their own. If you need it on
another version or loader, [open an issue](https://github.com/yanny7/AdvancedLootInfo/issues).

LootJS is the only third-party mod integration kept in ALI itself — every other mod is expected to ship its own
[plugin](Developers-Getting-Started) or be covered by the optional [ALI Compat](Users-Loot-Info-ALI-Compat) add-on.

## What is shown

- Loot **added** by a script appears in the tree of the affected block, entity or loot table, attributed to the
  modification.
- Loot **removed** or made conditional by a script is reflected as well, so an entry that a script deletes does not
  keep showing as a guaranteed drop. A drop a script replaces or removes only under a condition or a random chance
  keeps the rest of its chance, see [Interface](Users-Interface#reading-the-tree). On 1.21.1 and 26.1.2 a replacement with conditions of its own removes the drop whenever they fail, and the replacement's chance includes them; on 1.19.2 and 1.20.1 the drop stays as it was. On 1.21.1 and 26.1.2 a replacement that keeps the original count stops at one stack of the replacement, as LootJS does.
- On 1.21.1 and 26.1.2, loot a script adds as a group, a sequence, alternatives or a tag shows every item that drops with its own chance, since LootJS adds all of them rather than picking one.
- On 1.19.2 and 1.20.1, loot a script picks at random from a tag, a mod (`@modid`) or a list of items shows the chance of the pick and, as `Chance per item`, the chance of each item. A tag stays one tag slot; any other choice is one slot cycling through every item it can pick.
- Loot a script adds with `pool(...)` rolled more than once — a group on 1.19.2 and 1.20.1, a loot pool on 1.21.1 and 26.1.2 — or, on 1.19.2 and 1.20.1, picks several times with `addWeightedLoot`, shows its chance and average over every roll, like the drops of a loot pool. `addWeightedLoot` can pick the same entry more than once even with duplicates disallowed, since LootJS never tells two picked stacks apart.
- LootJS's own conditions and actions get proper tooltips, the same way vanilla conditions and functions do.
- Loot functions of a modification, such as `limitCount`, appear on every drop LootJS applies them to — the table's own drops as well as the ones the modification added, replaced or modified — and the shown count includes them.
- Side effects of a modification — experience drops, explosions and lightning strikes — appear as modifiers on the
  loot the modification adds after them, with their values (the amount of experience; the explosion's radius, what
  it does to blocks and whether it starts fires; whether the lightning hurts the entity).

The scope of a script modification (per block, per entity, per table, per type) is respected — a modification that
only applies to one table does not leak into others.

## What cannot be shown

Some LootJS features take a **JavaScript function** that only runs at the moment loot actually drops. There is
nothing to read there ahead of time — the answer exists only while a specific player breaks a specific block, so
ALI cannot describe what such a rule does. These entries are still listed by name, marked as "detail not
available", so you at least know that an extra condition or change is in play.

At the time of writing, this affects:

| LootJS call | What it is |
|---|---|
| `matchEntityCustom` | condition checking the entity with a script function |
| `matchAttackerCustom` | condition checking the attacker |
| `matchDirectAttackerCustom` | condition checking the direct attacker |
| `matchPlayerCustom` | condition checking the player |
| `blockEntity` (callback form) | condition checking the block entity |
| `customAction` | free-form action run while the loot drops |
| `modifyLoot` | callback that rewrites each matching item |
| `playerAction` | action run on the player |

Everything else — biome, dimension, structure, light level, equipment slot, distance, item filters, added and
removed items, and so on — is displayed normally. LootJS may add more script-driven calls over time; the rule of
thumb is that anything whose behaviour lives in a script function cannot be shown, while anything described by
values can.
