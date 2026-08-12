# Nodes and Widgets

The loot tree is made of **data nodes**. A node is built on the server, serialized, and reconstructed and rendered
on the client by a matching **widget**. You only need your own node type when your content does not fit any
existing one — for plain item drops, reuse ALI's `ItemNode`.

## The contract

A node implements `com.yanny.ali.api.IDataNode`:

| Member | Purpose |
|---|---|
| `Identifier getId()` | the node type ID; the key that pairs the node with its widget |
| `TooltipNode getTooltip()` | the tooltip tree of this node |
| `void encode(IServerUtils utils, RegistryFriendlyByteBuf buf)` | writes the node to the network buffer |
| `float getChance()` (default `1`) | used to sort siblings by descending chance |

Every node has **two constructors** by convention:

- a *server* constructor that takes the domain objects and builds the tooltip,
- a *client* constructor `(IClientUtils utils, RegistryFriendlyByteBuf buf)` that reads back exactly what `encode`
  wrote.

Tooltips are not sent inline — they are interned and referenced by ID:

```java
public class MyNode implements IDataNode {
    public static final Identifier ID = Identifier.fromNamespaceAndPath("mymod", "my_node");

    private final TooltipNode tooltip;
    private final float chance;

    public MyNode(float chance, TooltipNode tooltip) {
        this.chance = chance;
        this.tooltip = tooltip;
    }

    public MyNode(IClientUtils utils, RegistryFriendlyByteBuf buf) {
        this.tooltip = utils.getTooltipCache().getNodeById(buf.readVarInt());
        this.chance = buf.readFloat();
    }

    @Override
    public void encode(IServerUtils utils, RegistryFriendlyByteBuf buf) {
        buf.writeVarInt(utils.getTooltipCache().getNodeId(tooltip));
        buf.writeFloat(chance);
    }

    @Override
    public @NotNull TooltipNode getTooltip() {
        return tooltip;
    }

    @Override
    public @NotNull Identifier getId() {
        return ID;
    }

    @Override
    public float getChance() {
        return chance;
    }
}
```

> `encode` and the client constructor must stay in exact sync. A mismatch corrupts everything that follows in the
> buffer, not just your node.

## Nodes with children

For a node that contains other nodes (alternatives, groups, sequences, …), extend
`com.yanny.ali.api.ListNode` instead of implementing `IDataNode` directly. It handles the child list, sorting and
the child part of the encoding; you add your own payload in `encodeNode`, and read it back in the client
constructor after calling `super`.

## The widget

The client side of the pair renders the node. Both halves are registered in `registerClient` under the **same ID**:

```java
@Override
public void registerClient(IClientRegistry registry) {
    registry.registerWidget(MyNode.ID, MyWidget::new);
    registry.registerDataNode(MyNode.ID, MyNode::new);
}
```

- `registerDataNode` takes `(IClientUtils, RegistryFriendlyByteBuf) -> IDataNode` — your client constructor.
- `registerWidget` takes `(IWidgetUtils utils, IDataNode entry, RelativeRect rect, int maxWidth) -> IWidget`.

A widget implements `com.yanny.aci.api.IWidget` (`getRect`, `getDirection`, `render`, `getTooltipComponents`); for
a widget that lays out children, extend `com.yanny.ali.api.ListWidget`, which draws the connecting branch lines
for you. Geometry uses `RelativeRect`, which is positioned relative to its parent.

The same widget is used in EMI, JEI and REI — each viewer integration adapts `IWidget` to its own API, so you do
not write anything viewer-specific.

## Reusing built-in nodes

Before writing your own, check whether one of ALI's existing nodes fits — `ItemNode` (an item or tag with a count
and chance), `EmptyNode`, `AlternativesNode`, `GroupNode`, `SequenceNode`, `ReferenceNode`, `ModifiedNode`. Their
widgets are already registered, so you register nothing on the client.
