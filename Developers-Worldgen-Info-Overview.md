# Worldgen Info — Overview (developers)

If your mod adds features, placement modifiers, height/int providers, block predicates, state providers, tree
placers, rule tests or structure processors, AWI cannot know how to describe them. Without a plugin it falls back
to dumping their JSON under an *Auto-detected* heading; with a plugin they render like vanilla ones.

> Up to 26.2 a *feature configuration* is the thing you describe, and one AWI does not know shows as
> *Not implemented* rather than being auto-detected. From 26.3 a feature and its configuration are one object and
> it is auto-detected like everything else.

AWI ships no compatibility shims for individual mods. The supported way to get your content displayed properly is
to ship a plugin with your mod.

This section covers the AWI-specific half only. The parts that are shared with Advanced Loot Info — the three
registration phases and the tooltip builder — are documented once:

- [Plugin Lifecycle](Developers-Plugin-Lifecycle) — `registerCommon` / `registerClient` / `registerServer`, which side
  each runs on, and when.
- [Tooltips](Developers-Tooltips) — `TooltipBuilder`, translation keys, and the two dispatch tiers.

Read both; the pages are written with ALI's names, but the mechanism is identical and lives in the same shared
library.

## Depending on AWI

AWI is published on [Modrinth](https://modrinth.com/mod/advanced-worldgen-info) and
[CurseForge](https://www.curseforge.com/minecraft/mc-mods/advanced-worldgen-info). There is no dedicated Maven
repository for it, so use one of the usual mirrors (CurseMaven or the Modrinth Maven) and depend on the jar built
for your Minecraft version and loader. Keep the dependency **optional** at runtime — your mod must still load when
AWI is absent, which means the plugin class is the only place allowed to touch AWI's API.

The API you compile against spans two jars:

- `com.yanny.awi.api` — the worldgen-specific part, from the AWI jar.
- `com.yanny.aci.api` and `com.yanny.aci.tooltip` — the shared part, from **Advanced Core Info (ACI)**, a separate
  library mod that AWI requires, published on [Modrinth](https://modrinth.com/mod/advanced-core-info) and
  [CurseForge](https://www.curseforge.com/minecraft/mc-mods/advanced-core-info). Add it as a second compile-time
  dependency, from the same mirrors.

At runtime you do not need to handle ACI separately: ACI is mandatory for AWI, so whenever AWI is present ACI is
too, and when AWI is absent your plugin class is never touched.

> On Minecraft 26.1.2 and newer, Mojang's `ResourceLocation` is called `Identifier`. API signatures on this wiki
> use the current name; substitute `ResourceLocation` on 1.21.11 and older.

## Writing the plugin class

A plugin implements `com.yanny.awi.api.IPlugin`:

```java
package com.example.mymod.awi;

import com.yanny.awi.api.AwiEntrypoint;
import com.yanny.awi.api.IClientRegistry;
import com.yanny.awi.api.ICommonRegistry;
import com.yanny.awi.api.IPlugin;
import com.yanny.awi.api.IServerRegistry;

@AwiEntrypoint
public class MyModAwiPlugin implements IPlugin {
    @Override
    public String getModId() {
        return "mymod";
    }

    @Override
    public void registerCommon(ICommonRegistry registry) {
    }

    @Override
    public void registerClient(IClientRegistry registry) {
    }

    @Override
    public void registerServer(IServerRegistry registry) {
        // the interesting part, see the Registration Reference
    }
}
```

`getModId()` is the mod ID that owns the plugin — AWI uses it to skip plugins whose mod is not loaded.

All three methods are optional overrides, and for most mods only `registerServer` has content in it.
`registerCommon` exists to declare your translation keys, `registerClient` only to register a custom node type.

## Making AWI find the plugin

Discovery differs per loader:

### Fabric — entrypoint in `fabric.mod.json`

```json
{
  "entrypoints": {
    "awi": [
      "com.example.mymod.awi.MyModAwiPlugin"
    ]
  }
}
```

### Forge / NeoForge — the `@AwiEntrypoint` annotation

Annotate the class with `@AwiEntrypoint` (as in the example above). AWI scans the mod list for it; nothing else is
needed.

Annotating the class on Fabric too is harmless, so a multi-loader plugin can carry both.

> Plugins are discovered in **unspecified order**. Never rely on running before or after another plugin — in
> particular, do not re-register a type that AWI itself registers and expect your registration to win.

## Getting help

Questions about the API, or a type you cannot get to render: [Discord](https://discord.gg/HauMDpbkNN), or an
[issue](https://github.com/yanny7/AdvancedLootInfo/issues) if it looks like a bug on AWI's side.

## Where to go next

- [Registration Reference](Developers-Worldgen-Info-Registration-Reference) — every AWI-specific registration method with an example.
- [Nodes and Widgets](Developers-Worldgen-Info-Nodes-And-Widgets) — when your content needs a custom node in the tree.
