# World Settings

The `world_settings.json` file controls how Adventure generates new worlds.

This includes:

- World size
- Island generation
- Local map size
- Initial settlement production
- Calendar settings
- Noise generation settings
- Biome definitions
- Biome-specific natural resource ranges

Changes should be tested by generating a new world.

---

## General Settings

### world_size

Controls the width and height of the overworld map.

```json
"world_size": 300
```

A value of `300` creates a map that is 300 tiles wide and 300 tiles tall.

Larger worlds may take longer to generate.

### num_islands

Controls the number of islands requested during world generation.

```json
"num_islands": 1
```

### island_spread

Controls the spread of generated island positions.

```json
"island_spread": 0.3
```

### min_island_spacing

Controls the minimum spacing between generated island positions.

```json
"min_island_spacing": 50
```

Use `null` to leave minimum spacing unspecified:

```json
"min_island_spacing": null
```

### local_map_size

Controls the size of generated local maps.

```json
"local_map_size": 50
```

Larger values create larger local areas.

Local map size also contributes to the base time required for overworld movement. Character Speed and encumbrance further modify travel time.

### initial_production_cycles

Controls how many settlement production cycles run during world generation.

```json
"initial_production_cycles": 50
```

These cycles establish initial inventories and allow professions to process ingredients into finished goods before play begins.

Higher values can affect starting stock, prices, and minted currency. They do not guarantee that every item will be available.

---

## Calendar

The `calendar` object defines the months and weekday names used by the game.

```json
"calendar": {
	"months": [
		{"name": "Januwere", "days": 31},
		{"name": "Febuwere", "days": 28}
	],
	"weekdays": [
		"Varan",
		"Tolden",
		"Carrow",
		"Merek",
		"Roake",
		"Velis",
		"Hestyr"
	]
}
```

This shortened example demonstrates the format. The standard calendar contains twelve months.

### months

An ordered list of months. Each month requires:

- `name`: The displayed month name.
- `days`: The number of days in the month.

### weekdays

An ordered list of weekday names.

---

## Noise Types

The `noise_types` object configures three noise maps:

- `elevation`
- `moisture`
- `temperature`

Each uses the same configuration structure.

```json
"noise_types": {
	"elevation": {
		"seed": 0,
		"octaves": 10,
		"persistence": 0.5,
		"lacunarity": 2.0,
		"falloff": {
			"type": "radial",
			"strength": 0.5
		},
		"zoom": 0.5,
		"redistribution": 1.0
	}
}
```

This example shows only elevation. Keep moisture and temperature definitions in the complete file as well.

### seed

Sets the seed supplied to the noise generator.

```json
"seed": 12345
```

Noise seeds control terrain generation, not every random process in Adventure. Matching noise seeds do not guarantee identical settlements, populations, or economies.

### octaves

Controls the number of noise layers.

```json
"octaves": 10
```

More octaves add finer detail.

### persistence

Controls the contribution of successive noise layers.

```json
"persistence": 0.5
```

Higher values give finer layers more influence.

### lacunarity

Controls how frequency changes between noise layers.

```json
"lacunarity": 2.0
```

### falloff

Configures the falloff applied to the noise map.

```json
"falloff": {
	"type": "radial",
	"strength": 0.5
}
```

#### type

- `radial`: Applies falloff based on distance from the center.
- `edge`: Applies falloff toward map edges.

#### strength

Controls the strength of the falloff effect.

```json
"strength": 0.75
```

When applied to elevation, falloff helps lower terrain toward the surrounding ocean.

### zoom

Controls the scale of noise features.

```json
"zoom": 0.5
```

### redistribution

Controls the redistribution of generated noise values.

```json
"redistribution": 1.0
```

Changing this affects the values used to classify terrain into biomes.

---

## Biomes

The `biomes` list defines terrain classifications and their natural resource ranges.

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

### id

A unique identifier used by the game and other data definitions.

```json
"id": "lowlands"
```

Race settlement settings and fruit definitions can reference biome IDs. Update those references when changing an ID.

### name

The biome's display name.

```json
"name": "Lowlands"
```

### color

The color used to render the biome.

```json
"color": "#6BAF6B"
```

### rules

Defines the noise ranges used to assign tiles to the biome.

```json
"rules": {
	"elevation": [0.3, 0.58],
	"temperature": [0.43, 0.57],
	"moisture": [0.43, 0.57]
}
```

A tile must satisfy the biome's rules.

Supported rule types are:

- `elevation`
- `moisture`
- `temperature`

Each range contains a minimum and maximum value.

### resources

Defines the minimum and maximum abundance of each natural resource.

| Resource | Influences |
| --- | --- |
| `fauna` | Hunter output |
| `flora` | Fruit gathering |
| `mineral` | Miner output and player mining success |
| `trees` | Tree Cutter output |
| `water` | Water gathering and Water Collector output |

When a region is created, each resource value is randomly selected within its biome's configured range.

For example:

```json
"mineral": [60, 100]
```

produces regional mineral values between 60 and 100.

Use equal endpoints for a fixed value:

```json
"trees": [0, 0]
```

Resource ranges should use integers from 0–100, with the minimum no greater than the maximum.

Settlements use their region's resource values.