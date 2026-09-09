# Global Loot Modifiers (developers)

**Forge / NeoForge only.** If your mod ships datapack global loot modifiers (GLM), ALI can already show them — as
an *Auto-detected* JSON dump. To get them rendered properly, implement the GLM plugin interface.

## The interface

`com.yanny.ali.plugin.glm.IGlobalLootModifierPlugin` extends `IPlugin` with one extra method:

```java
@AliEntrypoint
public class MyModAliPlugin implements IGlobalLootModifierPlugin {
    @Override
    public String getModId() {
        return "mymod";
    }

    @Override
    public void registerGlobalLootModifier(IRegistry registry) {
        registry.registerGlobalLootModifier(MyAddItemModifier.class, MyGlm::getAddItemModifier);
    }

    // registerCommon / registerClient / registerServer as usual
}
```

The getter has the shape `BiFunction<IServerUtils, T, Optional<ILootModifier<?>>>`. Returning
`Optional.empty()` means "this instance adds nothing displayable" and is a valid answer.

Building the `ILootModifier` by hand is rarely necessary. Hand the modifier itself and its own conditions to
`GlobalLootModifierUtils.getLootModifier(utils, modifier, conditions, operationSupplier)` instead and ALI works out
what the modifier applies to — the block, the entity type or the single loot table — and gives you back a modifier
already bound to it:

```java
public static Optional<ILootModifier<?>> getAddItemModifier(IServerUtils utils, MyAddItemModifier modifier) {
    return GlobalLootModifierUtils.getLootModifier(utils, modifier, modifier.getConditions(), (conditions) ->
            List.of(new IOperation.AddOperation((stack) -> true, myNode(utils, conditions, modifier))));
}
```

The operation supplier is called with the conditions that are still worth showing: a condition that only named the
destination is left out, because the page the modifier ended up on already says it.

ALI looks for the destination in two places, and
[`registerDestination`](Developers-Loot-Info-Registration-Reference#registerdestination) is how you teach it both:

- **In the conditions.** If your modifiers are conditioned on a loot condition of your own — your equivalent of the
  loader's *loot table id* condition — register a resolver for that condition class. ALI ships resolvers for the
  vanilla block-state and entity-property conditions and for the loader's loot table id condition; anything else is
  yours to declare.
- **On the modifier itself.** A modifier that keeps its target in its own fields — a table id, a path fragment, a
  list of blocks — names no destination in any condition. Register a resolver for the *modifier class* and return
  the destination from those fields; that is what the `modifier` argument above is passed for. It is also read for
  modifiers ALI renders as *Auto-detected*, so a resolver alone is enough to place an otherwise unadapted modifier
  on the right pages.

`null` from either resolver simply means "this names no destination", and both sources are combined, so a modifier
may be pinned by its fields and constrained by its conditions at the same time.

If your modifier's node is a `ModifiedNode`, register its widget in `registerClient`:

```java
registry.registerWidget(ModifiedNode.ID, ModifiedWidget::new);
registry.registerDataNode(ModifiedNode.ID, ModifiedNode::new);
```

## `ILootModifier`

An `ILootModifier<T>` answers three questions:

| Member | Meaning |
|---|---|
| `IType<T> getType()` | what it applies to — `IType.BLOCK`, `IType.ENTITY`, `IType.LOOT_TABLE` or `IType.UNBOUNDED` |
| `boolean predicate(T value)` | whether it applies to this concrete block / entity / loot table ID |
| `List<IOperation> getOperations()` | what it does |

`IOperation` is a sealed set of three records, each carrying a `Predicate<ItemStack>` selecting the stacks it acts
on:

- `AddOperation(predicate, node)` — adds a node to the matched loot,
- `RemoveOperation(predicate, factory)` — replaces a matched node with a "removed" rendering,
- `ReplaceOperation(predicate, factory)` — replaces a matched node with one or more other nodes.

This is the same mechanism ALI's own GLM support and the LootJS module use, so a modifier registered this way is
displayed exactly like a built-in one.

`IType.UNBOUNDED` is the answer for a modifier whose conditions point at nothing in particular — it matches every
page, and lands only on the ones where an operation's predicate actually matches an item the page produces. Users
see those modifiers only with `showUnboundedGlobalLootModifiers` enabled in the config, since one such modifier can
otherwise appear on hundreds of pages.

A bound modifier is also checked against the items of the page before it is attached: it is kept when one of its
operations matches an item that page can produce, or when the page produces no items at all. A modifier that
matches nothing anywhere is dropped, and the count of those is logged at startup.

## Non-GLM loot injection

If your mod injects loot without the datapack GLM system (including anything on Fabric), do not use this
interface. Use `registerLootModifiers` on `IServerRegistry` instead — same `ILootModifier` type, registered
directly:

```java
registry.registerLootModifiers((utils) -> MyLootRegistry.all().stream()
        .map((entry) -> (ILootModifier<?>) new MyLootModifier(utils, entry))
        .toList());
```

See the [Registration Reference](Developers-Loot-Info-Registration-Reference).
