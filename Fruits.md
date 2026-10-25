# Adding Fruits

Fruits are item types that can be gathered by settlement Foragers, traded in Markets, consumed by compatible characters, and used to produce wine.

Fruit definitions are stored in JSON files beginning with `fruits_`, such as `fruits_standard.json`.

Adding a fruit automatically generates its corresponding wine and brewing recipe.

---

## Fruit Structure

```json
{
	"apple": {
		"name": "Apple",
		"base_value": 2,
		"weight": 1,
		"can_forage": true,
		"biomes": [
			"lowlands",
			"coldlands",
			"highlands"
		]
	}
}
```

---

## Identifier

The outer key identifies the fruit.

```json
"apple"
```

Use a unique ID. This ID is also used when generating the fruit's wine and brewing recipe.

For example, `apple` generates:

- Wine item: `apple_wine`
- Brewing recipe: `make_apple_wine`

---

## Fields

| Field | Purpose | Default if omitted |
| --- | --- | --- |
| `name` | Display name | Required |
| `base_value` | Starting value for Market pricing | `1` |
| `weight` | Weight per unit | `1` |
| `can_forage` | Whether Foragers can gather the fruit | `false` |
| `biomes` | Biome IDs where gathering is allowed | `[]` |

### name

The fruit's display name.

```json
"name": "Apple"
```

The generated wine uses this name followed by `Wine`, such as `Apple Wine`.

### base_value

The starting value used for pricing.

```json
"base_value": 2
```

Actual Market prices depend on local supply and demand.

### weight

The weight of one unit.

```json
"weight": 1
```

Carried fruit contributes to character encumbrance.

### can_forage

Determines whether settlement Foragers can gather the fruit.

```json
"can_forage": true
```

Setting this to `false` does not remove the fruit or prevent wine generation. It prevents Foragers from producing it.

### biomes

Lists the biomes where the fruit can be gathered.

```json
"biomes": [
	"lowlands",
	"coldlands"
]
```

IDs must match biome definitions in `world_settings.json`.

An empty list provides no valid gathering locations.

---

## Foraging

Settlement Foragers can gather a fruit when:

- Its `can_forage` value is `true`.
- Its `biomes` list includes the settlement's regional biome.

Regional flora abundance affects the chance of successfully gathering fruit.

Foragers choose between gathering fruit and gathering water. When gathering fruit, they randomly select from the compatible varieties.

Defining a fruit does not guarantee that every Market will stock it.

---

## Dietary Compatibility

All fruit varieties use the shared item type `fruit`.

A dietary profile can therefore define restoration for all fruits:

```json
"fruit": {
	"hunger": 15
}
```

An exact fruit ID can override the shared entry:

```json
{
	"example_dietaryprofile": {
		"fruit": {
			"hunger": 15
		},
		"apple": {
			"hunger": 25
		}
	}
}
```

In this example, Apples restore 25 Hunger and other fruits restore 15.

Restoration depends on the character's inherited dietary profile. It is not set by the fruit's base value or weight.

---

## Generated Wines

Each fruit generates a corresponding wine.

| Property | Generated Value |
| --- | --- |
| ID | Fruit ID followed by `_wine` |
| Name | Fruit name followed by `Wine` |
| Item type | `wine` |
| Base value | Twice the fruit's base value |
| Weight | `2` |

For example, an Apple with a base value of 2 generates Apple Wine with a base value of 4.

Generated wines use the shared dietary type `wine`. A dietary profile can define their effects with:

```json
"wine": {
	"thirst": 25
}
```

---

## Brewing Recipes

Each generated wine receives a recipe that consumes one matching fruit and produces one wine.

| Ingredient | Product |
| --- | --- |
| 1 Apple | 1 Apple Wine |
| 1 Grape | 1 Grape Wine |
| 1 Pineapple | 1 Pineapple Wine |

Recipes are assigned to the Brewer profession.

Wine production requires Brewers and the matching fruit in the settlement's inventory.

---

## Market Categories

Fruit varieties automatically receive these categories:

- `Food`
- `Fruit`

Generated wines receive:

- `Drink`
- `Wine`

These categories are assigned in Python. The current fruit JSON loader does not read a `categories` field.

---

## Creating a New Fruit

Create a file such as `fruits_mymod.json`:

```json
{
	"mango": {
		"name": "Mango",
		"base_value": 3,
		"weight": 2,
		"can_forage": true,
		"biomes": [
			"hotlands"
		]
	}
}
```

This adds:

- Mango
- Mango Wine
- A brewing recipe converting one Mango into one Mango Wine

Foragers in Hotlands settlements can gather Mangoes.

If the character's dietary profile includes `fruit` or `wine`, those entries also apply to the new varieties unless exact item entries override them.

---

## Loading Multiple Files

Fruit definitions are merged into the game's fruit and item registries.

You can organize different fruits across multiple `fruits_` files.

Use unique IDs. Duplicate IDs overwrite earlier definitions, so do not rely on file loading order.

---

## Troubleshooting

### My fruit is not appearing in Markets

Check that:

- The filename begins with `fruits_` and ends in `.json`.
- `can_forage` is `true`.
- The fruit lists the settlement's biome.
- The settlement has Foragers.
- Regional flora abundance allows successful gathering.
- Production cycles have run.

### My fruit exists, but Foragers never gather it

Check `can_forage` and the biome IDs. Both conditions must allow gathering.

### The fruit does not restore Hunger

Check the character's dietary profile.

It must include a compatible entry for the exact fruit ID or the shared `fruit` type.

### The generated wine is not available

Wine generation creates the item definition, not starting stock.

Brewers must have the matching fruit available before they can produce it.

### Changing the fruit's weight does not change wine weight

Generated wines have a fixed weight of 2. They do not inherit the fruit's weight.

### My custom categories are ignored

The current loader does not read categories from fruit JSON. Fruit and wine categories are assigned by their Python classes.

### My changes do not affect my current game

Generate a new world and character when testing changes to loaded item definitions.