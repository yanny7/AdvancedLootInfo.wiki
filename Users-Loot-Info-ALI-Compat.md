# ALI Compat

> This page is about **Advanced Loot Info**. For **Advanced Worldgen Info**, see
> [Worldgen Info → Overview](Users-Worldgen-Info-Overview).

**ALI Compat** is an optional add-on jar that teaches Advanced Loot Info to read loot from other mods that do not
ship support of their own. It is not needed to use Advanced Loot Info — install it only if you play with one of the
[mods listed below](#supported-mods).

## What it changes

Advanced Loot Info understands vanilla loot out of the box, and a mod can teach it its own loot by shipping a
plugin ([developer docs](Developers-Getting-Started)). Many mods do not. Their loot then shows up incomplete: a
trade missing from the villager list, a drop shown as unformatted data under "Auto-detected", a loot modifier that
never appears, an entry the tree cannot open.

ALI Compat fills those gaps from the outside. For every mod in the list below it adds some of:

| | |
|---|---|
| **loot entries** | drops the tree could not expand, e.g. a mod's own kind of "random item from a pool" |
| **functions and conditions** | readable text instead of unformatted data under "Auto-detected" |
| **ingredients** | the items a mod-added recipe ingredient actually accepts |
| **trades** | offers of the mod's traders, including entities that are not villagers |
| **mob variants** | loot listed per variant of a mob, instead of one merged list |
| **loot modifiers** | the mod's global loot modifiers, on the tables they apply to |

Mods that are not in the list are unaffected — ALI Compat does nothing for them, and installing it never changes
loot itself, only what you see.

## Installation

ALI Compat requires **Advanced Loot Info** and **Advanced Core Info** for the same Minecraft version and loader;
install those first ([Getting Started](Users-Getting-Started)). Then download ALI Compat from
[Modrinth](https://modrinth.com/mod/ali-compat) or
[CurseForge](https://www.curseforge.com/minecraft/mc-mods/ali-compat) and drop the jar into `mods/`.

Like Advanced Loot Info itself, it belongs on **both** the client and the server in multiplayer.

Nothing has to be enabled: each mod's support switches itself on when that mod is present, and stays inactive
otherwise. There is no configuration.

Support is written against one version of each mod. When the installed version has changed something ALI Compat
reads, that one piece of support switches itself off with a warning in the log, and what it covered shows as
unformatted data under "Auto-detected" again — the game keeps running and the rest of the mod's support still
works.

## Supported mods

Support is added mod by mod and Minecraft version by Minecraft version, so the lists differ — a mod supported on
one Minecraft version is not automatically supported on another. Open the version you play. ALI Compat is not released for
Minecraft 1.19.2.

The **Loaders** column names the loaders that support is built for; it says `all` unless the mod itself exists
on only some of them.

<details>
<summary><b>Minecraft 1.20.1</b> — 48 mods</summary>

| Mod | Loaders |
|---|---|
| Ad Astra | all |
| Advanced Peripherals | Forge |
| Apotheosis | Forge |
| Applied Cooking | Forge |
| Ars Nouveau | Forge |
| Artifacts | all |
| CC: Tweaked | all |
| Charm Forked | Fabric |
| Cognition | Forge |
| Deeper and Darker | all |
| Dimensional Dungeons | Forge |
| Ender IO | Forge |
| ExtraStorage | Forge |
| Farmer's Delight | all |
| Goblin Traders | all |
| GregTech CEu Modern | Forge |
| Grimoire of Gaia | Forge |
| Hybrid Aquatic | all |
| Immersive Engineering | Forge |
| Iron's Spells 'n Spellbooks | Forge |
| Kaleidoscope Cookery | all |
| Mantle | Forge |
| Mekanism | Forge |
| Moonlight | all |
| More Red | Forge |
| MoreJS | all |
| Occultism | Forge |
| Placebo | Forge |
| Porting Lib | Fabric |
| Rats | Forge |
| Refined Storage | Forge |
| Relics | Forge |
| Repurposed Structures | all |
| Ribbits | all |
| Sawmill | all |
| Snow! Real Magic! | all |
| Sophisticated Backpacks | Forge |
| Sophisticated Storage | Forge |
| Spell Engine | all |
| Supplementaries | all |
| The Aether | all |
| The Bumblezone | all |
| The Farlanders | Forge |
| The Twilight Forest | Forge |
| The Undergarden | Forge |
| VillagerConfig | Fabric |
| VillagerTradingPlus | all |
| XyCraft Machines | Forge |

</details>

<details>
<summary><b>Minecraft 1.21.1</b> — 44 mods</summary>

| Mod | Loaders |
|---|---|
| Ad Astra | Fabric, NeoForge |
| Advanced Peripherals | NeoForge |
| Apotheosis | NeoForge |
| Applied Cooking | NeoForge |
| Ars Nouveau | NeoForge |
| Artifacts | Fabric, NeoForge |
| Charm Forked | Fabric |
| Cognition | NeoForge |
| Deeper and Darker | Fabric, NeoForge |
| Dimensional Dungeons | NeoForge |
| Ender IO | NeoForge |
| ExtraStorage | NeoForge |
| Farmer's Delight | Fabric, NeoForge |
| Goblin Traders | all |
| GregTech CEu Modern | NeoForge |
| Grimoire of Gaia | NeoForge |
| Hybrid Aquatic | Fabric, NeoForge |
| Immersive Engineering | NeoForge |
| Iron's Spells 'n Spellbooks | NeoForge |
| Kaleidoscope Cookery | Fabric, NeoForge |
| Mekanism | NeoForge |
| Moonlight | Fabric, NeoForge |
| More Red | NeoForge |
| MoreJS | NeoForge |
| Occultism | NeoForge |
| Placebo | NeoForge |
| Porting Lib | Fabric |
| Refined Storage | Fabric, NeoForge |
| Relics | NeoForge |
| Repurposed Structures | Fabric, NeoForge |
| Ribbits | Fabric, NeoForge |
| Sawmill | Fabric, NeoForge |
| Snow! Real Magic! | Fabric, NeoForge |
| Sophisticated Backpacks | NeoForge |
| Sophisticated Storage | NeoForge |
| Spell Engine | Fabric, NeoForge |
| Supplementaries | Fabric, NeoForge |
| The Aether | Fabric, NeoForge |
| The Bumblezone | Fabric, NeoForge |
| The Twilight Forest | Fabric, NeoForge |
| The Undergarden | NeoForge |
| VillagerConfig | Fabric, NeoForge |
| VillagerTradingPlus | Fabric, NeoForge |
| XyCraft Machines | NeoForge |

</details>

<details>
<summary><b>Minecraft 1.21.11</b> — 9 mods</summary>

| Mod | Loaders |
|---|---|
| Artifacts | all |
| Dimensional Dungeons | NeoForge |
| Farmer's Delight | Fabric |
| Goblin Traders | all |
| More Red | NeoForge |
| Repurposed Structures | all |
| Sophisticated Backpacks | NeoForge |
| Sophisticated Storage | NeoForge |
| VillagerConfig | all |

</details>

<details>
<summary><b>Minecraft 26.1.2</b> — 23 mods</summary>

| Mod | Loaders |
|---|---|
| Apotheosis | NeoForge |
| Applied Cooking | NeoForge |
| Artifacts | all |
| Dimensional Dungeons | NeoForge |
| ExtraStorage | NeoForge |
| Farmer's Delight | Fabric |
| Goblin Traders | all |
| Grimoire of Gaia | NeoForge |
| Moonlight | all |
| More Red | NeoForge |
| Occultism | NeoForge |
| Placebo | NeoForge |
| Refined Storage | all |
| Repurposed Structures | all |
| Sawmill | all |
| Snow! Real Magic! | all |
| Sophisticated Backpacks | NeoForge |
| Sophisticated Storage | NeoForge |
| Spell Engine | all |
| The Farlanders | NeoForge |
| The Undergarden | NeoForge |
| VillagerConfig | all |
| XyCraft Machines | NeoForge |

</details>

<details>
<summary><b>Minecraft 26.2</b> — 9 mods</summary>

| Mod | Loaders |
|---|---|
| Farmer's Delight | Fabric |
| Goblin Traders | all |
| Grimoire of Gaia | NeoForge |
| Occultism | NeoForge |
| Repurposed Structures | all |
| Sophisticated Backpacks | NeoForge |
| Sophisticated Storage | NeoForge |
| Spell Engine | all |
| VillagerConfig | all |

</details>

<details>
<summary><b>Minecraft 26.3</b> — 9 mods</summary>

| Mod | Loaders |
|---|---|
| Farmer's Delight | Fabric |
| Occultism | NeoForge |
| Repurposed Structures | all |
| Snow! Real Magic! | Fabric |
| Sophisticated Backpacks | NeoForge |
| Sophisticated Storage | NeoForge |
| Spell Engine | all |
| VillagerConfig | all |
| VillagerTradingPlus | all |

</details>

<details>
<summary><b>Minecraft 26.4</b> — 2 mods</summary>

| Mod | Loaders |
|---|---|
| Snow! Real Magic! | Fabric |
| VillagerConfig | all |

</details>

## My mod is not in the list

Ask for it — [open an issue](https://github.com/yanny7/AdvancedLootInfo/issues) or say so on
[Discord](https://discord.gg/HauMDpbkNN). Useful things to include:

- the mod, its Minecraft version and loader,
- what is wrong: a missing trade, a drop shown as unformatted data, an entry that will not open, a loot modifier
  that is not listed,
- where you see it: the item, block or mob you looked up.

Mod authors do not need ALI Compat at all: loot from a mod that ships its own plugin is read directly, and that
support works on every Minecraft version the mod is built for. See [Developers](Developers-Getting-Started).
