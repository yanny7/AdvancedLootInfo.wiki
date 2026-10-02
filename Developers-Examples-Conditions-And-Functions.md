# Example — loot conditions and functions

A complete, minimal plugin that makes ALI display one loot condition and one loot function of your own mod — the
things datapacks call **predicates** and **item modifiers**. Works on every loader. The reference behind every step
is [Registration Reference → Conditions and functions](Developers-Loot-Info-Registration-Reference#conditions-and-functions)
and [Numbers, chances and counts](Developers-Loot-Info-Registration-Reference#numbers-chances-and-counts); this page
only puts the pieces together.

Without a plugin ALI already lists your condition or function, as an *Auto-detected* dump of its fields, but it
cannot tell what it does to the drop. After the steps below the tooltip describes each of them in words, and the
chance and the count shown for the item already include their effect.

## The condition and the function

Say your mod has a condition that passes with some probability, but only while it rains:

```java
package com.example.mymod.loot;

public class RainChanceCondition implements LootItemCondition {
    // type, serializer / codec and constructor as usual
    private final float probability;

    @Override
    public boolean test(LootContext context) {
        return context.getLevel().isRaining() && context.getRandom().nextFloat() < probability;
    }

    public float getProbability() { return probability; }
}
```

and a function that adds a random bonus to the stack count:

```java
package com.example.mymod.loot;

public class AddBonusFunction extends LootItemConditionalFunction {
    // type, serializer / codec and constructor as usual
    private final NumberProvider bonus;

    @Override
    protected ItemStack run(ItemStack stack, LootContext context) {
        stack.grow(bonus.getInt(context));
        return stack;
    }

    public NumberProvider getBonus() { return bonus; }
    public Object getPredicates() { return predicates; }
}
```

As for any other mod content, ALI only needs to be able to read the fields — add getters, or make the fields
accessible some other way. `predicates` is the function's own conditions, inherited from
`LootItemConditionalFunction` (an array on 1.20.1, a `List` from 1.21.1 on — `getValueTooltip` takes either).

## Step 1 — the dependency

Compile against ALI and ACI and keep both **optional** at runtime, exactly as described in
[Getting Started → Depending on ALI](Developers-Getting-Started#depending-on-ali). The classes below are the only
ones allowed to reference ALI.

## Step 2 — translation keys

Every text in an ALI tooltip is a translation key of yours. Declare them once, as an enum:

```java
package com.example.mymod.ali;

import com.yanny.aci.language.ITooltipKey;
import com.yanny.aci.language.Translation;

public enum MyLang implements ITooltipKey {
    RAIN_CHANCE("mymod.ali.condition.rain_chance", "Rain Chance:"),
    ADD_BONUS("mymod.ali.function.add_bonus", "Add Bonus:"),
    PROBABILITY("mymod.ali.value.probability", "Probability: %s"),
    BONUS("mymod.ali.value.bonus", "Bonus: %s"),
    PREDICATES("mymod.ali.value.predicates", "Predicates:"),
    ;

    private final Translation translation;

    MyLang(String key, String english) {
        translation = new Translation(key, english);
    }

    @Override
    public Translation getTranslation() {
        return translation;
    }
}
```

and translate them in your own language file, `assets/mymod/lang/en_us.json`:

```json
{
  "mymod.ali.condition.rain_chance": "Rain Chance:",
  "mymod.ali.function.add_bonus": "Add Bonus:",
  "mymod.ali.value.probability": "Probability: %s",
  "mymod.ali.value.bonus": "Bonus: %s",
  "mymod.ali.value.predicates": "Predicates:"
}
```

A key ending in `:` heads a group of lines; a key with `%s` is one line holding a value. The English text in the
enum is not shown by itself — only what the language file says is.

## Step 3 — the plugin class

```java
package com.example.mymod.ali;

import com.example.mymod.loot.AddBonusFunction;
import com.example.mymod.loot.RainChanceCondition;
import com.yanny.ali.api.AliEntrypoint;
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
    public void registerServer(IServerRegistry registry) {
        registry.registerConditionTooltip(RainChanceCondition.class, MyModTooltips::getRainChanceTooltip);
        registry.registerChanceModifier(RainChanceCondition.class, MyModTooltips::applyRainChance);

        registry.registerFunctionTooltip(AddBonusFunction.class, MyModTooltips::getAddBonusTooltip);
        registry.registerCountModifier(AddBonusFunction.class, MyModTooltips::applyAddBonus);
    }
}
```

- On Forge / NeoForge `@AliEntrypoint` is the whole discovery. On Fabric list the class under the `ali` entrypoint
  in `fabric.mod.json` — see [Making ALI find the plugin](Developers-Getting-Started#making-ali-find-the-plugin).
- `registerCommon` runs on both sides: a key the client does not know is shown untranslated.
- Every class is looked up **exactly**: a subclass of your condition or function needs a registration of its own.

## Step 4 — the tooltips and the numbers

```java
package com.example.mymod.ali;

import com.example.mymod.loot.AddBonusFunction;
import com.example.mymod.loot.RainChanceCondition;
import com.yanny.aci.api.NumberExpr;
import com.yanny.aci.tooltip.TooltipBuilder;
import com.yanny.aci.tooltip.TooltipNode;
import com.yanny.ali.api.IServerUtils;

import java.util.List;

public class MyModTooltips {
    public static TooltipBuilder getRainChanceTooltip(IServerUtils utils, RainChanceCondition condition) {
        return TooltipBuilder.array((b) -> {
            b.add(utils.getValueTooltip(utils, condition.getProbability()).build(MyLang.PROBABILITY));
        }, MyLang.RAIN_CHANCE);
    }

    public static NumberExpr applyRainChance(IServerUtils utils, RainChanceCondition condition, NumberExpr chance,
                                             List<TooltipNode> conditions) {
        return NumberExpr.mul(chance, NumberExpr.constant(condition.getProbability()));
    }

    public static TooltipBuilder getAddBonusTooltip(IServerUtils utils, AddBonusFunction function) {
        return TooltipBuilder.array((b) -> {
            b.add(utils.getValueTooltip(utils, function.getBonus()).build(MyLang.BONUS));
            b.add(utils.getValueTooltip(utils, function.getPredicates()).build(MyLang.PREDICATES));
        }, MyLang.ADD_BONUS);
    }

    public static NumberExpr applyAddBonus(IServerUtils utils, AddBonusFunction function, NumberExpr count,
                                           List<TooltipNode> conditions) {
        return NumberExpr.add(count, utils.convertIntNumber(utils, function.getBonus(), conditions));
    }
}
```

What each part does:

- **`registerConditionTooltip` / `registerFunctionTooltip`** describe the condition or function in words. They
  return a `TooltipBuilder`: `array(children, key)` is a heading with lines under it, and
  `utils.getValueTooltip(utils, value).build(key)` turns any value — a number, a `NumberProvider`, an item, a tag,
  a list of conditions — into a line, using the same rendering ALI uses for vanilla. An empty value (an empty list
  of predicates, say) leaves no line behind. More on building tooltips in [Tooltips](Developers-Tooltips).
- **`registerChanceModifier`** tells ALI what the condition does to the chance of the drop: it gets the chance so
  far, as a fraction, and returns the new one. Without it the chance shown ignores your condition. The rain part
  cannot be known in advance; the tooltip states it, the chance covers the part that can be computed.
- **`registerCountModifier`** does the same for the count: it gets the count so far and returns the new one. Read a
  `NumberProvider` through `utils.convertIntNumber` (or `convertNumber`, whichever one your function calls on it)
  and hand it the `conditions` list you received — a provider that picks its value by a condition records it
  there, so it is shown under its row. If your function has predicates of its own, ALI splits the count into a row
  with and a row without them; you do nothing for it.
- Counts and chances are `NumberExpr` expressions, not plain numbers: build them with the static factories
  (`NumberExpr.constant`, `add`, `mul`, `uniformInt`, …) and the viewer derives the range, the most likely value
  and the chart from them. See [Numbers, chances and counts](Developers-Loot-Info-Registration-Reference#numbers-chances-and-counts).

A function that changes the stack itself rather than its count — enchants it, sets a name or NBT/components —
registers `registerItemStackModifier` instead of (or as well as) a count modifier, so the slot shows the changed
item; a condition or function that only wraps others registers an unwrapper. Both are in the
[Registration Reference](Developers-Loot-Info-Registration-Reference#registeritemstackmodifier).

## Step 5 — check it

Start the game with ALI and a recipe viewer and open a loot table that uses your condition or function. Hovering the
item shows *Rain Chance:* and *Add Bonus:* with their values instead of an *Auto-detected* dump, and the chance and
count lines already include them. A count or chance modifier that throws is logged and turns only that value into
`? (<type>)` — the rest of the loot table is still shown.

Questions: [Discord](https://discord.gg/HauMDpbkNN).
