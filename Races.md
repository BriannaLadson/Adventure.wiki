# Adding Races

Races define ancestry traits and the settings used to generate civilizations and settlements in _Adventure_.

A race defines:

- Its display name
- Civilization and settlement generation settings
- Name Systems
- Valid settlement biomes
- Overworld settlement appearance
- Capital and settlement buildings
- Profession populations
- Currency and starting settlement funds
- Character needs and dietary profile

Race definitions are stored in files beginning with `races_`, such as `races_standard.json`.

---

## Complete Example

This example uses existing Human Name Systems, dietary profiles, buildings, professions, and currency.

```json
{
	"human": {
		"name": "Human",
		"civilization_number": 20,
		"civilization_name_systems": [
			"human_civilization_names"
		],
		"settlement_number": 10,
		"settlement_biomes": [
			"lowlands",
			"wetlands",
			"drylands",
			"coldlands",
			"hotlands",
			"highlands"
		],
		"settlement_char": "H",
		"settlement_char_color": "#000000",
		"settlement_name_systems": [
			"human_settlement_names"
		],
		"capital_buildings": {
			"market_building": {
				"min_quantity": 1,
				"max_quantity": 1,
				"priority": 100
			},
			"bank_building": {
				"min_quantity": 1,
				"max_quantity": 1,
				"priority": 100
			},
			"mine_building": {
				"min_quantity": 1,
				"max_quantity": 1,
				"priority": 100
			}
		},
		"settlement_buildings": {
			"market_building": {
				"min_quantity": 1,
				"max_quantity": 1,
				"priority": 100
			},
			"bank_building": {
				"min_quantity": 1,
				"max_quantity": 1,
				"priority": 100
			},
			"mine_building": {
				"min_quantity": 1,
				"max_quantity": 1,
				"priority": 100
			}
		},
		"settlement_professions": {
			"hunter": [0, 100],
			"butcher": [0, 100],
			"ink_maker": [0, 100],
			"tanner": [0, 100],
			"tree_cutter": [0, 100],
			"paper_maker": [0, 100],
			"wood_burner": [0, 100],
			"cartographer": [0, 5],
			"miner": [0, 100],
			"smelter": [0, 100],
			"coinsmith": [0, 100],
			"water_collector": [0, 100],
			"forager": [0, 100],
			"brewer": [0, 30],
			"blacksmith": [0, 10]
		},
		"currency": "gold_coin",
		"settlement_currency": [0, 1000],
		"needs": {
			"hunger": {
				"max": 100,
				"decay": 1
			},
			"thirst": {
				"max": 100,
				"decay": 1
			}
		},
		"dietary_profile": "human_dietaryprofile"
	}
}
```

All fields shown above are required by the current race loader, even when a collection is empty.

---

## Race Identifier

The outer key identifies the race.

```json
"human"
```

Each race must have a unique ID. Character ancestry references this ID.

---

## name

The race's display name.

```json
"name": "Human"
```

---

## civilization_number

Controls how many civilizations are generated for the race.

```json
"civilization_number": 20
```

Set this to `0` to prevent civilizations from being generated for that race.

---

## civilization_name_systems

Lists Name System IDs available for civilization names.

```json
"civilization_name_systems": [
	"human_civilization_names"
]
```

One listed system is randomly selected when generating a civilization.

Provide at least one valid Name System when the race generates civilizations.

---

## settlement_number

Controls how many ordinary settlement placement attempts are made per civilization.

```json
"settlement_number": 10
```

A separate capital placement attempt is also made.

Placement can fail if the selected tile is occupied or belongs to an unsuitable biome. This value does not guarantee a particular number of settlements.

---

## settlement_biomes

Lists the biomes where the race's settlements and capitals may be placed.

```json
"settlement_biomes": [
	"lowlands",
	"highlands"
]
```

Biome IDs must match definitions in `world_settings.json`.

---

## settlement_char

The character used to represent settlements on the overworld map.

```json
"settlement_char": "H"
```

Use a single character.

---

## settlement_char_color

The color of the settlement's overworld character.

```json
"settlement_char_color": "#000000"
```

Use a valid hexadecimal color.

---

## settlement_name_systems

Lists Name System IDs available for settlement names.

```json
"settlement_name_systems": [
	"human_settlement_names"
]
```

One listed system is randomly selected when generating a settlement.

Provide at least one valid Name System when settlements can be generated.

---

## capital_buildings

Defines building placement rules for capitals.

```json
"capital_buildings": {
	"market_building": {
		"min_quantity": 1,
		"max_quantity": 1,
		"priority": 100
	}
}
```

Each entry references a registered building type.

| Field | Purpose |
| --- | --- |
| `min_quantity` | Minimum requested building count |
| `max_quantity` | Maximum requested building count |
| `priority` | Placement priority supplied to the town generator |

Actual placement depends on the town generator and available space.

---

## settlement_buildings

Defines building placement rules for ordinary settlements using the same format as `capital_buildings`.

```json
"settlement_buildings": {
	"market_building": {
		"min_quantity": 1,
		"max_quantity": 1,
		"priority": 100
	},
	"mine_building": {
		"min_quantity": 1,
		"max_quantity": 1,
		"priority": 100
	}
}
```

Capital and ordinary settlement rules are selected separately. Capital rules do not automatically inherit ordinary settlement rules.

Current building IDs include:

- `market_building`
- `bank_building`
- `mine_building`

Adding a new building ID here does not implement a new building type or interaction. Those require corresponding Python definitions.

---

## settlement_professions

Defines worker population ranges for each profession.

```json
"settlement_professions": {
	"miner": [50, 100],
	"smelter": [50, 100],
	"blacksmith": [5, 25]
}
```

Each range contains an inclusive minimum and maximum. A worker count is randomly selected for each settlement.

- `[0, 10]` allows a profession to have no workers.
- `[5, 25]` ensures at least five assigned workers.
- An omitted profession has no assigned workers.

Profession IDs must match registered professions. Available ingredients and regional resources also affect actual production.

---

## currency

Defines the currency used by the race's settlements.

```json
"currency": "gold_coin"
```

The ID must reference a generated coin type. For example, defining the metal `gold` generates `gold_coin`.

This currency is used for local trade, banking, and coin production.

---

## settlement_currency

Defines the range of starting currency assigned to each settlement.

```json
"settlement_currency": [0, 1000]
```

The amount is randomly selected between the inclusive minimum and maximum.

Initial production cycles can subsequently add currency through Coinsmith production.

---

## needs

Defines the needs associated with this ancestry.

```json
"needs": {
	"hunger": {
		"max": 100,
		"decay": 1
	},
	"thirst": {
		"max": 100,
		"decay": 1
	}
}
```

Each need contains:

| Field | Purpose |
| --- | --- |
| `max` | Maximum need value |
| `decay` | Amount lost during each hourly need update |

Characters inherit need definitions from their ancestry.

The standard Human and Dwarf definitions both use Hunger and Thirst. Their dietary profiles differ in how Thirst is restored.

---

## dietary_profile

References a dietary profile defined in a `dietaryprofiles_` file.

```json
"dietary_profile": "human_dietaryprofile"
```

Dietary profiles determine which items restore needs and by how much.

In the standard data:

- Humans restore Thirst with Water.
- Dwarves restore Thirst with Wine.

Each character must have dietary options capable of satisfying all its generated needs.

---

## Character Ancestry

Characters store ancestry as ratios referencing race IDs.

For example, a character may have entirely Human ancestry or mixed ancestry.

The current player creation screen selects one race, producing a character with 100% ancestry from that race. The underlying character system supports mixed ancestry and generates need definitions and dietary traits from it.

---

## Creating a New Race

1. Copy a complete existing race definition.
2. Give it a unique ID and display name.
3. Adjust civilization, settlement, building, and profession settings.
4. Assign valid Name Systems, currency, and dietary profile IDs.
5. Define needs that its dietary profile can satisfy.
6. Generate a new world to test the changes.

---

## Multiple Race Files

The current loader replaces the race collection each time it processes a `races_` file. It does not merge race definitions across files.

Keep all required race definitions together in one active `races_` file unless the loader has been changed to merge them.

Renaming a copied file does not change the race IDs inside it.

---

## Troubleshooting

### My race is not appearing

Check that:

- The filename begins with `races_` and ends in `.json`.
- All required fields are present.
- Another race file is not replacing the collection.
- You generated a new world after making changes.

### No civilizations are being generated

Check that `civilization_number` is greater than zero and that valid civilization Name Systems are provided.

### Fewer settlements appear than expected

Settlement placement attempts can fail.

Check that valid biomes exist in the generated world and that suitable tiles are available.

### Names are missing or generation fails

Verify that every referenced Name System exists and contains nonempty lists of name parts.

### Buildings are missing

Check both `capital_buildings` and `settlement_buildings`.

Building IDs must be registered in the game, and the generated town must have room for placement.

### A profession produces nothing

Check its assigned worker range, regional resources, and required ingredients.

Adding workers does not guarantee successful production.

### The currency causes an error

Verify that `currency` references an existing generated coin ID, such as `gold_coin`.

### Character creation fails

Check the dietary profile reference and ensure the available dietary entries can restore every defined need.

### The game crashes after editing a race

Check for:

- Invalid JSON syntax
- Missing required fields
- Unknown referenced IDs
- Invalid colors
- Invalid population or currency ranges
- Dietary definitions that cannot satisfy character needs