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

### `registerPageResolver`

Only relevant on Forge / NeoForge, for global loot modifiers. ALI judges every modifier against every page it
displays — a block page, a mob page, a loot table page — and a *page resolver* answers that question for one class
of yours:

```java
registry.registerPageResolver(MyBlockCondition.class, (utils, condition, page) ->
        GlobalLootModifierUtils.testBlocks(page, condition.blocks()::contains, true));
```

The registered class is any class. Register a **condition** class when the condition is what names the target, and
the **modifier** class itself when the target lives in the modifier's own fields:

```java
registry.registerPageResolver(MyAddItemModifier.class, (utils, modifier, page) ->
        GlobalLootModifierUtils.testTable(page, (id) -> id.getPath().contains(modifier.path()), false));
```

A resolver answers a `Verdict`: `Match.NO` when the modifier can never apply on that page, `Match.YES` when the
page selects it, `Match.UNKNOWN` when nothing there settles it. `null` means "no opinion" and hands the term back
to ALI — the right answer for the pages your class says nothing about.

A `LootPage` carries what the page is made of: `tableId()`, the `paramSet()` vanilla rolls it with, `blocks()`,
`entityTypes()` and the lazily built `samples()`. `GlobalLootModifierUtils.testBlocks` / `testEntityTypes` /
`testTable` cover the usual answers — matching by predicate, so `block::equals` / `id::equals` covers a single
target, a collection's `::contains` a fixed group, and a predicate over a tag, a path fragment or a regex an
open-ended family — so a hand-built `Verdict` is rarely needed.

The boolean those helpers take is *explained*. Pass `true` when the condition means nothing beyond selecting the
page and it is left out of the tooltip, because the page already tells the whole story; pass `false` when it also
constrains something else (a block state, an entity's NBT, …) and should stay visible. It has no effect for a
resolver registered on a modifier class: only conditions are ever hidden from the tooltip.

**A condition with no resolver is still decided.** ALI runs it against a context built for the page, which answers
what the page knows and refuses every read it cannot — a condition that needs a loot parameter the page never has
is ruled out that way, with no registration at all, and `AllOf` / `AnyOf` / `inverted` groups are descended into.
Register a resolver only where running the condition cannot answer it: when it reads your mod's own runtime state,
or when the answer lives in the modifier's fields.

### `registerLootContextPreparer`

A condition that reads the queried loot table id out of a carrier of its own — the loaders' *loot table id*
conditions do exactly this — needs that carrier filled before it is run:

```java
registry.registerLootContextPreparer((utils, context, page) -> MyLootHooks.setTableId(context, page.tableId()));
```

Every preparer runs, in registration order, on every context ALI builds for a page. With the id in place the
condition decides itself and needs no resolver of its own.

### `registerEntitySubPredicateResolver`

An `entity_properties` condition carrying a `type_specific` sub-predicate can only be judged when that
sub-predicate is a function of the entity **class**: ALI's sample entities are bare instances carrying no
spawn-time state — no variant, no age, nothing a mob decides when it spawns. Declare that for a sub-predicate of
your own:

```java
registry.registerEntitySubPredicateResolver(MyKindPredicate.class, (utils, predicate, page) ->
        page.samples().get().stream().allMatch((entity) -> entity instanceof MyMob) ? Verdict.yes(true) : Verdict.NO);
```

Keyed by the sub-predicate class, and from 1.21.1 on by its `MapCodec`, like `registerEntitySubPredicateTooltip`.
An unregistered sub-predicate leaves the condition undecided, which is the safe answer — a resolver that reads
state off a sample produces wrong verdicts instead.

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

### `registerFunctionUnwrapper` / `registerConditionUnwrapper`

For a function or condition that only wraps others. ALI applies count, chance and item modifiers per class, so a
`set_count` inside your wrapper would otherwise be ignored. An unwrapper returns the functions or conditions the
wrapper applies, and ALI treats them as if they stood in the wrapper's place. It unwraps recursively, so a returned
wrapper is unwrapped again. A wrapper nested inside another condition or function is still shown as itself in the
tooltip.

> **From 26.3** a loot table, pool and entry each hold a single condition and a single function, and several of
> them are combined into one `all_of` / `sequence`. ALI unwraps those through the same unwrappers, so the conditions
> and functions listed on a table, pool or entry are the unwrapped ones — a wrapper of yours placed there is listed
> as its contents too.

```java
registry.registerConditionUnwrapper(MyAllOfCondition.class, (utils, condition) -> condition.terms());
registry.registerFunctionUnwrapper(MySequenceFunction.class, (utils, function) -> function.functions());
```

Only unwrap what is exactly equivalent to the list you return: conditions that must *all* pass, or functions that
*always* run in order. Return `null` otherwise — for "any of", for an inverted condition, or for a wrapper with
conditions of its own — and the wrapper is kept as a whole. ALI already unwraps vanilla `all_of`, predicate
references and item modifier references; from 26.3 references are resolved by Minecraft itself, and ALI unwraps
`all_of` and a `sequence` without a condition of its own.

## Ingredients

### `registerIngredientTooltip`

For custom `Ingredient` subclasses — which only Forge allows. Vanilla `Ingredient` is `final`, so on Fabric and
NeoForge a custom ingredient is registered as a value tooltip instead; see `registerIngredientUnwrapper` below.

```java
registry.registerIngredientTooltip(MyIngredient.class, MyTooltips::getMyIngredientTooltip);
```

### `registerIngredientUnwrapper`

On some loaders a custom ingredient is not an `Ingredient` subclass of its own. On Fabric every custom ingredient
arrives in the same Fabric API wrapper class; on NeoForge it is a plain `Ingredient` holding an `ICustomIngredient`.
Exact-class dispatch through `registerIngredientTooltip` cannot tell such ingredients apart. An unwrapper returns the
object an ingredient wraps, or `null` for an ingredient it does not handle. The returned object is rendered through
the ordinary **value** tooltip tier; when no value tooltip matches it, ALI shows the generic tooltip built from the
ingredient's serialized form.

ALI registers the unwrapper for Fabric's `CustomIngredient` and NeoForge's `ICustomIngredient` itself, so on those
loaders a value tooltip for your custom ingredient's class is all you need:

```java
registry.registerValueTooltip(MyCustomIngredient.class, MyTooltips::getMyCustomIngredientTooltip);
```

Register an unwrapper of your own only for a wrapping scheme ALI does not know about:

```java
registry.registerIngredientUnwrapper((ingredient) -> ingredient instanceof MyWrapper wrapper ? wrapper.getInner() : null);
```

On Forge custom ingredients are `Ingredient` subclasses, so `registerIngredientTooltip` covers them.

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

## Trades

### `registerItemListing`

> **Up to 1.21.11.** From 26.1.2 on, a trade is data-driven (`minecraft:villager_trade`), so there is no
> `ItemListing` class to describe and this method does not exist.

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

A trader of your own — a custom entity, or a second kind of wandering merchant — has to be registered, otherwise
its offers are never scanned.

Up to 1.21.11, where a level is a set of `ItemListing`s:

```java
registry.registerTrades(
        new ResourceLocation("mymod", "my_trader"),   // the trader's ID
        () -> MyTrades.TRADES,                        // Int2ObjectMap<VillagerTrades.ItemListing[]>, per level
        (level) -> 2);                                // how many offers the trader picks from that level
```

From 26.1.2 on, where a level is one `TradeSet` of the `minecraft:trade_set` registry:

```java
registry.registerTrades(
        Identifier.fromNamespaceAndPath("mymod", "my_trader"),   // the trader's ID
        () -> {                                                  // Int2ObjectMap<ResourceKey<TradeSet>>, per level
            Int2ObjectMap<ResourceKey<TradeSet>> tradeSets = new Int2ObjectOpenHashMap<>();

            tradeSets.put(1, ResourceKey.create(Registries.TRADE_SET,
                    Identifier.fromNamespaceAndPath("mymod", "my_trader/level_1")));
            return tradeSets;
        });
```

- The **ID** is what the trade category patterns (`tradeCategories`) are matched against, and it selects the
  displayed name: a villager profession is named by `entity.minecraft.villager.<path>`, anything else by
  `entity.<namespace>.<path>`.
- The **supplier** is called during the scan, not at registration time, so it may read data that is filled later
  during startup. From 26.1.2 on it may name trade sets a datapack provides — they are looked up in the registry
  when the scan runs, and a level whose set does not resolve is skipped.
- **How many offers a level contributes** is not passed in from 26.1.2 on: it is the trade set's own `amount`,
  which is what the level badge's tooltip shows — a range, when that `amount` is not a fixed number. Up to 1.21.11 the
  offers-per-level operator supplies that number instead — vanilla villagers use `2` for every level, the
  wandering trader `5` for its first pool and `1` for its second.

Every vanilla villager profession and the wandering trader are registered this way by ALI itself, so a modded
profession added to the vanilla `VillagerProfession` registry needs no registration — only a trader that is not a
villager profession does.

### `registerTradeLevels`

> **From 26.3 on.**

`registerTrades` can only *name* trade sets, so it reaches a trader whose levels live in the
`minecraft:trade_set` registry. A trader that assembles its offers in Java has no such names; this method takes
the sets themselves instead.

```java
registry.registerTradeLevels(
        Identifier.fromNamespaceAndPath("mymod", "my_trader"),   // the trader's ID
        (utils) -> {                                             // Int2ObjectMap<TradeLevel>, per level
            Int2ObjectMap<TradeLevel> levels = new Int2ObjectOpenHashMap<>();
            TradeSet tradeSet = new TradeSet(
                    HolderSet.direct(Holder.direct(myVillagerTrade)),
                    Holder.direct(new ConstantValue(1)),         // how many offers the level contributes
                    false, Optional.empty());

            levels.put(1, new TradeLevel(tradeSet, 0.5F, TooltipBuilder.keyOnly(MyLang.ONLY_AT_NIGHT).build()));
            return levels;
        });
```

- A **`TradeLevel`** is a trade set plus two extras the set itself cannot express: the **chance** the trader offers
  that level at all, and a **details** tooltip node appended to the level badge — for a condition such as "only
  while the player carries a certain item". A chance of `1` shows nothing, and so does an empty details node;
  `new TradeLevel(tradeSet)` fills both with those defaults.
- The getter takes `IServerUtils`, so it may resolve registry-held sets through `utils.lookupProvider()` and mix
  them with sets it builds itself — that is how a trader that adds some vanilla pools alongside its own is described.
- Everything above about the ID, about the getter running during the scan and about the offers-per-level count
  coming from the set's own `amount` applies here unchanged.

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

### `registerGlobalLootModifiers`

The same idea for modifiers judged per page (`IPageLootModifier`) instead of by a fixed type. This is how the
loader glue feeds the datapack GLMs in; a mod shipping its own GLMs goes through the plugin interface above.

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
