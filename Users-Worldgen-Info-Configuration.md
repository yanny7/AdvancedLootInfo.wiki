# Configuration

The configuration file lives in the standard config directory, in the `awi` folder:

```
config/awi/awi_common.json
```

It is created with defaults on first start. It is a **common** config, and everything in it is read while the data
is built — so on a dedicated server it is the server's copy that decides what the clients get.

> Changes take effect on **restart** — the file is read once while the mod starts.

## Config version and migration

`configVersion` marks the format the file was written in (current: **1**). When AWI finds an older value, it
renames the file to `awi_common.json.bak` and writes a fresh default file — so **your edits are not migrated**,
they are preserved only in the backup. After a mod update that bumps the version, re-apply your changes on top of
the newly generated file.

## Options

| Option | Type | Default | Meaning |
|---|---|---|---|
| `configVersion` | int | current version | Format marker, see above. Do not hand-edit. |
| `logMoreStatistics` | boolean | `false` | Logs extra statistics about the scan: time per dimension and biome, cache hits, how many distinct surface rules were involved, and which dimension cost the most. Debug aid. |
| `showInGameNames` | boolean | `true` | `true` shows translated names of blocks/fluids/features; `false` shows raw IDs (`minecraft:coal_ore`). |
| `showConfigConditionalBlocks` | boolean | `false` | Shows blocks that a feature's code only places depending on the configuration it was given. See below. |

There is no equivalent of Advanced Loot Info's category system: worldgen registries are enumerated exhaustively,
so there is nothing to declare, filter or hide.

### Example

```json
{
  "configVersion": 1,
  "logMoreStatistics": true,
  "showInGameNames": false
}
```

Every field is optional — anything you leave out falls back to its default.

### `showConfigConditionalBlocks`

Part of a feature's blocks is recovered by analysing the feature's placement code, and that analysis works per
feature *class*, not per configuration. A block that the code only places after testing the configuration it was
given therefore cannot be attributed to one configuration or the other.

The clearest case is lakes: `minecraft:lake` places ice, but only when its fluid is water. Minecraft 1.20.1 ships a
single lake feature, `lake_lava`, so listing ice there is simply wrong. Blocks of that kind are hidden by default.

Setting the option to `true` shows them everywhere the code can reach them — everything the analysis found, at the
price of blocks that are wrong for some configurations. Hidden blocks are also **not searchable**: a block that is
not shown does not make its feature turn up when you look that block up.
