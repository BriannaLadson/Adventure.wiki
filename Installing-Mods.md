# Installing Mods

Adventure uses a JSON-based modding system. Supported game data can be modified without changing Python code.

Mods are installed by placing JSON files inside the game's `data` folder.

***

## Data Folder

The `data` folder contains definitions used to initialize game content and generate worlds.

Use the existing files as references for the required structure and fields.

***

## File Prefixes

Adventure uses filename prefixes to determine how JSON files should be loaded.

| Prefix | Content | Example |
| --- | --- | --- |
| `races_` | Races and civilization settings | `races_mymod.json` |
| `namesystems_` | Name generation systems | `namesystems_mymod.json` |
| `dietaryprofiles_` | Dietary profiles | `dietaryprofiles_mymod.json` |
| `fruits_` | Fruit varieties | `fruits_mymod.json` |
| `ores_` | Ore types | `ores_mymod.json` |
| `metals_` | Metals used to generate bars, coins, and pickaxes | `metals_mymod.json` |
| `professions_` | Custom profession names and IDs | `professions_mymod.json` |
| `skills_` | Skill definitions | `skills_mymod.json` |

Custom profession definitions do not automatically implement new production behavior. Additional behavior may require Python changes.

### World Settings

World settings use the exact filename:

`world_settings.json`

This file contains world generation, biome, resource range, and calendar settings. Edit the existing file rather than creating a prefixed alternative.

### Why Prefixes Matter

For example, `races_elves.json` is recognized as race data. A file named `elves.json` has no recognized prefix and is ignored.

Files must also end in `.json`.

***

## Creating a Mod

The easiest way to create a mod is to copy an existing JSON file and use its structure as a reference.

For example:

1. Copy `fruits_standard.json`.
2. Rename the copy to `fruits_mymod.json`.
3. Keep only the definitions needed for your mod.
4. Give new content unique IDs.
5. Edit the definitions and test them in a new world.

Renaming a file does not change the IDs inside it.

***

## Metals and Generated Items

Metal definitions contain a name and base value:

```json
{
	"silver": {
		"name": "Silver",
		"base_value": 15
	}
}
```

The game automatically generates:

- `silver_bar`
- `silver_coin`
- `silver_pickaxe`

The generated bar's smelting recipe references `silver_ore`. Add that ore to an `ores_` file as well.

Wine types and brewing recipes are similarly generated from fruit definitions.

Separate `bars_` and `coins_` files are no longer used in v0.18.0.

***

## References Between Files

Some definitions refer to other content by ID.

For example:

- Races reference dietary profiles and name systems.
- Civilization settings reference currencies, professions, and building types.
- Fruit definitions reference biomes.
- Generated metal bars reference matching ore IDs.

Referenced IDs must exist. Display names do not replace IDs.

***

## Combining Mods

Adventure reads recognized JSON files from the `data` folder, but support for combining definitions depends on the loader.

Use unique IDs and avoid relying on file loading order. Some loaders replace an entire collection rather than merging definitions across files.

Copying a standard file and changing its filename does not guarantee that both files' definitions will be combined.

***

## Recommended Workflow

1. Back up your saves and original data files.
2. Choose the appropriate existing file as a reference.
3. Create or edit definitions using the correct filename.
4. Check IDs and references.
5. Validate the JSON.
6. Generate a new world and test the changes.

***

## Troubleshooting

### My changes aren't appearing

Existing saves retain previously generated content. Start a new game and generate a new world when testing data changes.

Also check that the filename has a recognized prefix and ends in `.json`. World settings must be stored in `world_settings.json`.

### Content disappears when I add another file

Some loaders replace their collection when another file of the same type is loaded.

Combine the relevant definitions into one file for that data type, or update the loader to merge definitions.

### The game crashes after I edit a JSON file

Check both JSON syntax and the values expected by the game.

Common problems include:

- Missing commas or quotation marks
- Trailing commas
- Missing or mismatched braces and brackets
- Missing required fields
- References to IDs that do not exist
- Invalid color values or resource ranges

A file can contain valid JSON and still have invalid game data. Compare its structure and values with the standard definitions.