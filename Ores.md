# Adding Ores

Ores are raw materials gathered by settlement Miners and by players mining at Mine buildings.

Smelters consume ores and Coal to produce matching metal bars.

Ore definitions are stored in JSON files beginning with `ores_`, such as `ores_standard.json`.

---

## Ore Structure

```json
{
	"gold_ore": {
		"name": "Gold Ore",
		"base_value": 5
	},
	"platinum_ore": {
		"name": "Platinum Ore",
		"base_value": 10
	}
}
```

---

## Identifier

The outer key identifies the ore.

```json
"gold_ore"
```

Each ore must have a unique ID.

Generated metal bars expect an ore ID matching the metal ID followed by `_ore`.

For example:

| Metal ID | Required Ore ID | Generated Bar ID |
| --- | --- | --- |
| `gold` | `gold_ore` | `gold_bar` |
| `platinum` | `platinum_ore` | `platinum_bar` |
| `silver` | `silver_ore` | `silver_bar` |

---

## name

The ore's display name.

```json
"name": "Gold Ore"
```

This name appears in inventories and Market lists.

---

## base_value

The starting value used for Market pricing.

```json
"base_value": 5
```

Actual prices depend on local supply and demand. An abundant ore may sell for less than its base value.

Ore values are configured independently of metal values.

---

## Item Properties

The current Ore class assigns these properties in Python:

| Property | Value |
| --- | --- |
| Weight | `1` |
| Market categories | `Material`, `Ore` |

The ore JSON loader reads only `name` and `base_value`. It does not read custom weights, categories, biome restrictions, or rarity settings.

---

## Settlement Mining

The Miner profession produces ore based on:

- The number of active Miners
- Regional mineral abundance

For each unit produced, an ore is randomly selected from the loaded ore definitions.

Ores currently have equal selection chances. They are not restricted to particular biomes or deposits.

Produced ore enters the settlement's inventory and becomes available for trade or further production.

---

## Player Mining

Players can mine at Mine buildings while carrying a pickaxe.

Mining sessions can be selected from 1–24 hours.

Each mining interval provides a chance to collect one randomly selected ore. Success chance averages regional mineral abundance and the player's Mining skill:

```python
mining_chance = min(100, (mineral + mining_level) / 2)
```

Collected ore is placed directly into the player's inventory and contributes to encumbrance.

Mining advances game time, grants Mining XP, and processes character needs.

---

## Smelting

Generated metal bars require:

- 1 matching Ore
- 1 Coal

For example:

| Ingredients | Product |
| --- | --- |
| 1 Gold Ore, 1 Coal | 1 Gold Bar |
| 1 Platinum Ore, 1 Coal | 1 Platinum Bar |

The metal definition generates the bar and its recipe. Defining an ore alone does not create a corresponding metal or bar.

---

## Creating a New Ore

Add a new definition to your active ore file:

```json
"silver_ore": {
	"name": "Silver Ore",
	"base_value": 7
}
```

To support smelting, also add the matching metal to a `metals_` file:

```json
{
	"silver": {
		"name": "Silver",
		"base_value": 15
	}
}
```

This creates Silver Bars, Coins, and Pickaxes, with Silver Bars requiring `silver_ore`.

Adding the ore also makes it eligible for random selection by settlement Miners and player mining.

---

## Loading Multiple Files

The current loader replaces the ore collection each time it processes an `ores_` file.

Keep all required ore definitions together in one active file unless the loader has been changed to merge definitions.

Do not rely on multiple ore files being combined.

---

## Troubleshooting

### My ore is not appearing

Check that:

- The filename begins with `ores_` and ends in `.json`.
- The definition includes `name` and `base_value`.
- Another ore file is not replacing the collection.
- You generated a new world after making changes.

Mining output is random, so a particular ore may not appear immediately.

### Smelters are not using my ore

Check that a matching metal definition exists.

For a metal named `silver`, the generated bar requires the exact ore ID `silver_ore`.

The settlement also needs Smelters and Coal.

### My ore appears in unexpected regions

Ores currently have no biome or regional deposit restrictions.

Regional mineral abundance affects output or success chance, not which ore types can be selected.

### My ore sells for very little

High local supply can reduce its price.

Mining settlements may produce large ore stocks. Another settlement may offer a better price, provided it has enough currency to purchase the ore.

### Custom weight or rarity settings do nothing

The current loader does not read those fields. Supporting them requires Python changes.