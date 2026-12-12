# Global Loot Modifiers (developers)

**Forge / NeoForge only.** If your mod ships datapack global loot modifiers (GLM), ALI can already show them — as
an *Auto-detected* JSON dump. To get them rendered properly, implement the GLM plugin interface. A complete
minimal plugin is walked through in [Example: a Global Loot Modifier](Developers-Examples-Global-Loot-Modifier).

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

The getter has the shape `BiFunction<IServerUtils, T, Optional<IPageLootModifier>>`. Returning
`Optional.empty()` means "this instance adds nothing displayable" and is a valid answer.

Building the `IPageLootModifier` by hand is rarely necessary. Hand the modifier itself and its own conditions to
`GlobalLootModifierUtils.getLootModifier(utils, modifier, conditions, modificationSupplier)` instead and ALI judges it
against every page for you, reading the conditions to decide where it can and cannot apply:

```java
public static Optional<IPageLootModifier> getAddItemModifier(IServerUtils utils, MyAddItemModifier modifier) {
    return Optional.of(GlobalLootModifierUtils.getLootModifier(utils, modifier, NodeUtils.unwrapConditions(utils, modifier.getCondition()),
            (page, conditions) -> List.of(new Modification.Add(NodeUtils.getProbability(utils, conditions), myTable(utils, conditions, modifier)))));
}
```

`getCondition()` exposes the `Optional<Holder<LootItemCondition>>` your `LootModifier` holds;
`NodeUtils.unwrapConditions` (`com.yanny.ali.plugin.common`) turns that single, possibly combined condition into the
list ALI works with.

> Up to 26.2: a `LootModifier` holds a `LootItemCondition[] conditions` array — expose it as `getConditions()` and pass
> it as a list:
>
> ```java
> public static Optional<IPageLootModifier> getAddItemModifier(IServerUtils utils, MyAddItemModifier modifier) {
>     return Optional.of(GlobalLootModifierUtils.getLootModifier(utils, modifier, Arrays.asList(modifier.getConditions()),
>             (page, conditions) -> List.of(new Modification.Add(NodeUtils.getProbability(utils, conditions), myTable(utils, conditions, modifier)))));
> }
> ```

The modification supplier is called per page, with that page (`LootPage` — its table id, its loot parameters, and the
blocks or entity types it stands for) and the conditions still worth showing there: a condition the page fully
accounts for is left out, because the page already says it.

Most conditions need nothing from you. ALI decides a condition it has no resolver for by running it against a
context built for that page, which answers what the page knows — the loot parameters it is rolled with, its table
id — and refuses every read it cannot. A condition needing a parameter the page never has rules the modifier out by
itself, and `AllOf` / `AnyOf` / `inverted` groups are descended into.

Two cases do need telling, and
[`registerPageResolver`](Developers-Loot-Info-Registration-Reference#registerpageresolver) covers both:

- **A condition only your mod understands.** One that reads your own runtime state, rather than the loot context,
  cannot be decided by running it. Register a resolver for that condition class.
- **A modifier that keeps its target in its own fields** — a table id, a path fragment, a list of blocks — says
  nothing in any condition. Register a resolver for the *modifier class*; that is what the `modifier` argument
  above is passed for. It is read for modifiers ALI renders as *Auto-detected* too, so a resolver alone is enough
  to place an otherwise unadapted modifier on the right pages.

A condition of yours that reads the queried loot table id from its own carrier is the third case, and it wants
[`registerLootContextPreparer`](Developers-Loot-Info-Registration-Reference#registerlootcontextpreparer) rather
than a resolver: fill the carrier and the condition decides itself.

`null` from a resolver means "no opinion", and every condition plus the modifier itself is consulted, so a modifier
may be pinned by its fields and constrained by its conditions at the same time.

If your modifier's node is one of ALI's own, such as `ModifiedNode`, its widget and client constructor are already
registered — `registerClient` needs nothing for it. Only a node type of your own needs registering, as described in
[Nodes and Widgets](Developers-Loot-Info-Nodes-And-Widgets#the-widget).

## `IPageLootModifier`

An `IPageLootModifier` answers two questions, both about one page:

| Member | Meaning |
|---|---|
| `PageMatch test(LootPage page)` | whether it applies here — `Match.YES`, `Match.NO`, or `Match.UNKNOWN` when nothing settles it — together with the conditions this page does not already account for |
| `List<Modification> getModifications(LootPage page, PageMatch match)` | what it does there, given the result of `test` for the same page |

`PageMatch.NO` is the ready-made answer for a page the modifier never applies to. A hand-built modifier that has no
conditions to hide passes all of its conditions as the unexplained ones, and the modifications then show them in the
tooltip.

## Modifications

A `Modification` (`com.yanny.ali.api`) says what a modifier does to the loot, not how it is drawn: ALI puts the
modifications into the loot table's [model](Developers-Loot-Info-Registration-Reference#registerentryexpander) before
it works out any chance, so the items a modifier touches get exact chances, with a row per condition like any other
drop. Each one carries an `event`, the `Prob` that the modifier fires — usually
`NodeUtils.getProbability(utils, conditions)` over the conditions the page leaves unexplained:

- `Add(event, table)` — adds the loot of a `LootModel.Table`, rolled when the event happens, so each added item's
  chance is the event's times its own.
- `Remove(event, target)` — removes every item the `Predicate<ItemStack>` accepts; a tag is matched only when the
  predicate accepts every member. The item keeps the rest of its chance — with a non-random event, a row of its own
  where it is gone.
- `Replace(event, target, factory)` — replaces those items with the node the factory builds from the original node and the replacement's `LootChance`: its chance, its chance per roll and, for a tag, the chance of one of its items, but no average, since the replacement's count is the factory's own. Both are shown under a modified node, unless the event always happens.

Modifications apply in order, each to what the previous ones left; an item a modification adds or puts in place is
never matched by a later one. A factory or target that throws leaves the item as it was, logged once. These are the
same modifications ALI's own GLM support and the LootJS module build, so a modifier registered this way is displayed
exactly like a built-in one.

A modifier is **bound** on a page when nothing answers `Match.NO` there and at least one condition — or the modifier itself — answers `Match.YES`. A `NO` given only because the page never has what the condition asks for — no killer on a chest, no tool on a mob — is *weak* (`Verdict.WEAK_NO`): it rules the page out like any other, but an `inverted` condition around it answers `Match.UNKNOWN`. A `YES` that only says an `inverted` condition cannot rule the page out is *weak* too (`Verdict.WEAK_YES`; `PageMatch.weak()` when every `YES` of the modifier is): a modifier bound by a non-weak `YES` on some page is attached only to such pages, and one bound only weakly keeps every page it is bound on. A modifier that comes out `Match.UNKNOWN` everywhere, pointing at nothing in particular and deciding at runtime, is shown only with `showUnboundedGlobalLootModifiers` enabled in the config, since one such modifier can otherwise appear on hundreds of pages; it then lands wherever nothing rules it out.

A bound modifier is also checked against the items of the page before it is attached: it is kept when one of its
modifications targets an item that page can produce, or when the page produces no items at all. A modifier that
matches nothing anywhere is dropped, and the count of those is logged at startup.

## Non-GLM loot injection

If your mod injects loot without the datapack GLM system (including anything on Fabric), do not use this
interface. Use `registerLootModifiers` on `IServerRegistry` instead. Those are `ILootModifier`s — the same
`Modification`s, but bound to a block, an entity type or one loot table by hand instead of being judged per page —
and they are registered directly:

```java
registry.registerLootModifiers((utils) -> MyLootRegistry.all().stream()
        .map((entry) -> (ILootModifier<?>) new MyLootModifier(utils, entry))
        .toList());
```

See the [Registration Reference](Developers-Loot-Info-Registration-Reference).
