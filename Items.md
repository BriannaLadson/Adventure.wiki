# Items

Items are objects that characters can gather, produce, consume, trade, carry, or equip.

Most resources stack by item type. Unique objects, such as maps, have individual properties.

Characters store ordinary items in their inventories and coins in their wallets.

---

## Viewing Items

Open the Character Sheet with **@**, then select **Inventory**.

- **Items** lists carried items.
- **Wallet** lists carried currencies.

Select an item to view its quantity, base value, description, and available actions.

Consumable items also display their effects on the current character's needs.

---

## Item Properties

### Value

An item's base value provides a starting point for Market pricing.

Actual prices change with the settlement economy, so the same item can have different prices in different towns.

Coins have a base value of 1 for local transactions. Currency exchange uses the relative values of their constituent metals.

### Weight

Carried items and coins contribute to encumbrance.

Strength determines carrying capacity. Carrying too much slows movement, while extreme over-encumbrance can prevent movement.

Equipping an item does not remove its weight.

See [Skills & Encumbrance](Skills-&-Encumbrance) for more information.

### Categories

Items can belong to multiple categories, which filter the Market's Buy and Sell lists.

For example, a pickaxe can belong to both **Tools** and **Pickaxes**.

Items without categories remain visible under **All**.

### Need Effects

Consumable effects depend on the character's dietary profile, which is determined by ancestry.

An item that sustains one character may not sustain another. Some items can also reduce a need rather than restore it.

Check the effects shown in the item's information window before consuming unfamiliar supplies.

---

## Consuming Items

Select a compatible item in the inventory and choose **Consume**.

Consumption removes one item and applies its need effects. Needs cannot increase beyond their maximum values.

The player also automatically consumes suitable carried supplies during hourly need updates when a need reaches the automatic-consumption threshold.

Food and drink carried as crafting ingredients can therefore be consumed to satisfy needs.

See [Needs](Needs) for more information.

---

## Dropping and Picking Up Items

Items can currently be dropped while inside a town's local map.

Choose **Drop** from the item's information window. For stacks, choose how many to drop.

Dropped items remain at the character's local tile. Ground items are shown with an **\*** marker.

Stand on the tile and press **g** to open the pickup window.

Dropping items is currently unavailable on the overworld and in wilderness local maps.

---

## Held Equipment

The item information window includes a **Held Equipment** section for inventory items.

Available controls include:

- **Auto-equip** to let the game choose a hand
- **Equip** to place an item in a selected free hand
- **Unequip** to stop holding an item

Equipped copies remain part of the carried inventory. The window shows how many copies are unequipped and which hands hold equipped copies.

Items with durability display their current and maximum durability. Broken items cannot be equipped.

---

## Item Groups

### Raw Materials

Resources obtained through gathering, hunting, mining, or trade.

Examples include:

- Animal carcasses
- Wood
- Ore
- Water
- Fruit

Regional resources and biome conditions affect what can be gathered.

### Processed Materials

Materials produced by transforming other resources.

Examples include:

- Animal hides
- Animal leather
- Coal
- Ink
- Parchment
- Metal bars

These support further production chains, including cartography, toolmaking, and coin minting.

### Consumables

Items that can satisfy needs, depending on dietary compatibility.

Examples include:

- Fruit
- Animal meat
- Water
- Wine

The game generates fruit-specific wine varieties.

### Tools

Tools support activities such as mining.

Metal-specific pickaxes are generated from the game's metal definitions. Blacksmiths can produce them through crafting.

### Maps

Maps are individual objects containing:

- A destination name
- Recorded overworld coordinates
- A Cartography level
- A creator, when provided

Read the recorded coordinates in the map's description.

Coordinates may be inaccurate. A map provides information rather than automatic travel or guaranteed discovery.

See [Exploration & Maps](Exploration-&-Maps) for details.

### Currency

Coins are used for purchases, banking, and currency exchange.

Each settlement uses a designated currency. Characters can carry multiple currencies in their wallets, but local purchases require the settlement's currency.

Carried coins contribute to encumbrance.

See [Banks](Banks) for exchange and checking-account information.

---

## Crafting Materials

Crafting reactions define the ingredients consumed and products created.

Examples of production chains include:

| Process | Materials | Products |
| --- | --- | --- |
| Butchering | Animal carcass | Matching hides and meat |
| Tanning | Animal hide | Matching leather |
| Paper making | Animal hide | Matching parchment |
| Wood burning | Wood | Coal |
| Ink making | Coal | Ink |
| Smelting | Matching ore and coal | Metal bars |
| Coin minting | Matching bars and coal | Coins |
| Blacksmithing | Matching bars, coal, and wood | Metal pickaxes |
| Brewing fruit wine | Matching fruit and water | Fruit wine |
| Cartography | Parchment and ink | Map |

Exact quantities depend on the reaction.

Both players and NPCs use materials from their inventories. Missing ingredients can prevent production, while purchasing supplies depends on availability and affordability.

---

## Generated Item Variants

### Animal Products

Animal definitions generate species-specific:

- Carcasses
- Hides
- Meat
- Leather
- Parchment

Butchering yields depend on the animal's configured hide and meat quantities.

### Metal Products

Each metal generates matching bars, coins, and pickaxes.

| Metal | Example Products |
| --- | --- |
| Gold | Gold Bar, Gold Coin, Gold Pickaxe |
| Platinum | Platinum Bar, Platinum Coin, Platinum Pickaxe |

Bars use the metal's configured base value. Pickaxes use twice that value, while coins have a base value of 1.

### Fruit Products

Fruit definitions generate corresponding fruit items and wine varieties.

Brewing reactions use the matching fruit and water.