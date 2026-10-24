# Adding Name Systems

Name Systems are used to generate procedural names in Adventure.

A Name System consists of one or more lists of name parts. When a name is generated, the game randomly selects one entry from each list and combines them to create the final name.

Name Systems are defined inside files beginning with the `namesystems_` prefix.

Example:

```json
{
    "human_settlement_names": {
        "name": "Human Settlement Names",
        "parts": [
            ["Grae", "Fan", "Gol"],
            ["thorn", "vale", "stead"]
        ]
    }
}
```

---

## Name System Structure

Each Name System contains three components:

* Identifier
* Display Name
* Parts

Example:

```json
"human_settlement_names": {
    "name": "Human Settlement Names",
    "parts": [
        ["Grae", "Fan", "Gol"],
        ["thorn", "vale", "stead"]
    ]
}
```

---

## Identifier

The identifier is the key used to reference the Name System from other game systems.

Example:

```json
"human_settlement_names"
```

This identifier must be unique.

Races use this identifier when selecting which Name Systems should be used for civilizations and settlements.

---

## name

The display name of the Name System.

Example:

```json
"name": "Human Settlement Names"
```

This value exists primarily for organization and readability.

---

## parts

The `parts` field contains the lists used to generate names.

Example:

```json
"parts": [
    ["Grae", "Fan"],
    ["thorn", "vale"]
]
```

When generating a name, the game selects one entry from each list.

Possible results:

* Graethorn
* Graevale
* Fanthorn
* Fanvale

Each additional list increases the number of possible name combinations.

---

## Creating Longer Names

Name Systems can contain more than two parts.

Example:

```json
"parts": [
    ["North", "South"],
    ["wind", "stone"],
    ["hold", "keep"]
]
```

Possible results:

* Northwindhold
* Northstonekeep
* Southwindkeep
* Southstonehold

Adding more parts increases the variety of generated names.

---

## Creating a New Name System

Example:

```json
{
    "elf_settlement_names": {
        "name": "Elf Settlement Names",
        "parts": [
            [
                "Ael",
                "Syl",
                "Lun",
                "Eri"
            ],
            [
                "dor",
                "wyn",
                "riel",
                "thas"
            ]
        ]
    }
}
```

Possible results:

* Aeldor
* Sylwyn
* Lunriel
* Erithas

Save the file using the `namesystems_` prefix.

Example:

```text
namesystems_elves.json
```

---

### Loading Multiple Files

The current loader replaces the loaded Name System collection each time it processes a `namesystems_` file.

To ensure all required systems remain available, keep your standard and custom Name Systems together in one file. Do not rely on multiple files being merged.

---

## Civilization Names

Name Systems can also be used to generate civilization names.

Example:

```json
{
    "elf_civilization_names": {
        "name": "Elf Civilization Names",
        "parts": [
            ["The"],
            [
                " Silver ",
                " Ancient ",
                " Sacred "
            ],
            [
                "Kingdom",
                "Empire",
                "Alliance"
            ]
        ]
    }
}
```

Possible results:

* The Silver Kingdom
* The Ancient Empire
* The Sacred Alliance

Notice that spaces can be included inside name parts when desired.

---

## Using Name Systems

Name Systems are referenced by races.

Example:

```json
"civilization_name_systems": [
    "elf_civilization_names"
],

"settlement_name_systems": [
    "elf_settlement_names"
]
```

When a civilization or settlement is generated, one of the specified Name Systems will be selected.

---

## Troubleshooting

### Names are not appearing

Make sure the Name System file begins with the correct prefix:

```text
namesystems_
```

Example:

```text
namesystems_elves.json
```

### My race is not using the Name System

Verify that the race references the correct identifier.

Example:

```json
"settlement_name_systems": [
    "elf_settlement_names"
]
```

The identifier must match exactly.

### The game crashes after editing a Name System

Check for:

* Missing commas
* Missing quotation marks
* Missing brackets (`{}`, `[]`)
* Incorrect JSON formatting
* Empty lists inside `parts`. Each list must contain at least one string.
* Referenced Name Systems being replaced when another `namesystems_` file loads.