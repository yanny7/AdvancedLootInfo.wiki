# Example — a custom node

A complete, minimal plugin that gives a loot entry of your own mod its own node in the loot tree — the server half
that is built and sent, and the client half that draws it. Works on every loader. The reference behind every step
is [Nodes and Widgets](Developers-Loot-Info-Nodes-And-Widgets) and
[Registration Reference → registerEntry](Developers-Loot-Info-Registration-Reference#registerentry); this page only
puts the pieces together.

A node of your own is rarely needed for a single item — an entry that drops one item or tag builds ALI's `ItemNode`
and is done. The usual reason is a **composite entry**: one that holds other entries and decides how they drop, and
whose rule the tree should show. That is the case below.

## The entry

Say your mod has an entry that drops all of its children, several times over:

```java
package com.example.mymod.loot;

public class RepeatEntry extends CompositeEntryBase {
    // type, serializer / codec, constructor and compose() as usual
    private final int times;

    public int getTimes() { return times; }
    public List<LootPoolEntryContainer> getChildren() { return List.of(children); }
    public List<LootItemCondition> getConditions() { return List.of(conditions); }
}
```

`children` and `conditions` are inherited, as arrays on 1.20.1 and as `List`s from 1.21.1 on (there use
`List.copyOf`). Because it extends vanilla's `CompositeEntryBase`, ALI already knows its weight and its children —
that is enough for the loot table to be scanned and for references inside it to be followed. Only the node is
missing: without one, the entry is shown as an unsupported entry, with nothing more than its JSON.

An entry that does **not** extend `CompositeEntryBase` registers the two itself, with
[`registerEntryWeight` and `registerEntryChildren`](Developers-Loot-Info-Registration-Reference).

## Step 1 — the dependency and the translation keys

Compile against ALI and ACI and keep both **optional** at runtime, as described in
[Getting Started → Depending on ALI](Developers-Getting-Started#depending-on-ali).

The node's tooltip needs two keys. Declare and translate them exactly as in
[Example: loot conditions and functions → translation keys](Developers-Examples-Conditions-And-Functions#step-2--translation-keys):

```java
REPEAT("mymod.ali.entry.repeat", "Repeat:"),
TIMES("mymod.ali.value.times", "Times: %s"),
```

## Step 2 — the node (both sides)

```java
package com.example.mymod.ali;

import com.yanny.aci.tooltip.TooltipNode;
import com.yanny.ali.api.IClientUtils;
import com.yanny.ali.api.IServerUtils;
import com.yanny.ali.api.ListNode;
import net.minecraft.network.RegistryFriendlyByteBuf;
import net.minecraft.resources.Identifier;

public class RepeatNode extends ListNode {
    public static final Identifier ID = Identifier.fromNamespaceAndPath("mymod", "repeat");

    private final int times;
    private final TooltipNode tooltip;

    public RepeatNode(int times, TooltipNode tooltip) {
        this.times = times;
        this.tooltip = tooltip;
    }

    public RepeatNode(IClientUtils utils, RegistryFriendlyByteBuf buf) {
        super(utils, buf);
        times = buf.readVarInt();
        tooltip = utils.getTooltipCache().getNodeById(buf.readVarInt());
    }

    @Override
    public void encodeNode(IServerUtils utils, RegistryFriendlyByteBuf buf) {
        buf.writeVarInt(times);
        buf.writeVarInt(utils.getTooltipCache().getNodeId(tooltip));
    }

    public int getTimes() {
        return times;
    }

    @Override
    public TooltipNode getTooltip() {
        return tooltip;
    }

    @Override
    public Identifier getId() {
        return ID;
    }
}
```

- The **first constructor** is the server's, the **second** the client's: it gets back exactly what was sent.
- `ListNode` writes and reads the children itself, **before** your own data. So `super(utils, buf)` comes first in
  the client constructor, and `encodeNode` writes your fields in the same order the client constructor reads them —
  a mismatch corrupts everything after it in the buffer, not only this node.
- The tooltip is not sent inline: `getTooltipCache()` turns it into an index on the server and back on the client.
- `ID` pairs the node with its widget; keep it under your own namespace.

> Before 26.1.2, `Identifier` is `ResourceLocation` (`new ResourceLocation("mymod", "repeat")` on 1.20.1,
> `ResourceLocation.fromNamespaceAndPath` from 1.21.1 on), and on 1.20.1 the buffer is a plain `FriendlyByteBuf`.

## Step 3 — building the node from the entry

```java
package com.example.mymod.ali;

import com.example.mymod.loot.RepeatEntry;
import com.yanny.aci.api.NumberExpr;
import com.yanny.aci.tooltip.TooltipBuilder;
import com.yanny.aci.tooltip.TooltipNode;
import com.yanny.ali.api.IDataNode;
import com.yanny.ali.api.IServerUtils;
import net.minecraft.world.level.storage.loot.entries.LootPoolEntryContainer;
import net.minecraft.world.level.storage.loot.functions.LootItemFunction;
import net.minecraft.world.level.storage.loot.predicates.LootItemCondition;

import java.util.List;
import java.util.stream.Stream;

public class MyModNodes {
    public static IDataNode getRepeatNode(IServerUtils utils, RepeatEntry entry, NumberExpr chance, NumberExpr sumWeight,
                                          List<TooltipNode> chanceConditions, List<LootItemFunction> functions,
                                          List<LootItemCondition> conditions) {
        List<LootItemCondition> allConditions = Stream.concat(conditions.stream(), entry.getConditions().stream()).toList();
        List<TooltipNode> sharedChanceConditions = List.copyOf(chanceConditions);
        TooltipNode tooltip = TooltipBuilder.array((b) -> {
            b.add(utils.getValueTooltip(utils, entry.getTimes()).build(MyLang.TIMES));
        }, MyLang.REPEAT).build();
        RepeatNode node = new RepeatNode(entry.getTimes(), tooltip);

        for (LootPoolEntryContainer child : entry.getChildren()) {
            node.addChildren(utils.getEntryFactory(utils, child)
                    .create(utils, child, chance, sumWeight, sharedChanceConditions, functions, allConditions));
        }

        return node;
    }
}
```

- The factory gets what the pool knows about this spot: the chance and the total weight of the pool, the
  conditions behind the chance, and the functions and conditions inherited from above. A composite passes them on
  to its children, adding its own conditions — exactly what ALI's own group entry does.
- **`utils.getEntryFactory(utils, child)`** builds each child with whatever is registered for it — vanilla items,
  tags, nested composites, other mods' entries — so your node never needs to know what its children are.
- The children keep their own counts; the node only states the rule (*Repeat: Times: 3*). Anything that has to be
  computed on the client, such as the multiplied count, would go into the node's own data instead.

Register it, and the node's client half, in the plugin:

```java
package com.example.mymod.ali;

import com.example.mymod.loot.RepeatEntry;
import com.yanny.ali.api.AliEntrypoint;
import com.yanny.ali.api.IClientRegistry;
import com.yanny.ali.api.ICommonRegistry;
import com.yanny.ali.api.IPlugin;
import com.yanny.ali.api.IServerRegistry;

@AliEntrypoint
public class MyModAliPlugin implements IPlugin {
    @Override
    public String getModId() {
        return "mymod";
    }

    @Override
    public void registerCommon(ICommonRegistry registry) {
        for (MyLang key : MyLang.values()) {
            registry.registerTranslationKey(key.singular());
        }
    }

    @Override
    public void registerClient(IClientRegistry registry) {
        registry.registerDataNode(RepeatNode.ID, RepeatNode::new);
        registry.registerWidget(RepeatNode.ID, RepeatWidget::new);
    }

    @Override
    public void registerServer(IServerRegistry registry) {
        registry.registerEntry(RepeatEntry.class, MyModNodes::getRepeatNode);
    }
}
```

On Fabric list the class under the `ali` entrypoint in `fabric.mod.json` as well — see
[Making ALI find the plugin](Developers-Getting-Started#making-ali-find-the-plugin). `registerClient` only runs on
the client, so a dedicated server never loads the widget class.

## Step 4 — the widget

```java
package com.example.mymod.ali;

import com.yanny.aci.api.IWidget;
import com.yanny.aci.api.RelativeRect;
import com.yanny.ali.api.IDataNode;
import com.yanny.ali.api.IWidgetUtils;
import com.yanny.ali.api.ListWidget;
import com.yanny.ali.plugin.client.widget.TextureWidget;
import net.minecraft.resources.Identifier;

public class RepeatWidget extends ListWidget {
    private static final Identifier ICON = Identifier.fromNamespaceAndPath("mymod", "textures/gui/repeat.png");

    public RepeatWidget(IWidgetUtils utils, IDataNode entry, RelativeRect rect, int maxWidth) {
        super(utils, entry, rect, maxWidth);
    }

    @Override
    public IWidget getGroupWidget(RelativeRect rect, IDataNode entry) {
        TextureWidget icon = new TextureWidget(ICON, new RelativeRect(0, 0, GROUP_WIDGET_WIDTH, GROUP_WIDGET_HEIGHT, rect),
                0, 0, GROUP_WIDGET_WIDTH, GROUP_WIDGET_HEIGHT, GROUP_WIDGET_WIDTH, GROUP_WIDGET_HEIGHT);

        icon.tooltipText(entry.getTooltip());
        return icon;
    }
}
```

- `ListWidget` lays the children out to the right and draws the branch lines; you only supply the **group icon**
  on the left, the one the player hovers to read the node's tooltip. It is a 7 × 18 pixel image,
  `assets/mymod/textures/gui/repeat.png`.
- `getGroupWidget` is called from inside the `ListWidget` constructor, before your own constructor body runs —
  use only its arguments and static fields there.
- The same widget is used in EMI, JEI and REI; nothing viewer-specific is needed.

To reuse one of ALI's own group icons instead of drawing one, return `WidgetUtils.getAllWidget(rect, entry)` (the
*all of* icon) — or skip the widget class altogether and register `GroupWidget::new` for your ID, which draws exactly
that. `WidgetUtils` and `GroupWidget` live in `com.yanny.ali.plugin.client`, like `TextureWidget`.

## Step 5 — check it

Start the game with ALI and a recipe viewer and open a loot table that uses your entry: its children are drawn as a
branch behind your icon, and hovering the icon shows *Repeat:* with *Times:*. If the client logs
`node {mymod:repeat} was not registered`, `registerDataNode` is missing or registered under a different ID than
the node's `getId()`.

Questions: [Discord](https://discord.gg/HauMDpbkNN).
