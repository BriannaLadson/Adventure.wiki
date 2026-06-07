# Adding Biomes

Biomes determine how different parts of the world are classified during world generation.

Each biome defines:

* A unique identifier
* A display name
* A map color
* A set of rules that determine where the biome can appear

Biomes are defined inside `world_settings.json`.

---

## Biome Structure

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

---

## id

The biome's unique identifier.

Example:

```json
"id": "lowlands"
```

This value is used internally by the game and may be referenced by other systems such as races.

Each biome should have a unique id.

---

## name

The biome's display name.

Example:

```json
"name": "Lowlands"
```

This is the name shown to players and used throughout the game.

---

## color

The color used when rendering the biome on the overworld map.

Example:

```json
"color": "#6BAF6B"
```

Colors should be specified using hexadecimal color values.

---

## rules

Rules determine when a tile belongs to a biome.

Example:

```json
"rules": {
    "elevation": [0.3, 0.6],
    "moisture": [0.3, 0.6]
}
```

A tile must satisfy all rules in order to be assigned to the biome.

---

## Rule Types

Adventure currently supports the following biome rules:

### elevation

Controls the terrain height required for the biome.

Example:

```json
"elevation": [0.3, 0.6]
```

This biome can only appear on tiles with an elevation value between `0.3` and `0.6`.

### moisture

Controls how wet or dry the terrain must be.

Example:

```json
"moisture": [0.8, 1.0]
```

This biome can only appear on tiles with a moisture value between `0.8` and `1.0`.

### temperature

Controls how hot or cold the terrain must be.

Example:

```json
"temperature": [0.0, 0.3]
```

This biome can only appear on tiles with a temperature value between `0.0` and `0.3`.

---

## Creating a New Biome

The easiest way to create a biome is to copy an existing biome and modify its values.

Example:

```json
{
    "id": "swamp",
    "name": "Swamp",
    "color": "#2F5E3B",
    "rules": {
        "elevation": [0.2, 0.5],
        "moisture": [0.8, 1.0]
    }
}
```

This biome will appear in low elevation areas with very high moisture.

---

## Example: Desert Biome

```json
{
    "id": "desert",
    "name": "Desert",
    "color": "#D2B48C",
    "rules": {
        "elevation": [0.2, 0.6],
        "moisture": [0.0, 0.2],
        "temperature": [0.7, 1.0]
    }
}
```

This biome will appear in hot, dry regions.

---

## Using Custom Biomes

Once a biome has been added, it can be referenced by other game systems.

For example, races can restrict settlement generation to specific biomes:

```json
"settlement_biomes": [
    "swamp"
]
```

This would allow settlements belonging to that race to spawn in the Swamp biome.

---

## Troubleshooting

### My biome never appears

Common causes include:

* Rule values are too restrictive.
* Another biome is matching the terrain first.
* The biome id contains a typo.

Try broadening the biome's rule ranges and generating a new world.

### My biome appears everywhere

The biome's rule ranges may be too broad.

Example:

```json
"elevation": [0.0, 1.0]
```

This matches every possible elevation value.

Try narrowing the rule ranges.

### Settlements are not spawning in my biome

Make sure the biome id is listed in the race's `settlement_biomes` field.

Example:

```json
"settlement_biomes": [
    "swamp"
]
```

The biome id must match exactly.