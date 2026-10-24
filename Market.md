# Overview

Markets are settlement buildings where the player can trade goods with the local economy.

Markets provide access to items produced by local professions and stored within the settlement's economy, as well as items sold by the player.

The items available, prices, and currency used by a Market depend on the settlement.

Availability is not guaranteed. A settlement must produce an item or acquire it through trade before it can sell it.

***

# Trading

The Market popup contains two tabs:

- **Buy:** Items available from the settlement.
- **Sell:** Items in the player's inventory.

The popup displays both the settlement's available currency and the player's balance in that currency.

***

## Buying Items

The player can select an available item and click **Buy Item** to purchase one unit.

When buying an item:

1. The Market checks whether the item is available.
2. The game checks whether the player has enough settlement currency.
3. The payment is transferred from the player to the settlement.
4. The item is removed from the settlement's inventory.
5. The item is added to the player's inventory.

The Buy list displays:

- Item name
- Available quantity
- Current price
- Creator, when recorded

Purchased items contribute to the player's encumbrance.

***

## Selling Items

The player can select an item from their inventory and click **Sell Item** to sell one unit.

When selling an item:

1. The game checks whether the player has the item.
2. The game checks whether the settlement can afford it.
3. The item is transferred to the settlement's inventory.
4. Payment is transferred from the settlement to the player's wallet.

The Sell list displays:

- Item name
- Carried quantity
- Current price

A settlement must have enough currency available to purchase an item from the player.

***

## Item Filters

A category dropdown above the tabs filters both the Buy and Sell lists.

Items can belong to multiple categories. For example, a pickaxe may appear under both **Tools** and **Pickaxes**.

Selecting **All** displays every available item, including items without categories.

Both lists have vertical scrollbars.

***

# Currency

Each Market uses the currency associated with its settlement.

Examples:

- Humans use Gold Coins.
- Dwarves use Platinum Coins.

The player and each settlement maintain separate currency balances.

Coins have a base value of 1. Their purchasing power depends on local item prices.

Foreign currency can be exchanged at Banks.

***

# Settlement Wealth

Each settlement has its own currency reserves.

A settlement's ability to purchase items from the player depends on its available balance.

If a settlement runs out of currency, it cannot purchase additional items until it gains more. Currency can enter the settlement through player purchases and local coin production.

***

# Market Pricing

Item prices are determined by the settlement economy.

An item's current value is affected by:

- Base item value
- Local supply
- Local demand

Base value is a starting point, not a guaranteed selling price.

***

## Supply

Supply represents the quantity of an item available within a settlement.

Abundant items tend to become less valuable, while scarce items can become more valuable.

For example, a settlement with many miners may accumulate enough ore to drive its price well below its base value.

***

## Demand

Demand increases when professions require ingredients that are unavailable or insufficiently supplied.

For example, Smelters require coal to produce metal bars. If coal is unavailable, their attempted production increases demand for coal.

Blacksmiths require metal bars, coal, and wood to produce pickaxes. Shortages of these ingredients can limit pickaxe availability.

***

# Item Availability

Market stock depends on local production and trade.

Having workers in a profession does not guarantee that their products will be available. Production also depends on resources, ingredients, and competing uses for those ingredients.

For example:

- Miners gather ore.
- Smelters consume ore and coal to produce bars.
- Coinsmiths consume bars and coal to produce currency.
- Blacksmiths consume bars, coal, and wood to produce pickaxes.

Coinsmiths and Blacksmiths compete for some of the same materials. Production order can therefore affect which goods reach the Market.

***

# Regional Trade

Each settlement has its own economy based on:

- Natural resources
- Available professions
- Production output
- Local supply and demand
- Available currency

Because settlements produce different goods and have different needs, prices vary between locations.

The player can buy or gather goods where they are abundant and transport them to settlements where they are more valuable.

For example, a mining settlement may offer pickaxes but pay little for ore. Selling that ore elsewhere may earn more, at the cost of travel time, supplies, and carrying weight.

A profitable trade also requires the destination settlement to have enough currency to purchase the goods.