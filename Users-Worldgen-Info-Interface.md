# Interface

A biome entry is shown as a **tree**. The root is the biome, below it are the generation steps, below those the
features placed in that step, and below those the blocks each feature can place. Branch lines connect a parent to
its children.

```
Biome
├─ Base Terrain            the blocks the terrain itself is made of
├─ Underground Ores        one node per generation step that has features
│  ├─ ore_coal_upper       one node per placed feature
│  │  ├─ [coal_ore]        one slot per block the feature can place
│  │  └─ [deepslate_coal_ore]
│  └─ …
└─ Vegetation Decoration
```

## Base terrain

The first node of every biome. It lists the blocks the dimension's surface rules place for that biome, plus the
generator's default block and fluid (stone and water in the overworld) — see
[Overview](Users-Worldgen-Info-Overview#how-the-base-terrain-is-worked-out) for how they are found.

Each block's tooltip says *where* it sits:

| Line | Meaning |
|---|---|
| **Depth Below Surface** | it is placed at that depth under the surface, wherever the surface happens to be |
| **Absolute Y** | it is placed in that fixed Y range |
| **Layers At Y** | it forms bands, listed as the Y ranges those bands occupy |
| **Placement: Underwater / On Land** | it is only placed below, or only above, the water level |
| **Placement: On Ceiling** | it is placed on the underside of an overhang, not on a floor |

A block with no water or ceiling line is placed either way.

## Generation steps

Below the base terrain, the features are grouped by Minecraft's own generation steps, in the order the game runs
them: *Raw Generation*, *Lakes*, *Local Modifications*, *Underground Structures*, *Surface Structures*,
*Strongholds*, *Underground Ores*, *Underground Decoration*, *Fluid Springs*, *Vegetation Decoration*, *Top Layer
Modifications*. Steps a biome does not use are not shown.

## Placed features

Each feature node carries the numbers that answer "how much of this do I get":

| Line | Meaning |
|---|---|
| **Attempts Per Chunk** | how often the game *tries* to place the feature in a chunk — not how many blocks come out of it. A distribution name (Uniform, Trapezoid, …) is added when the count is a range. |
| **Chance** | the probability that an attempt actually runs, in percent. Several rarity filters compound into one number. |
| **Height** | the vertical band the attempt is placed in |

A missing line means "no modifier of that kind": no count is one attempt, no chance is 100%.

Below the feature are the blocks it can place, one slot each.

## Tooltips

The full detail — the configured feature and its whole configuration, and every placement modifier of the feature
— is hidden until Minecraft's own **advanced tooltips** option is enabled (`F3 + H`). In EMI and REI the change
takes effect immediately, without reopening or reloading anything.

### Tooltip colors

The colors of the tooltip lines — names, values, errors and the `->` tree arrows — can be changed with
`tooltipColors` in the [configuration](Users-Worldgen-Info-Configuration). It is a client-side setting, so it changes only your own
screen.

### "Auto-detected" rows

If a mod adds a placement modifier, height provider, block predicate, state provider (and so on) that AWI does not
recognise, AWI does not drop it: it shows the raw data of that thing under an **Auto-detected** heading. The
information is correct, just unformatted. A properly worded description has to come from the mod that added it
([developer docs](Developers-Worldgen-Info-Overview)).

A feature configuration AWI does not know shows as *Not implemented* instead; its blocks are still collected and
displayed.

## Block slots

- A slot that stands for a **block tag** cycles through the tag's members and is named after the tag. Warm ocean's
  coral, for instance, is three tag slots rather than twenty-one block slots.
- A block with no item form is drawn as a **3D model** (fire, kelp plant, tall seagrass); a block that is really
  a fluid is drawn as that fluid.
- If your viewer hides a block (EMI/JEI/REI item hiding), AWI reacts to it: the block disappears from the feature,
  a tag slot loses just that member, and a feature that has nothing visible left is removed.

## Searching

Looking up a block in the viewer finds every biome that can generate it. A tag slot's members count individually,
so looking up `tube_coral_block` finds warm ocean even though the slot is named after the tag.
