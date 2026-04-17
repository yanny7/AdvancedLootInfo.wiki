# Configuration

Configuration file is located in standard config directory in `ali` folder and is using JSON format.

## Json Schema

You can use JsonSchema in your editor like VScode to validate configuration while editing it.
JSON Schema is available [here](https://github.com/yanny7/AdvancedLootInfo/blob/master/ali_config.schema.json)

## Options

- `blockCategories` - List of loot categories for blocks. See more in [Format](#format).
- `entityCategories` - List of loot categories for entities (mobs). See more in [Format](#format).
- `gameplayCategories` - List of loot categories associated with gameplay mechanics (e.g., fishing, chest loot). See more in [Format](#format).
- `tradeCategories` - List of loot categories associated with trading. See more in [Format](#format).
- `disabledEntities` - List of entities that will not be used for gathering loot tables. Used for entities that cause crash when used by ALI.
- `logMoreStatistics` - If true, prints more statistical information in console about loot tables. For debug purposes.
- `showInGameNames` - If true, item/blocks/effects... are shown translated. If false ResourceLocation/Identifier is used.

### Format

All categories have this common properties:

- `key` - The unique ResourceLocation identifier for this category (e.g., 'ali:plant_loot').
- `type` - The category type (BLOCK, ENTITY, GAMEPLAY or TRADE).
- `icon` - The ResourceLocation ID of the item used as the display icon
- `hide` - If true, this category will be hidden from the UI. When set on server, no loot data are sent to client.
- `catalysts` - List of ingredients used as `catalyst` for category (e.g. Fishing Rod → Fishing Loot Category)

#### Block and Entity Category

- `classes` - An array of fully qualified Java class names (FQN) used to match blocks or entities.

#### Gameplay and Trade Category

- `pattern` - An array of regular expressions (regex) used to match loot table Resource Locations.

> **_NOTE:_** Please note that the sequence of entries is _**critical**_. Blocks, entities, or loot tables are processed by the first matching category encountered.

