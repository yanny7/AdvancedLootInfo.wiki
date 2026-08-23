# Configuration

The configuration file lives in the standard config directory, in the `awi` folder:

```
config/awi/awi_common.json
```

It is created with defaults on first start. It is a **common** config, and nearly everything in it is read while
the data is built — so on a dedicated server it is the server's copy that decides what the clients get. The one
exception is `tooltipColors`, which is read on the client and only affects your own screen.

> Changes take effect on **restart** — the file is read once while the mod starts.

## JSON Schema

A JSON Schema is published so editors such as VS Code or IntelliJ can validate and autocomplete the file while you
type: <https://github.com/yanny7/AdvancedLootInfo/blob/master/awi_config.schema.json>

## Config version and migration

`configVersion` marks the format the file was written in (current: **1**). When AWI finds an older value, it
renames the file to `awi_common.json.bak` and writes a fresh default file — so **your edits are not migrated**,
they are preserved only in the backup. After a mod update that bumps the version, re-apply your changes on top of
the newly generated file.

## Options

| Option | Type | Default | Meaning |
|---|---|---|---|
| `configVersion` | int | current version | Format marker, see above. Do not hand-edit. |
| `tooltipColors` | object | see below | Colors of the tooltip text, values, errors and tree arrows. |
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

### `tooltipColors` — tooltip colors

Tooltip lines are drawn in four colors, all of which can be changed:

| Key | Default | What it colors |
|---|---|---|
| `text` | `gold` | Names of the rows — the key, the label, the trailing colon. |
| `value` | `aqua` | The values themselves — numbers, ranges, item and block names. |
| `error` | `red` | Values of a row that could not be read properly. |
| `branch` | `dark_gray` | The `->` arrows that draw the tree. |

Each value is either a vanilla color name (`black`, `dark_blue`, `dark_green`, `dark_aqua`, `dark_red`,
`dark_purple`, `gold`, `gray`, `dark_gray`, `blue`, `green`, `aqua`, `red`, `light_purple`, `yellow`, `white`) or a
hex color code such as `#FFAA00`. A value that is neither is ignored — that one color falls back to its default and
the log says so.

```json
{
  "tooltipColors": {
    "text": "yellow",
    "value": "white",
    "error": "dark_red",
    "branch": "#404040"
  }
}
```

Keys you leave out keep their default. This is a **client-side** setting: it changes only how the tooltips are
drawn on your own screen, never what a server sends.

### `showConfigConditionalBlocks`

Part of a feature's blocks is recovered by analysing the feature's placement code, and that analysis works per
feature *class*, not per configuration. A block that the code only places after testing the configuration it was
given therefore cannot be attributed to one configuration or the other.

The clearest case is lakes: `minecraft:lake` places ice, but only when its fluid is water. Minecraft 1.20.1 ships a
single lake feature, `lake_lava`, so listing ice there is simply wrong. Blocks of that kind are hidden by default.

Setting the option to `true` shows them everywhere the code can reach them — everything the analysis found, at the
price of blocks that are wrong for some configurations. Hidden blocks are also **not searchable**: a block that is
not shown does not make its feature turn up when you look that block up.
