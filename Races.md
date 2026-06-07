# Adding Races

Races determine which civilizations and settlements are generated during world creation.

A Race defines:

* The race's name
* How many civilizations are generated
* How many settlements are generated
* Which biomes the race can settle
* Which Name Systems are used
* How settlements appear on the overworld map

Race definitions are stored in files beginning with the `races_` prefix.

Example:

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
        "settlement_char": "T",
        "settlement_char_color": "#000000",
        "settlement_name_systems": [
            "human_settlement_names"
        ]
    }
}
```

---

## Race Structure

Each race contains several fields that control how civilizations and settlements are generated.

---

## Race Identifier

The race identifier is the key used to reference the race internally.

Example:

```json
"human"
```

Each race should have a unique identifier.

---

## name

The display name of the race.

Example:

```json
"name": "Human"
```

This name may be shown to players and used throughout the game.

---

## civilization_number

Controls how many civilizations belonging to the race are generated.

Example:

```json
"civilization_number": 20
```

Higher values create more civilizations.

Lower values create fewer civilizations.

Setting this value to `0` prevents civilizations from being generated for the race.

---

## civilization_name_systems

Controls which Name Systems can be used when generating civilization names.

Example:

```json
"civilization_name_systems": [
    "human_civilization_names"
]
```

Multiple Name Systems can be specified:

```json
"civilization_name_systems": [
    "human_civilization_names",
    "human_empire_names",
    "human_tribal_names"
]
```

When a civilization is generated, one of the available Name Systems will be selected.

---

## settlement_number

Controls how many settlements each civilization attempts to generate.

Example:

```json
"settlement_number": 10
```

Higher values create more settlements.

Lower values create fewer settlements.

Settlement generation may still fail if suitable biome locations cannot be found.

---

## settlement_biomes

Controls which biomes the race can settle.

Example:

```json
"settlement_biomes": [
    "lowlands",
    "wetlands"
]
```

Only biomes listed here are considered valid settlement locations.

Example:

```json
"settlement_biomes": [
    "highlands"
]
```

This race would only create settlements in Highland regions.

Biome ids must match existing biome definitions exactly.

---

## settlement_char

Controls the character used when drawing settlements on the overworld map.

Example:

```json
"settlement_char": "T"
```

Examples:

```json
"settlement_char": "T"
```

Town

```json
"settlement_char": "D"
```

Dwarven Settlement

```json
"settlement_char": "E"
```

Elven Settlement

Any single character can be used.

---

## settlement_char_color

Controls the color used when drawing settlements on the overworld map.

Example:

```json
"settlement_char_color": "#000000"
```

Colors should be specified using hexadecimal color values.

Examples:

```json
"#000000"
```

Black

```json
"#228B22"
```

Green

```json
"#8B4513"
```

Brown

---

## settlement_name_systems

Controls which Name Systems are used when generating settlement names.

Example:

```json
"settlement_name_systems": [
    "human_settlement_names"
]
```

Multiple Name Systems can be specified:

```json
"settlement_name_systems": [
    "human_settlement_names",
    "human_village_names"
]
```

When a settlement is generated, one of the available Name Systems will be selected.

---

## Creating a New Race

Example:

```json
{
    "elf": {
        "name": "Elf",
        "civilization_number": 10,
        "civilization_name_systems": [
            "elf_civilization_names"
        ],
        "settlement_number": 8,
        "settlement_biomes": [
            "lowlands",
            "wetlands"
        ],
        "settlement_char": "E",
        "settlement_char_color": "#228B22",
        "settlement_name_systems": [
            "elf_settlement_names"
        ]
    }
}
```

Save the file using the `races_` prefix.

Example:

```text
races_elves.json
```

---

## Multiple Races

Adventure supports multiple race files.

Example:

```text
data/
├── races_standard.json
├── races_elves.json
├── races_dwarves.json
└── races_orcs.json
```

All races will be loaded during world generation.

---

## Troubleshooting

### My race is not appearing

Make sure the file begins with the correct prefix:

```text
races_
```

Example:

```text
races_elves.json
```

### No settlements are being generated

Verify that:

* The race has valid settlement biomes.
* The biome ids exist.
* The world contains suitable biome tiles.

Example:

```json
"settlement_biomes": [
    "highlands"
]
```

If Highlands are rare, fewer settlements may be generated.

### Civilization names are missing

Make sure the race references a valid civilization Name System.

Example:

```json
"civilization_name_systems": [
    "elf_civilization_names"
]
```

### Settlement names are missing

Make sure the race references a valid settlement Name System.

Example:

```json
"settlement_name_systems": [
    "elf_settlement_names"
]
```

### The game crashes after editing a race

Check for:

* Missing commas
* Missing quotation marks
* Missing brackets (`{}`, `[]`)
* Invalid JSON formatting