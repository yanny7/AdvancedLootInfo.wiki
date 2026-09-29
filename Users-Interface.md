# Interface

> This page is about loot. The worldgen tree is described in
> [Worldgen Info → Interface](Users-Worldgen-Info-Interface).

Loot is shown as a **tree**. The root is the loot table (or the trade), below it are pools, and below those the
individual entries. Branch lines connect a parent to its children, so a nested structure stays readable.

## Reading the tree

- **Item slot** — one concrete result. Hovering it shows the full tooltip for that entry.
- **Chance** — entries are ordered by descending chance, so the most likely drops come first.
- **Count** — a single number or a range. A range appears when the loot table rolls a number provider (uniform,
  binomial, …), or when a conditional count modifier can widen it.
- **Composite entries** — alternatives (first match wins), groups and sequences keep their own sub-branch, because
  which of their children actually drops depends on the conditions inside them.

## Tooltips

The tooltip of an entry lists, in this order:

1. what the entry produces,
2. its **modifiers** (count, enchantments, NBT/data components, smelting, …) — loot functions, shown under
   `Modifiers:`,
3. its **predicates** (random chance, block state, killer entity, tool used, …) — loot conditions, shown under
   `Predicates:`,
4. extra drops coming from outside the table — see [Global Loot Modifiers](Users-Loot-Info-Global-Loot-Modifiers).

### Advanced tooltip

Some rows are only relevant when you want the exact math. They are hidden until Minecraft's own **advanced
tooltips** option is enabled (`F3 + H`).

In EMI and REI the change takes effect immediately, without reopening or reloading anything.

### Long tooltips

A tooltip taller than the screen is cut to fit and gets a thin scrollbar on its right edge. Scroll it with the
**mouse wheel** while it is shown; the more lines fit on the screen, the more lines one step moves. It starts from
the top again once you hover something else.

### Tooltip colors

The colors of the tooltip lines — names, values, errors and the `->` tree arrows — can be changed with
`tooltipColors` in the [configuration](Users-Loot-Info-Configuration). It is a client-side setting, so it changes only your own
screen.

### Enum values

Values that come from a fixed set of choices — an equipment slot, a dye color, an attribute operation — are shown
as readable English (`Main Hand`, `Multiply Total`) rather than as the internal constant (`MAINHAND`,
`MULTIPLY_TOTAL`).

They go through ordinary translation keys, so a resource pack can translate them. The key is
`ali.enum.<group>.<value>`, all lowercase — `ali.enum.equipment_slot.mainhand`,
`ali.enum.attribute_operation.multiply_total`. A value with no translation falls back to the internal constant, so
nothing ever goes missing.

Values added by another mod use the same scheme, but the `<group>` part is derived from that mod's own class name
unless the mod chose one itself.

### "Auto-detected" rows

If a mod adds something ALI does not recognise — its own drop condition, its own way of modifying an item — ALI
does not give up on it. It shows the raw data of that thing under an **Auto-detected** heading. The information is
correct, just unformatted. A properly worded description has to come from the mod that added it
([developer docs](Developers-Getting-Started)).

## Item slot highlight

Items that only drop under some condition get a **colored slot background**, so you can tell "always drops" from
"drops only if …" at a glance. Plain chance (and a couple of conditions that are almost always true, like
surviving an explosion) do not color the slot, because nearly everything would be colored then. Which conditions
are ignored can be changed — see `ignoredPredicateConditions` in the [configuration](Users-Loot-Info-Configuration).

## Mob spawns

A mob's loot entry carries a small icon in its top-right corner when the mob spawns naturally. Hovering it lists
where, under `Spawns:`, one `Dimension:` per dimension it spawns in:

- a spawn that applies to **every** biome of the dimension is shown directly under the dimension,
- otherwise the biomes are listed — `+ biome` for the ones the mob spawns in, or, when it spawns in most of them,
  `- biome` for the ones it does not,
- `Structure:` lines are spawns that belong to a structure (a witch hut, a nether fortress) rather than to a biome.
  Structures in which the mob spawns the same way are listed one below another and share the spawn details under
  the last of them.

Each spawn states its **Category** (`monster`, `creature`, `water_creature`, …), its **Weight** against the other mobs of
that category, the **Group size** it spawns in, and — where the biome sets one — its **Spawn cost** (charge and
budget), which limits how densely the mob can spawn.

Mobs that spawn but drop nothing have no loot entry, so they are not listed unless `showEntitiesWithoutLoot` is on
in the [configuration](Users-Loot-Info-Configuration).

## Trades

Trades are grouped by trader and by level. Each level shows the trades a trader of that level can offer.

A trader is a villager profession, the wandering trader, or any trading entity a mod registers — modded traders
appear next to the vanilla ones, under the entity's own name.

The top of each trader's entry shows:

- the trader's **spawn egg** in front of its name, when the trader has one. Looking up a spawn egg lists that
  mob's trades next to its drops; every villager profession uses the villager's spawn egg, so it lists all of them.
- the trader's **entity ID** in the tooltip of its name, such as `minecraft:villager` or
  `supplementaries:red_merchant`.
- the **job site** blocks of a villager profession on the next row, and below them the items the villager
  **accepts** — the ones it picks up from the ground. Long lists continue on further rows.

Level and pool badges carry a tooltip note telling you how many trades are randomly picked from that group. From
26.1.2 on that number comes from the trade set itself and can be a range; it is never higher than the number of
trades in the group, because a trader offers all of them once the group is that small. A group the trader offers
only sometimes also shows its chance there.

## Hidden items

If your viewer hides an item (EMI/JEI/REI item hiding), ALI reacts to it: hiding an item removes only that item
from the displayed loot, the rest of the loot table stays visible.
