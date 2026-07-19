# Overview

Markets are settlement buildings where the player can trade goods with the local economy.

Each settlement contains a Market that provides access to items produced by local professions and stored within the settlement's economy.

The items available, prices, and currency used by a Market depend on the settlement.

***

# Trading

The player can interact with a Market to:

* Buy items from the settlement
* Sell items to the settlement

***

## Buying Items

The player can purchase available items from the settlement's inventory.

When buying an item:

1. The Market checks if the settlement has the item available.
2. The player pays the settlement using the settlement's currency.
3. The item is removed from the settlement's inventory.
4. The item is added to the player's inventory.
5. The settlement receives the payment.

The Market displays:

* Item name
* Available quantity
* Current price
* Creator (Unused Currently)

***

## Selling Items

The player can sell items from their inventory to the settlement.

When selling an item:

1. The player gives the item to the settlement.
2. The settlement pays the player using its currency.
3. The item is added to the settlement's inventory.
4. The player's currency increases.

A settlement must have enough currency available to purchase items from the player.

***

# Currency

Each Market uses the currency associated with its settlement.

Examples:

* Humans use Gold Coins
* Dwarves use Platinum Coins

The player and each settlement maintain separate currency balances.

***

# Settlement Wealth

Each settlement has its own currency reserves.

A settlement's ability to purchase items from the player depends on the amount of currency available in its treasury.

If a settlement runs out of currency, it cannot purchase additional items until it gains more.

***

# Market Pricing

Item prices are determined by the settlement economy.

An item's current value is affected by:

* Base item value
* Local supply
* Local demand

***

## Supply

Supply represents the quantity of an item available within a settlement.

Items with a high supply become less valuable.

Items with a low supply become more valuable.

Example:

A settlement with many miners may have a large supply of ore, causing ore prices to decrease.

***

## Demand

Demand represents the need for items within the settlement.

Demand increases when professions require items that are unavailable or insufficiently supplied.

Example:

A Smelter requires coal to produce metal bars. If coal is unavailable, demand for coal increases, causing its value to rise.

***

# Regional Trade

Each settlement has a unique economy based on:

* Natural resources
* Available professions
* Production output
* Local demand

Because settlements produce different goods and have different needs, item prices vary between locations.

This allows the player to trade items between settlements for profit.