# Advanced Loot Info — Wiki

**Advanced Loot Info (ALI)** is an EMI/JEI/REI plugin that shows detailed information about loot tables and
villager trades: what drops, how much, with what chance, and under which conditions.

This wiki is split into two parts:

- **[Users](Users/Getting-Started)** — installing the mod, reading the UI, configuring categories, adding your own
  loot information from a datapack.
- **[Developers](Developers/Getting-Started)** — the plugin API for mod authors who want their own loot entries,
  conditions, functions or loot modifiers displayed correctly.

## What this wiki covers

The wiki describes the **current** version of the mod, across **all supported Minecraft versions at once**.
Anything that differs between Minecraft versions — because vanilla itself differs there — is marked inline, for
example:

> On Minecraft 1.20.1 the condition is called `minecraft:random_chance_with_looting`; newer versions call it
> `minecraft:random_chance_with_enchanted_bonus`.

If you run an older build of the mod and something described here is missing, update it and check the
[changelog](https://github.com/yanny7/AdvancedLootInfo/blob/master/ali/CHANGELOG.md).

## Supported Minecraft versions

| Minecraft | Loaders | Recipe viewers | LootJS |
|---|---|---|---|
| 1.20.1 | Fabric, Forge | JEI, REI, EMI | yes |
| 1.21.1 | Fabric, Forge, NeoForge | JEI, REI, EMI | yes |
| 1.21.11 | Fabric, NeoForge | JEI, REI | no |
| 26.1.2 | Fabric, NeoForge | JEI, REI | no |
| 26.2 | Fabric, NeoForge | JEI, REI | no |

Every loader/viewer combination listed in a row is built for that Minecraft version. If one you need is missing —
including a viewer or loader not listed at all — [open an issue](https://github.com/yanny7/AdvancedLootInfo/issues)
or ask on [Discord](https://discord.gg/HauMDpbkNN), and it can be added. Versions not listed here are no longer
maintained. Forge is being phased out on newer versions; NeoForge does not exist before 1.21.1.

Only one recipe viewer is required. ALI itself is installed on both client and server; on a dedicated server it is
the server that scans the loot tables and sends the result to the client (see [Troubleshooting](Users/Troubleshooting)).

ALI also requires **Advanced Core Info (ACI)**, the shared library it is built on. It is a separate, mandatory jar
for every Minecraft version and loader in the table above, and one copy covers both ALI and AWI. Download it from
[Modrinth](https://modrinth.com/mod/advanced-core-info) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/advanced-core-info).

## Where to start

| I want to… | Page |
|---|---|
| install the mod and see loot in my viewer | [Getting Started](Users/Getting-Started) |
| understand the loot tree and tooltips | [Interface](Users/Interface) |
| change categories, hide loot, tune the scan | [Configuration](Users/Loot-Info/Configuration) |
| show drops the game hardcodes (e.g. Wither → Nether Star) | [Fake Loot](Users/Loot-Info/Fake-Loot) |
| make my own mod's loot display properly | [Developers → Getting Started](Developers/Getting-Started) |

## Links

- Download ACI (required library): [Modrinth](https://modrinth.com/mod/advanced-core-info) ·
  [CurseForge](https://www.curseforge.com/minecraft/mc-mods/advanced-core-info)
- Download ALI (Advanced Loot Info): [Modrinth](https://modrinth.com/mod/advanced-loot-info) ·
  [CurseForge](https://www.curseforge.com/minecraft/mc-mods/advanced-loot-info)
- Download AWI (Advanced Worldgen Info): [Modrinth](https://modrinth.com/mod/advanced-worldgen-info) ·
  [CurseForge](https://www.curseforge.com/minecraft/mc-mods/advanced-worldgen-info)
- Source: <https://github.com/yanny7/AdvancedLootInfo>
- Bugs and requests: <https://github.com/yanny7/AdvancedLootInfo/issues>
- Chat and support: [Discord](https://discord.gg/HauMDpbkNN)
