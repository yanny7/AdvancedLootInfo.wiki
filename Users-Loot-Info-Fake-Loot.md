# Fake Loot (visual loot tables)

**Fake loot** exists to display drops that the game hardcodes and that therefore have no loot table of their own —
the Nether Star from the Wither, mob equipment drops, and similar cases.

## How it works

A fake loot table is never used by the game to generate items. It is read by ALI and merged into the loot
information shown in the viewer:

- if the block or entity **already has** a loot table, the fake entries are **merged into** it,
- if it has **no** loot table, the fake table is used to build the loot info **from scratch**.

Because it is a datapack file, it is reloaded with `/reload` like any other datapack content.

## Location

Place the JSON in your datapack (or mod's data folder) at:

```
data/<modid>/fake_loot/<type>/<name>.json
```

- `<type>` — usually `blocks` or `entities`, but any path a mod uses works.
- `<name>` — the ID of the object you want the loot shown for.

## Example — Wither dropping a Nether Star

`data/minecraft/fake_loot/entities/wither.json`:

```json
{
  "pools": [
    {
      "rolls": 1.0,
      "bonus_rolls": 0.0,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "minecraft:nether_star"
        }
      ]
    }
  ]
}
```

## Example — extra drop for a modded block

`data/examplepack/fake_loot/blocks/examplemod/machine.json` describes what
`examplemod:machine` should additionally show:

```json
{
  "pools": [
    {
      "rolls": 1.0,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "examplemod:machine_core",
          "conditions": [
            {
              "condition": "minecraft:random_chance",
              "chance": 0.5
            }
          ]
        }
      ]
    }
  ]
}
```

The file format is an ordinary loot table, so conditions, functions and number providers all work and are rendered
exactly like the real thing.

## Notes

- All **vanilla** hardcoded drops are already shipped with the mod; you only need this for your own content or for
  a mod that does not ship its own.
- Fake loot is display-only. It changes nothing in the game — if the entries do not match what the game really
  does, the viewer will simply be wrong.
- A block that only drops itself is normally hidden (`hideDefaultBlockLoot`, see
  [Configuration](Users-Loot-Info-Configuration)); adding fake loot to it makes it show up again.
