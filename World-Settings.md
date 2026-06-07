# World Settings

The `world_settings.json` file controls how Adventure generates new worlds.

This includes:

* World size
* Island generation
* Local map size
* Noise generation settings
* Biome definitions

---

## General Settings

### world_size

Controls the width and height of the overworld map.

Example:

```json
"world_size": 300
```

A world size of `300` creates a map that is 300 tiles wide and 300 tiles tall.

Larger values create larger worlds but may increase world generation times.

### num_islands

Controls how many islands are generated.

Example:

```json
"num_islands": 3
```

Higher values create multiple landmasses instead of a single continent.

### island_spread

Controls how far apart generated islands can appear.

Example:

```json
"island_spread": 0.3
```

Lower values tend to cluster islands closer together.

Higher values spread islands farther apart.

### min_island_spacing

Controls the minimum distance between islands.

Example:

```json
"min_island_spacing": 50
```

Set to `null` to disable minimum spacing.

### local_map_size

Controls the size of local maps generated when entering a location.

Example:

```json
"local_map_size": 100
```

Larger values create larger local areas for exploration.

---

## Noise Types

Adventure generates worlds using three noise maps:

* Elevation
* Moisture
* Temperature

Each noise type uses the same configuration format.

Example:

```json
"elevation": {
    "seed": 0,
    "octaves": 10,
    "persistence": 0.5,
    "lacunarity": 2.0,
    "falloff": {
        "type": "radial",
        "strength": 0.5
    },
    "zoom": 1.0,
    "redistribution": 1.0
}
```

### seed

Controls the random seed used by the noise generator.

Example:

```json
"seed": 12345
```

Changing the seed creates a different world while keeping all other settings the same.

### octaves

Controls the amount of detail in the noise map.

Example:

```json
"octaves": 10
```

Higher values produce more detailed terrain.

Lower values produce smoother terrain.

### persistence

Controls how much influence higher octaves have on the final result.

Example:

```json
"persistence": 0.5
```

Lower values produce smoother terrain.

Higher values increase variation.

### lacunarity

Controls how quickly detail increases between octaves.

Example:

```json
"lacunarity": 2.0
```

Increasing lacunarity generally produces more chaotic terrain.

### falloff

Controls how terrain fades toward the edge of an island.

Example:

```json
"falloff": {
    "type": "radial",
    "strength": 0.5
}
```

#### type

Supported values:

```json
"radial"
```

Creates circular island shapes.

```json
"edge"
```

Creates terrain that fades toward the edges of the map.

#### strength

Controls the strength of the falloff effect.

Example:

```json
"strength": 0.75
```

Higher values create smaller islands surrounded by more ocean.

### zoom

Controls the scale of the noise.

Example:

```json
"zoom": 1.0
```

Lower values create larger terrain features.

Higher values create smaller terrain features.

### redistribution

Controls how noise values are distributed.

Example:

```json
"redistribution": 1.0
```

Increasing redistribution can create more extreme terrain.

Decreasing redistribution creates more gradual transitions.

---

## Biomes

Biomes determine how different parts of the world are classified.

Example:

```json
{
    "id": "lowlands",
    "name": "Lowlands",
    "color": "#6BAF6B",
    "rules": {
        "elevation": [0.3, 0.6],
        "moisture": [0.3, 0.6]
    }
}
```

### id

A unique identifier used internally by the game.

Example:

```json
"id": "lowlands"
```

### name

The display name of the biome.

Example:

```json
"name": "Lowlands"
```

### color

The color used when rendering the biome on the overworld map.

Example:

```json
"color": "#6BAF6B"
```

Colors should be specified using hexadecimal color values.

### rules

Rules determine when a tile belongs to a biome.

Example:

```json
"rules": {
    "elevation": [0.3, 0.6],
    "moisture": [0.3, 0.6]
}
```

A tile must satisfy all rules in order to be assigned to the biome.

Supported rule types include:

* elevation
* moisture
* temperature

Each rule consists of a minimum and maximum value.