# Adding Metals

Metals define materials used to generate bars, coins, and pickaxes.

Definitions are stored in JSON files beginning with `metals_`, such as `metals_standard.json`.

Each metal requires only a display name and base value. Item properties and production recipes are generated in Python.

---

## Metal Structure

```json
{
	"gold": {
		"name": "Gold",
		"base_value": 10
	},
	"platinum": {
		"name": "Platinum",
		"base_value": 20
	}
}
```

---

## Identifier

The outer key identifies the metal.

```json
"gold"
```

Each metal must have a unique ID.

The game uses this ID to generate item IDs:

- `gold_bar`
- `gold_coin`
- `gold_pickaxe`

Generated items also store the metal ID in their `material` attribute.

---

## name

The metal's display name.

```json
"name": "Gold"
```

Generated item names combine this name with the item type:

- Gold Bar
- Gold Coin
- Gold Pickaxe

---

## base_value

Controls the base value of generated bars and pickaxes.

```json
"base_value": 10
```

| Generated Item | Base Value |
| --- | --- |
| Bar | Metal's base value |
| Coin | Always `1` |
| Pickaxe | Twice the metal's base value |

Actual Market prices depend on local supply and demand.

Coin purchasing power depends on local prices rather than inheriting the metal's base value.

---

## Generated Items

Every metal generates all three item types.

| Item | ID Format | Weight | Market Category |
| --- | --- | --- | --- |
| Bar | `<metal_id>_bar` | 1 | Material |
| Coin | `<metal_id>_coin` | 0.1 | Coin |
| Pickaxe | `<metal_id>_pickaxe` | 5 | Tool |

These properties are assigned in Python. The current metal loader does not read per-item weights, categories, or recipes from JSON.

Defining a metal creates item definitions, not starting stock.

---

## Production Recipes

| Product | Ingredients | Profession |
| --- | --- | --- |
| 1 Metal Bar | 1 Matching Ore, 1 Coal | Smelter |
| 1 Metal Coin | 1 Matching Bar, 1 Coal | Coinsmith |
| 1 Metal Pickaxe | 1 Matching Bar, 1 Coal, 1 Wood | Blacksmith |

Smelters and Blacksmiths add their products to the settlement's inventory.

Coinsmiths produce only the currency designated by their settlement. Minted coins are added to the settlement's wallet.

---

## Matching Ores

Ore definitions are separate from metal definitions.

Each generated bar references an ore ID matching the metal ID followed by `_ore`.

For example, `gold_bar` requires `gold_ore`.

Adding a metal does not automatically generate its ore. Define the matching ore in an `ores_` file.

---

## Creating a New Metal

Create a file such as `metals_mymod.json`:

```json
{
	"silver": {
		"name": "Silver",
		"base_value": 15
	}
}
```

This generates:

- Silver Bar: `silver_bar`
- Silver Coin: `silver_coin`
- Silver Pickaxe: `silver_pickaxe`

Add its ore to an `ores_` file:

```json
{
	"silver_ore": {
		"name": "Silver Ore",
		"base_value": 7
	}
}
```

The ore's base value is configured independently.

The current ore loader replaces its collection when loading another ore file. Keep all required ore definitions together in one active `ores_` file unless that loader has been changed to merge them.

---

## Using a Metal as Currency

Reference the generated coin ID in a race's `currency` field:

```json
"currency": "silver_coin"
```

Settlements generated for that race will use Silver Coins for local trade and banking.

Generating a coin type alone does not assign it to any civilization.

---

## Pickaxes and Mining

All generated pickaxes use the shared item type `pickaxe`.

Carrying any generated pickaxe satisfies the tool requirement for mining at Mine buildings.

The current mining chance averages regional mineral abundance and the player's Mining skill. Pickaxe material does not currently modify mining success.

---

## Loading Multiple Files

Metal definitions are merged into the game's metal registry.

You can organize metals across multiple `metals_` files.

Use unique IDs. Duplicate IDs overwrite earlier definitions, so do not rely on file loading order.

Separate `bars_` and `coins_` files are no longer used to define these items.

---

## Troubleshooting

### My metal items are not appearing

Check that:

- The filename begins with `metals_` and ends in `.json`.
- Each definition includes `name` and `base_value`.
- You generated a new world after making changes.

### The items exist but are not in the Market

Item generation does not create inventory stock.

The settlement needs the relevant workers and ingredients before production can succeed.

### Smelters cannot produce the new bar

Confirm that the matching ore exists and its ID follows the `<metal_id>_ore` format.

The settlement also needs Coal and Smelters.

### Blacksmiths are not producing pickaxes

Check that the settlement has Blacksmiths, matching Bars, Coal, and Wood.

Other professions may consume these ingredients first. A Blacksmith may also randomly attempt a recipe whose ingredients are unavailable.

### Coinsmiths are not producing the new coin

Coinsmiths produce their settlement's designated currency.

Check the race's `currency` field and ensure the settlement has matching Bars and Coal.

### Custom weights or recipes are ignored

The current generated item classes define weights, recipes, categories, and value multipliers in Python.

Changing those properties requires updating the corresponding classes.

### A different pickaxe material does not improve mining

Material-specific mining bonuses are not currently implemented. Any generated pickaxe meets the tool requirement.