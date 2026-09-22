# Registration Reference

Everything below is registered from `registerServer(IServerRegistry registry)` unless stated otherwise. Read
[Tooltips](Developers-Tooltips) first — it explains `TooltipBuilder` and the difference between exact-class category
lookup and superclass-walking value lookup. The AWI-specific registrations on this page are all **exact-class**:
each of them maps one-to-one to an entry in a vanilla worldgen registry, so register every concrete class you
ship; registering a shared abstract base does nothing.

> **Availability differs by Minecraft version.** The API follows vanilla: a registration method only exists where
> the vanilla concept exists. When in doubt, check the `IServerRegistry` interface in the jar you compile against.

Each registration has a matching getter on `IServerUtils`, which is how you recurse into a nested value from
inside your own tooltip (`utils.getPlacementModifierTooltip(utils, modifier)`,
`utils.getBlockPredicateTooltip(utils, predicate)`, …).

## Tooltips

They share one shape — the key of the type plus a `BiFunction<IServerUtils, T, TooltipBuilder>`:

```java
registry.registerPlacementModifierTooltip(MyPlacement.class, MyTooltips::getMyPlacementTooltip);
```

```java
public static TooltipBuilder getMyPlacementTooltip(IServerUtils utils, MyPlacement placement) {
    return TooltipBuilder.array((b) -> {
        b.add(utils.getValueTooltip(utils, placement.count()).build(Lang.Branch.COUNT));
        b.add(utils.getBlockPredicateTooltip(utils, placement.predicate()));
    }, MyLang.PlacementModifier.MY_PLACEMENT);
}
```

The key is the `Class` for every category except features — see [Features](#features) below.

| Method | Describes |
|---|---|
| `registerFeatureTooltip` | a `Feature` (up to 26.2 a `FeatureConfiguration`) — see [Features](#features) |
| `registerPlacementModifierTooltip` | a `PlacementModifier` |
| `registerIntProviderTooltip` | an `IntProvider` |
| `registerFloatProviderTooltip` | a `FloatProvider` |
| `registerHeightProviderTooltip` | a `HeightProvider` |
| `registerBlockPredicateTooltip` | a `BlockPredicate` |
| `registerBlockStateProviderTooltip` | a `BlockStateProvider` |
| `registerRuleTestTooltip` | a `RuleTest` |
| `registerStructureProcessorTooltip` | a `StructureProcessor` |
| `registerFeatureSizeTooltip` | a `FeatureSize` |
| `registerTrunkPlacerTooltip` | a `TrunkPlacer` |
| `registerFoliagePlacerTooltip` | a `FoliagePlacer` |
| `registerRootPlacerTooltip` | a `RootPlacer` |
| `registerTreeDecoratorTooltip` | a `TreeDecorator` |

Returning `TooltipBuilder.empty()` is a valid answer for a type that carries nothing worth showing — vanilla's
`BiomeFilter` does exactly that. Leaving a type unregistered instead makes it fall through to the JSON dump.

## Features

> **From 26.3.** Vanilla merged a feature and its configuration into one object: `FeatureConfiguration` and
> `ConfiguredFeature` are gone, each feature type is its own record holding what used to be its config, and the
> `worldgen/configured_feature` registry became `worldgen/feature`.

Because of that, the two feature registrations are the only ones **not** keyed by a `Class`. A feature has no
dedicated type object, and what the `worldgen/feature_type` registry holds is its `MapCodec`, so that is the key:

```java
registry.registerFeatureTooltip(MyFeature.CODEC, MyTooltips::getMyFeatureTooltip);
registry.registerFeatureBlockCollector(MyFeature.CODEC, MyCollectors::collectMyFeature);
```

```java
public static TooltipBuilder getMyFeatureTooltip(IServerUtils utils, MyFeature feature) {
    return TooltipBuilder.array((b) -> {
        b.add(utils.getValueTooltip(utils, feature.block()).build(MyLang.Branch.BLOCK));
        b.add(utils.getBlockPredicateTooltip(utils, feature.canReplace()));
    }, MyLang.Feature.MY_FEATURE);
}
```

Pass the same `MapCodec` constant you registered in `worldgen/feature_type`; AWI looks a feature up by
`feature.codec()`.

Up to 26.2 both methods take a `Class<? extends FeatureConfiguration>` instead, and the tooltip describes the
configuration rather than the feature.

## Block collectors

A tooltip describes a feature; a **collector** says which blocks it can place. That is what fills the block slots
under the feature and what makes the feature findable when a player looks that block up — a feature with no
collected blocks has no children left, and a node with no children is dropped from the tree, so it is not
displayed at all.

```java
registry.registerFeatureBlockCollector(MyFeature.CODEC, (utils, feature) ->
        List.of(Either.left(feature.block()), Either.right(MyTags.MY_BLOCKS)));
```

| Method | Returns | For |
|---|---|---|
| `registerFeatureBlockCollector` | `List<Either<Block, TagKey<Block>>>` | a `Feature` (up to 26.2 a `FeatureConfiguration`) |
| `registerStateProviderBlockCollector` | `List<Block>` | a `BlockStateProvider` |
| `registerRootPlacerBlockCollector` | `List<Block>` | a `RootPlacer` |
| `registerTreeDecoratorBlockCollector` | `List<Block>` | a `TreeDecorator` |

Only the feature family can return a **tag**. A tag survives to the client as a tag and becomes one cycling slot
named after it, instead of one slot per member — return `Either.right(tag)` rather than expanding it yourself. The
other three families cannot express a tag, so they return plain blocks.

Inside a collector, reach nested values through `utils.collectBlocks(utils, …)`, which is overloaded for all four
families. A feature that contains **another feature** must be descended into through the same mechanism, otherwise
the nested feature's blocks are lost.

> **From 26.3.** A nested feature is a `Holder<PlacedFeature>`, so reach the feature through
> `placed.value().feature().value()` — check `isBound()` on both hops first. A feature that holds a block state
> provider holds a `Holder<BlockStateProvider>` too; unwrap it with `value()` before calling
> `utils.collectBlocks`. Tooltips need no unwrapping: a `Holder` passed to `getValueTooltip` renders its value.

**Register a collector even when your feature places no blocks of its own.** The descent into nested features
happens inside the collector, so a feature left unregistered contributes nothing *and* cuts off everything nested
below it.

## Placement summary propagators

The three lines at the top of a placed feature — *Attempts Per Chunk*, *Chance*, *Height* — are not read off the
tooltips. They are computed by walking the feature's placement modifiers and merging what each contributes. A
modded placement modifier that changes the count, the chance or the height should say so, or the feature is
summarized as if the modifier were not there.

### `registerPlacementPropagator`

The main extensibility point. Returns a `PlacementContribution`, which fills at most one of the three axes:

```java
registry.registerPlacementPropagator(MyRarityFilter.class, (utils, modifier, ctx) ->
        PlacementContribution.ofChance(new RangeValue(100f / modifier.chance())));

registry.registerPlacementPropagator(MyCountPlacement.class, (utils, modifier, ctx) ->
        PlacementContribution.ofCount(utils.getIntSpan(utils, modifier.count())));

registry.registerPlacementPropagator(MyHeightPlacement.class, (utils, modifier, ctx) ->
        PlacementContribution.ofHeight(utils.getHeightSpan(utils, modifier.height(), ctx)));
```

Use `PlacementContribution.EMPTY` for a modifier that affects none of the three (a filter, a scan, a spread).

Merging follows vanilla semantics: the **first** count and the **first** height win, while chances **compound**
(`p1 × p2`). The `ColumnContext` third argument carries the dimension's `minY` and height, and resolves a
`VerticalAnchor` without a world (`ctx.resolveY(anchor)`).

### `registerIntSpanPropagator` / `registerHeightSpanPropagator`

Only needed if your modifier hands its count or height to a **provider of your own**. Registering the provider
lets any modifier that uses it — yours or vanilla's — be summarized.

```java
registry.registerIntSpanPropagator(MyIntProvider.class, (utils, provider) ->
        new CountSpan(new RangeValue(provider.min(), provider.max()), Kind.UNIFORM));

registry.registerHeightSpanPropagator(MyHeightProvider.class, (utils, provider, ctx) ->
        HeightSpan.of(new RangeValue(ctx.resolveY(provider.min()), ctx.resolveY(provider.max())),
                      bestBand, Kind.UNIFORM));
```

- `CountSpan(range, kind, details)` — the range of attempts, the shape of its distribution (`Kind.UNIFORM`,
  `TRAPEZOID`, …), and optionally the modifier's own tooltip, shown when the range cannot be computed. For a
  provider whose result depends on the world (noise, terrain), report `Kind.UNKNOWN` with the details rather than
  inventing a range.
- `HeightSpan.of(range, bestBand, kind)` — the Y range plus the band with the highest chance (for a peaked
  distribution, the single most likely Y). `HeightSpan.relativeTo(heightmap)` is the answer for a height that is
  relative to terrain, `HeightSpan.unknown()` for one that cannot be resolved.

## Value types

`registerValueTooltip` is the shared, superclass-aware tier — it is on the core registry, not AWI-specific:

```java
registry.registerValueTooltip(MyPayload.class, (utils, value) -> TooltipBuilder.array((b) -> {
    b.add(utils.getValueTooltip(utils, value.block()).build(MyLang.Value.BLOCK));
    b.add(utils.getValueTooltip(utils, value.radius()).build(MyLang.Value.RADIUS));
}));
```

Use it for your own records and data holders that appear *inside* another tooltip. Enums, collections, optionals,
numbers, `Holder`s, tags, block states and the like are already handled — do not register those. See
[Tooltips](Developers-Tooltips).

### `registerEnumTranslation`

Optional. An enum is already displayed through a translation key derived from its class name; this only replaces
the namespace and the derived part with ones you choose:

```java
registry.registerEnumTranslation(MyMode.class, "mymod", "my_mode");   // mymod.enum.my_mode.fast
```

See [Tooltips → Enum values](Developers-Tooltips#enum-values) for the key shape and the fallback behaviour.
