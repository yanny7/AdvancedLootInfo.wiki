# Global Loot Modifiers

**Forge and NeoForge only.** Global loot modifiers (GLM) are datapack files that add, replace or remove drops
across many loot tables at once — they are the usual way mods add "every ore also drops X" style behaviour.

ALI reads the loaded global loot modifiers and folds them into the loot tree, so a drop that only exists because of
a GLM still shows up on the block or mob it applies to, marked as coming from a modifier.

## What you see

- The extra entries appear in the loot tree of every table the modifier matches.
- The modifier's own conditions (which loot tables it applies to, what state the block is in, which tool was
  used, …) are shown like ordinary conditions, so you can tell when the extra drop actually happens.
- If ALI does not recognise the modifier, it is still shown — as its raw data under an **Auto-detected** heading
  (see [Interface](../Interface)).

## Limits

- Fabric has no equivalent datapack mechanism, so there is nothing to read there. Mods that add loot on Fabric in
  their own way have to tell ALI about it themselves — that is up to the mod author
  ([developer docs](../../Developers/Loot-Info/Global-Loot-Modifiers)).
- A properly worded description of a modded modifier — instead of the raw data — requires that mod to add support
  for ALI. See [Developers → Global Loot Modifiers](../../Developers/Loot-Info/Global-Loot-Modifiers).
