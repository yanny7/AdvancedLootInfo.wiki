# Fake Loot (Visual Loot Tables)

The **Fake Loot** system is designed to display hardcoded info otherwise unavailable (Nether Star drop from Wither etc.)

## Overview

Unlike standard Minecraft loot tables, **Fake Loot** tables aren't used by the game to generate items in the world.
Instead, they are intercepted by the mod to augment or create loot entries in UI.

- If a block or entity already has loot table, the **Fake Loot** entries will be merged into existing loot info
- If a block or entity doesn't have a loot table, the **Fake Loot** table will be used to generate the loot info from scratch

## Location

To add **Fake Loot**, place your JSON loot table within your data pack using the following directory structure:

`data/<modid>/fake_loot/<type>/<name>.json`
- `<type>`: Typically `blocks` or `entities`, but can be any path used by mods
- `<name>`: The identifier matching the object you want to display loot for

## Example

If you want to show **Wither** to drop **Nether Star**, you would create `data/minecraft/fake_loot/entities/wither.json`

```json
{
  "pools": [
    {
      "bonus_rolls": 0.0,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "minecraft:nether_star"
        }
      ],
      "rolls": 1.0
    }
  ]
}
```

### Note

All vanilla hardcoded mob drops are already included