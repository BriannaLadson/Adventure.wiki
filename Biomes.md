# Adding Biomes

Biomes classify terrain during world generation and define regional natural resource ranges.

Each biome defines:

- A unique identifier
- A display name
- A map color
- Rules determining where it can appear
- Natural resource ranges

Biomes are defined in the `biomes` list inside `world_settings.json`.

---

## Biome Structure

```json
{
	"id": "lowlands",
	"name": "Lowlands",
	"color": "#6BAF6B",
	"rules": {
		"elevation": [0.3, 0.58],
		"temperature": [0.43, 0.57],
		"moisture": [0.43, 0.57]
	},
	"resources": {
		"fauna": [40, 80],
		"flora": [50, 90],
		"mineral": [20, 60],
		"trees": [40, 80],
		"water": [40, 70]
	}
}
```

---

## id

The biome's unique identifier.

```json
"id": "lowlands"
```

Other definitions, including race settlement settings and fruit varieties, reference this ID.

Each biome should have a unique ID. References must match it exactly.

---

## name

The biome's display name.

```json
"name": "Lowlands"
```

---

## color

The color used when rendering the biome.

```json
"color": "#6BAF6B"
```

Use a valid hexadecimal color value.

---

## rules

Rules determine which terrain can belong to a biome. A tile must satisfy all specified rules.

```json
"rules": {
	"elevation": [0.3, 0.58],
	"moisture": [0.43, 0.57]
}
```

Each rule contains a minimum and maximum value.

### elevation

Controls the required terrain height.

```json
"elevation": [0.3, 0.58]
```

### moisture

Controls how wet or dry the terrain must be.

```json
"moisture": [0.8, 1.0]
```

### temperature

Controls how hot or cold the terrain must be.

```json
"temperature": [0.0, 0.3]
```

---

## resources

Defines the abundance ranges used when creating regions of this biome.

```json
"resources": {
	"fauna": [40, 80],
	"flora": [50, 90],
	"mineral": [20, 60],
	"trees": [40, 80],
	"water": [40, 70]
}
```

Include all five resource keys.

| Resource | Influences |
| --- | --- |
| `fauna` | Hunter output |
| `flora` | Foragers' chances of gathering fruit |
| `mineral` | Miner output and player mining success |
| `trees` | Tree Cutter output |
| `water` | Water gathering and Water Collector output |

Each resource is randomly assigned an integer within its configured range when the region is created.

Ranges should use integers from 0–100, with the minimum no greater than the maximum.

Equal endpoints produce a fixed value:

```json
"trees": [0, 0]
```

Settlements use the resource values of their region.

---

## Creating a New Biome

Copy an existing biome, give it a unique ID, and modify its rules and resource ranges.

Add the definition to the `biomes` list in `world_settings.json`.

### Example: Swamp

```json
{
	"id": "swamp",
	"name": "Swamp",
	"color": "#2F5E3B",
	"rules": {
		"elevation": [0.3, 0.5],
		"moisture": [0.8, 1.0]
	},
	"resources": {
		"fauna": [50, 90],
		"flora": [70, 100],
		"mineral": [10, 40],
		"trees": [50, 90],
		"water": [80, 100]
	}
}
```

This definition targets low, wet terrain and gives it abundant vegetation and water.

### Example: Desert

```json
{
	"id": "desert",
	"name": "Desert",
	"color": "#D2B48C",
	"rules": {
		"elevation": [0.3, 0.58],
		"moisture": [0.0, 0.2],
		"temperature": [0.7, 1.0]
	},
	"resources": {
		"fauna": [0, 30],
		"flora": [0, 20],
		"mineral": [40, 80],
		"trees": [0, 10],
		"water": [0, 10]
	}
}
```

This definition targets hot, dry terrain with limited vegetation and water.

Custom rules can overlap existing biomes. Review the existing definitions and their order when adding a biome.

---

## Using Custom Biomes

### Settlement Placement

Races can restrict settlement generation to specific biomes:

```json
"settlement_biomes": [
	"swamp"
]
```

This allows settlements belonging to that race to spawn in the Swamp biome. It does not guarantee that a settlement will be placed there.

### Fruit Availability

Fruit definitions list the biomes where they can be gathered:

```json
"biomes": [
	"swamp"
]
```

Add the custom biome's ID to the appropriate fruit definitions to make those fruits available to Foragers there.

High flora abundance alone does not make a fruit available. The fruit must also be compatible with the biome.

---

## Troubleshooting

### My biome never appears

Possible causes include:

- Rules are too restrictive for the generated noise values.
- Its rules overlap another biome that takes precedence.
- The definition was not added to the `biomes` list.

Review overlapping definitions, broaden the ranges if necessary, and generate a new world.

### My biome appears everywhere

Its rules may be too broad.

For example:

```json
"elevation": [0.0, 1.0]
```

matches the full elevation range. Add or narrow moisture and temperature rules to restrict placement.

### Settlements are not spawning in my biome

Make sure the biome ID appears in the race's `settlement_biomes` list and matches exactly.

The generated world must also contain suitable tiles and enough space for settlement placement.

### Foragers are not producing fruit

Check that:

- The settlement has Foragers.
- The region has a flora value greater than zero.
- At least one forageable fruit lists the biome in its `biomes` field.

### The game crashes after adding a biome

Check JSON syntax and include all required fields:

- `id`
- `name`
- `color`
- `rules`
- `resources`

Include all five resource keys and use valid integer ranges.

### My changes do not affect an existing world

Generate a new world to test biome definitions and resource ranges.