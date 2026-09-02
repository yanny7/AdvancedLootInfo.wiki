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
    public void registerGlobalLootModifier(IRegistry registry, ILootTableIdConditionPredicate predicate) {
        registry.registerGlobalLootModifier(MyAddItemModifier.class, MyGlm::getAddItemModifier);
    }

    // registerCommon / registerClient / registerServer as usual
}
```

The getter has the shape `BiFunction<IServerUtils, T, Optional<ILootModifier<?>>>`. Returning
`Optional.empty()` means "this instance adds nothing displayable" and is a valid answer.

`ILootTableIdConditionPredicate` is handed to you by ALI: it recognises the loader's *loot table id* condition
and reads the loot table ID out of it, so a modifier conditioned on one table is shown on that table only. You
never implement it — pass it on to `GlobalLootModifierUtils.getLootModifier(conditions, operationSupplier,
predicate)` when you build the `ILootModifier` from the modifier's own condition list, or ignore it if your
modifier does not use that condition.

If your modifier's node is a `ModifiedNode`, register its widget in `registerClient`:

```java
registry.registerWidget(ModifiedNode.ID, ModifiedWidget::new);
registry.registerDataNode(ModifiedNode.ID, ModifiedNode::new);
```

## `ILootModifier`

An `ILootModifier<T>` answers three questions:

| Member | Meaning |
|---|---|
| `IType<T> getType()` | what it applies to — `IType.BLOCK`, `IType.ENTITY` or `IType.LOOT_TABLE` |
| `boolean predicate(T value)` | whether it applies to this concrete block / entity / loot table ID |
| `List<IOperation> getOperations()` | what it does |

`IOperation` is a sealed set of three records, each carrying a `Predicate<ItemStack>` selecting the stacks it acts
on:

- `AddOperation(predicate, node)` — adds a node to the matched loot,
- `RemoveOperation(predicate, factory)` — replaces a matched node with a "removed" rendering,
- `ReplaceOperation(predicate, factory)` — replaces a matched node with one or more other nodes.

This is the same mechanism ALI's own GLM support and the LootJS module use, so a modifier registered this way is
displayed exactly like a built-in one.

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
