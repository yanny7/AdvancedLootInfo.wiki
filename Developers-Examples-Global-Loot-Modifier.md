# Example — a Global Loot Modifier

**Forge / NeoForge only.** A complete, minimal plugin that makes ALI display one global loot modifier (GLM) of your
own mod. The reference behind every step is [Global Loot Modifiers](Developers-Loot-Info-Global-Loot-Modifiers);
this page only puts the pieces together.

Without a plugin ALI already shows your modifier, as an *Auto-detected* JSON dump of its fields. After the four
steps below it shows the item it adds as a normal drop — with its count and chance and the modifier's conditions —
on exactly the loot tables those conditions allow.

## The modifier

Say your mod has a modifier that adds `count` pieces of `item` to whatever loot it applies to:

```java
package com.example.mymod.loot;

public class AddItemModifier extends LootModifier {
    // your codec, as usual
    private final Item item;
    private final int count;

    public AddItemModifier(LootItemCondition[] conditions, Item item, int count) {
        super(conditions);
        this.item = item;
        this.count = count;
    }

    @Override
    protected ObjectArrayList<ItemStack> doApply(ObjectArrayList<ItemStack> loot, LootContext context) {
        loot.add(new ItemStack(item, count));
        return loot;
    }

    // ALI needs to read these three
    public Item getItem() { return item; }
    public int getCount() { return count; }
    public LootItemCondition[] getConditions() { return conditions; }
}
```

`LootModifier` and `LootItemCondition[] conditions` come from `net.minecraftforge.common.loot` on Forge and
`net.neoforged.neoforge.common.loot` on NeoForge. The only thing ALI needs from your class is a way to read its
fields — add getters (as above), or make the fields accessible some other way.

## Step 1 — the dependency

Compile against ALI and ACI and keep both **optional** at runtime, exactly as described in
[Getting Started → Depending on ALI](Developers-Getting-Started#depending-on-ali). Your plugin class (and the class
from step 3) are the only classes allowed to reference ALI.

## Step 2 — the plugin class

```java
package com.example.mymod.ali;

import com.example.mymod.loot.AddItemModifier;
import com.yanny.ali.api.AliEntrypoint;
import com.yanny.ali.plugin.glm.IGlobalLootModifierPlugin;

@AliEntrypoint
public class MyModAliPlugin implements IGlobalLootModifierPlugin {
    @Override
    public String getModId() {
        return "mymod";
    }

    @Override
    public void registerGlobalLootModifier(IRegistry registry) {
        registry.registerGlobalLootModifier(AddItemModifier.class, MyModGlm::getAddItemModifier);
    }
}
```

- `@AliEntrypoint` is the whole discovery on Forge / NeoForge; nothing goes into `mods.toml` for it.
- `getModId()` is your mod ID. `registerCommon`, `registerClient` and `registerServer` have empty defaults and are
  not needed here.
- The class is looked up **exactly**: register every modifier class you have, a subclass does not inherit its
  parent's registration.

## Step 3 — turning the modifier into something ALI can show

```java
package com.example.mymod.ali;

import com.example.mymod.loot.AddItemModifier;
import com.yanny.aci.api.NumberExpr;
import com.yanny.ali.api.IOperation;
import com.yanny.ali.api.IServerUtils;
import com.yanny.ali.plugin.common.NodeUtils;
import com.yanny.ali.plugin.common.nodes.ItemNode;
import com.yanny.ali.plugin.glm.GlobalLootModifierUtils;
import com.yanny.ali.plugin.glm.IPageLootModifier;
import com.yanny.ali.plugin.server.LootCount;
import com.yanny.ali.plugin.server.TooltipUtils;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.level.storage.loot.entries.LootPoolSingletonContainer;
import net.minecraft.world.level.storage.loot.predicates.LootItemCondition;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import java.util.Optional;

public class MyModGlm {
    public static Optional<IPageLootModifier> getAddItemModifier(IServerUtils utils, AddItemModifier modifier) {
        return Optional.of(GlobalLootModifierUtils.getLootModifier(utils, modifier, Arrays.asList(modifier.getConditions()),
                (page, conditions) -> List.of(new IOperation.AddOperation((stack) -> true,
                        addedItem(utils, conditions, modifier.getItem().getDefaultInstance(), modifier.getCount())))));
    }

    private static ItemNode addedItem(IServerUtils utils, List<LootItemCondition> conditions, ItemStack item, int count) {
        NumberExpr countExpr = NumberExpr.constant(count);
        var chance = NodeUtils.getChance(utils, conditions, 1f);
        var tooltip = TooltipUtils.getTooltip(utils, LootPoolSingletonContainer.DEFAULT_QUALITY, chance,
                LootCount.of(countExpr), NodeUtils.getCountLimit(item), Collections.emptyList(), conditions);

        return new ItemNode(1f, countExpr, item, tooltip.build(), Collections.emptyList(), conditions);
    }
}
```

What each part does:

- **`GlobalLootModifierUtils.getLootModifier(utils, modifier, conditions, operations)`** does the hard part. It
  reads the modifier's conditions page by page and decides where the modifier applies — a `LootTableIdCondition`
  pins it to the one table it names, a condition needing a parameter a page never has (an entity on a block page,
  a block state on an entity page) rules it out there. You do not evaluate anything yourself.
- The **operations lambda** is called per page with the conditions that page does *not* already explain — the
  table-id condition is gone on the table it names, because the page itself says so. Pass exactly those on to the
  node, so the tooltip lists only what the player still needs to know.
- **`AddOperation`** adds a node to the page's loot. Its predicate selects the stacks the operation acts on; an
  added item acts on nothing that is already there, so `(stack) -> true` is fine. For modifiers that remove or
  replace drops use `RemoveOperation` / `ReplaceOperation` instead — see
  [IPageLootModifier](Developers-Loot-Info-Global-Loot-Modifiers#ipagelootmodifier).
- **`ItemNode`** is ALI's own node for one item drop, so the result renders exactly like a vanilla drop, with its
  count, chance and conditions in the tooltip. Its widget is registered by ALI already — `registerClient` stays
  empty. Chance `1f` means "always, once the conditions pass"; `NodeUtils.getChance` folds the conditions'
  own chances (e.g. `random_chance`) into it.
- Returning **`Optional.empty()`** is allowed and means "this instance adds nothing displayable".

`NodeUtils`, `ItemNode`, `TooltipUtils` and `LootCount` are ALI's built-in helpers rather than the `api` package:
their signatures may follow vanilla between Minecraft versions, which is why the example keeps the chance and
tooltip in `var`. Compile against the ALI jar for your Minecraft version.

## Step 4 — check it

Start the game with ALI and a recipe viewer, then open the loot of a block or mob your modifier targets: the added
item is listed among the normal drops, and the server log no longer prints `Missing GLM for com.example.mymod.loot.AddItemModifier`.

If it does not show up:

- **The modifier applies "everywhere".** A modifier with no condition that points at particular tables (only a
  `random_chance`, say) is *unbounded* and hidden unless `showUnboundedGlobalLootModifiers` is enabled in the
  [config](Users-Loot-Info-Configuration).
- **The target lives in the modifier's own fields**, not in a condition — a list of blocks, a table id, a path
  fragment. ALI cannot see it there; register a page resolver for the modifier class, see
  [registerPageResolver](Developers-Loot-Info-Registration-Reference#registerpageresolver).
- **A condition reads your mod's runtime state.** It cannot be decided statically either; a page resolver for that
  condition class is the answer there too.

Questions: [Discord](https://discord.gg/HauMDpbkNN).
