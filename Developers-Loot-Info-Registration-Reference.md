# Registration Reference

Everything below is registered from `registerServer(IServerRegistry registry)` unless stated otherwise. Read
[Tooltips](Developers-Tooltips) first — it explains `TooltipBuilder` and the difference between exact-class category
lookup and superclass-walking value lookup.

> **Availability differs by Minecraft version.** The API follows vanilla: a registration method only exists where
> the vanilla concept exists. The version notes below say where each one is available. When in doubt, check the
> `IServerRegistry` interface in the jar you compile against.

## Loot entries

### `registerEntry`

Turns your `LootPoolEntryContainer` into a node of the displayed tree.

```java
registry.registerEntry(MyEntry.class, MyNodes::getMyEntryNode);
```

```java
public static IDataNode getMyEntryNode(IServerUtils utils, MyEntry entry, float rawChance, int sumWeight,
                                       List<LootItemFunction> functions, List<LootItemCondition> conditions) {
    // combine the entry's own functions/conditions with the inherited ones,
    // compute the final chance from rawChance and sumWeight,
    // then build a node - reusing ALI's ItemNode is usually enough
    return new ItemNode(chance, count, itemStack, tooltip, allFunctions, allConditions);
}
```

The factory receives the raw chance and the pool's total weight (the entry's weight has to be applied against it),
plus the functions and conditions inherited from the pool. If your entry produces plain items, build an `ItemNode`;
if it is a composite entry with children, extend `ListNode` — see
[Nodes and Widgets](Developers-Loot-Info-Nodes-And-Widgets).

### `registerEntryTooltip`

Describes the entry itself as tooltip text. `registerEntry` decides how an entry becomes a node of the tree;
`registerEntryTooltip` decides how it reads when it is written *into* a tooltip instead — an entry nested in
another entry's `Entries:` list, or one carried by a function that fills a container.

```java
registry.registerEntryTooltip(MyEntry.class, MyTooltips::getMyEntryTooltip);
```

```java
public static TooltipBuilder getMyEntryTooltip(IServerUtils utils, MyEntry entry) {
    return TooltipBuilder.array((b) -> {
        b.add(utils.getValueTooltip(utils, entry.item).build(MyLang.Value.ITEM));
        b.add(utils.getValueTooltip(utils, entry.conditions).build(MyLang.Branch.CONDITIONS));
    }, MyLang.Entry.MY_ENTRY);
}
```

A composite entry describes its children by asking the utils for each one, so the nesting keeps working for entry
types it has never heard of:

```java
b.add(TooltipBuilder.array((c) -> {
    for (LootPoolEntryContainer child : entry.children) {
        c.add(utils.getEntryTooltip(utils, child));
    }
}, MyLang.Branch.ENTRIES));
```

Lookup is by exact class, like the other category registrations. An unregistered entry type falls back to a JSON
dump of the entry, which is readable but noisy — register the types your mod adds.

### `registerItemCollector`

Tells ALI which concrete items an entry (or a function) can produce. This feeds the viewer's item index — without
it your entry is displayed but not *found* when the player looks up the resulting item.

```java
// for an entry type
registry.registerItemCollector(MyEntry.class, (utils, entry) -> List.of(entry.getItem()));

// for a function that changes the resulting item (like smelting does)
registry.registerItemCollector(MyTransformFunction.class, (utils, items, fun) ->
        items.stream().map(fun::transform).toList());
```

## Conditions and functions

### `registerConditionTooltip` / `registerFunctionTooltip`

The two most common registrations: describe your `LootItemCondition` / `LootItemFunction`.

```java
registry.registerFunctionTooltip(MyFunction.class, MyTooltips::getMyFunctionTooltip);
registry.registerConditionTooltip(MyCondition.class, MyTooltips::getMyConditionTooltip);
```

```java
public static TooltipBuilder getMyFunctionTooltip(IServerUtils utils, MyFunction fun) {
    return TooltipBuilder.array((b) -> {
        b.add(utils.getValueTooltip(utils, fun.amount).build(MyLang.Value.AMOUNT));
        b.add(utils.getValueTooltip(utils, fun.predicates).build(MyLang.Branch.CONDITIONS));
    }, MyLang.Functions.MY_FUNCTION);
}
```

## Numbers, chances and counts

### `registerNumberProvider`

Converts your `NumberProvider` into a `RangeValue`, so counts and rolls show a real number or range instead of an
opaque object.

```java
registry.registerNumberProvider(MyProvider.class, (utils, provider) ->
        new RangeValue(provider.min(), provider.max()));
```

`RangeValue` also has constructors for a single value and for "unknown" / score-based values, for providers whose
result cannot be computed ahead of time.

### `registerCountModifier`

A function that changes how many items drop. Registering it lets the displayed count reflect the function instead
of being just the pool's roll count.

```java
registry.registerCountModifier(MySetCountFunction.class, (utils, fun, count) -> {
    RangeValue value = utils.convertNumber(utils, fun.count());
    count.modifyAllEntries((range) -> range.add(value));
});
```

`EnchantedRanges` holds the unenchanted range plus one range per enchantment level, so a count that grows with an
enchantment can be expressed too — `computeAllLevels(enchantment, (level, value) -> …)`.

### `registerChanceModifier`

A condition that changes the drop chance (a random chance, a bonus per enchantment level, …), so the tree can show
the resulting probability.

```java
registry.registerChanceModifier(MyChanceCondition.class, (utils, condition, chance) ->
        chance.modifyAllEntries((range) -> range.multiply(utils.convertNumber(utils, condition.chance()))));
```

### `registerItemStackModifier`

A function that changes the resulting `ItemStack` itself (enchanting it, setting components/NBT, …). The returned
stack is what the viewer shows in the slot.

```java
registry.registerItemStackModifier(MyEnchantFunction.class, (utils, fun, stack) -> fun.apply(stack));
```

## Ingredients

### `registerIngredientTooltip`

For custom `Ingredient` subclasses.

```java
registry.registerIngredientTooltip(MyIngredient.class, MyTooltips::getMyIngredientTooltip);
```

### `registerIngredientUnwrapper`

> **1.21.1 and newer.**

On NeoForge a custom ingredient is not an `Ingredient` subclass — it is a plain `Ingredient` wrapping an
`ICustomIngredient`. Exact-class dispatch therefore cannot reach it. An unwrapper returns the wrapped object (or
`null` if it does not handle that ingredient), and the returned object is then rendered through the ordinary
**value** tooltip tier:

```java
registry.registerIngredientUnwrapper((ingredient) -> ingredient.getCustomIngredient().orElse(null));
registry.registerValueTooltip(MyCustomIngredient.class, MyTooltips::getMyCustomIngredientTooltip);
```

## Predicates and components

| Method | Available | Purpose |
|---|---|---|
| `registerEntitySubPredicateTooltip` | 1.21.1+ | describe a custom `EntitySubPredicate` |
| `registerDataComponentTypeTooltip` | 1.21.1+ | describe the value of a custom `DataComponentType` |
| `registerDataComponentPredicateTooltip` | 1.21.11+ | describe a custom `DataComponentPredicate` |
| `registerConsumeEffectTooltip` | 1.21.11+ | describe a custom `ConsumeEffect` |
| `registerSlotSourceTooltip` | 1.21.11+ | describe a custom `SlotSource` |

All follow the same shape:

```java
registry.registerEntitySubPredicateTooltip(MySubPredicate.class, MyTooltips::getMySubPredicateTooltip);
```

## Villager trades

> **Up to 1.21.11.** From 26.1.2 on, villager trades are data-driven and no longer registered through code, so
> these methods do not exist there.

```java
registry.registerItemListing(MyItemListing.class, (utils, listing, condition) ->
        new ItemsToItemsNode(
                utils,
                Either.left(listing.cost()), new RangeValue(listing.cost().getCount()),
                Either.left(ItemStack.EMPTY), new RangeValue(0),
                Either.left(listing.result()), new RangeValue(listing.result().getCount()),
                listing.maxUses(), listing.villagerXp(), listing.priceMultiplier(), condition));
```

The node takes the two cost slots and the result, each as an item (or tag) plus a count range. The exact
constructor overloads differ slightly per Minecraft version — `TradeUtils` in ALI's own source is the reference.

That is all that is needed to make the trade findable from either side: `ItemsToItemsNode` implements
`ITradeNode`, and the recipe viewer reads the accepted and offered items back out of the node itself. A trade node
of your own has to implement `ITradeNode` for that to work — see
[Nodes and Widgets](Developers-Loot-Info-Nodes-And-Widgets#nodes-that-stand-for-items).

### `registerTrades`

`registerItemListing` only teaches ALI how to *describe* one offer. A trader of your own — a custom entity, or a
second kind of wandering merchant — additionally has to be registered, otherwise its offers are never scanned:

```java
registry.registerTrades(
        new ResourceLocation("mymod", "my_trader"),   // the trader's ID
        () -> MyTrades.TRADES,                        // Int2ObjectMap<VillagerTrades.ItemListing[]>, per level
        (level) -> 2);                                // how many offers the trader picks from that level
```

- The **ID** is what the trade category patterns (`tradeCategories`) are matched against, and it selects the
  displayed name: a villager profession is named by `entity.minecraft.villager.<path>`, anything else by
  `entity.<namespace>.<path>`.
- The **listings supplier** is called during the scan, not at registration time, so it may read a map that is
  filled later during startup.
- The **offers-per-level** operator returns, for a given level, how many of that level's listings the trader
  actually offers — this is the number shown in the level badge's tooltip. Vanilla villagers use `2` for every
  level; the wandering trader uses `5` for its first pool and `1` for its second.

Every vanilla villager profession and the wandering trader are registered this way by ALI itself, so a modded
profession added to the vanilla `VillagerProfession` registry needs no registration — only a trader that is not a
villager profession does.

## Loot modifiers

### `registerLootModifiers`

For loot your mod injects outside of loot tables and outside the Forge/NeoForge GLM system. The returned
`ILootModifier`s are applied to the matching block/entity/table nodes.

```java
registry.registerLootModifiers((utils) -> MyLootRegistry.all().stream()
        .map((entry) -> (ILootModifier<?>) new MyLootModifier(utils, entry))
        .toList());
```

For the Forge/NeoForge datapack GLM system, use the dedicated plugin interface instead:
[Global Loot Modifiers](Developers-Loot-Info-Global-Loot-Modifiers).

## Value types

Not on `IServerRegistry` alone — `registerValueTooltip` is the shared, superclass-aware tier:

```java
registry.registerValueTooltip(MyPayload.class, (utils, value) -> TooltipBuilder.array((b) -> {
    b.add(utils.getValueTooltip(utils, value.item()).build(MyLang.Value.ITEM));
    b.add(utils.getValueTooltip(utils, value.amount()).build(MyLang.Value.AMOUNT));
}));
```

Use it for your own records and data holders that appear *inside* another tooltip. Enums, collections, optionals,
numbers, `Holder`s, tags and the like are already handled — do not register those. See [Tooltips](Developers-Tooltips).

### `registerEnumTranslation`

Optional. An enum is already displayed through a translation key derived from its class name; this only replaces
the namespace and the derived part with ones you choose:

```java
registry.registerEnumTranslation(MyMode.class, "mymod", "my_mode");   // mymod.enum.my_mode.fast
```

See [Tooltips → Enum values](Developers-Tooltips#enum-values) for the key shape and the fallback behaviour.
