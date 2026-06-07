# Installing Mods
Adventure uses a JSON-based modding system. Most game content can be modified without changing any Python code.

Mods are installed by placing JSON files inside the game's data folder.

***

## Data Folder
The data folder contains the files used to generate the game world.

***

## File Prefixes
Adventure uses file prefixes to determine how a JSON file should be loaded.

When creating a new data file, the filename must begin with the appropriate prefix.

### Race Files
Files containing race definitions must begin with:

```races_```

Examples:
* races_standard.json
* races_elves.json
* races_mymod.json

### Name System Files
Files containing name system definitions must begin with:

```namesystems_```

Examples:
* namesystems_standard.json
* namesystems_fantasy.json
* namesystems_mymod.json

### Why Prefixes Matter
Adventure uses the filename prefix to determine how the contents of a file should be processed.

For example:

```races_elves.json```

will be loaded as race data, while:

```elves.json```

may be ignored because it does not contain a recognized prefix.

When creating new content, always use the correct prefix for the type of data you are adding.

***

## Creating a Mod
The easiest way to create a mod is to copy one of the existing JSON files and modify it.

For example:

```races_standard.json```

could be copied and renamed to:

```races_my_mod.json```

You can then edit the contents without affecting the original file.

***

## Combining Mods
Adventure loads data from multiple JSON files. This allows you to organize content into separate files.

This makes it easier to manage large amounts of custom content.

***

## Recommended Workflow
1. Create a backup of your save files.
2. Copy an existing JSON file.
3. Rename the copy.
4. Make your changes.
5. Generate a new world to test the mod.

***

## Troubleshooting

### My changes aren't appearing
World generation data is created when a new world is generated. If you modify races, biomes, name systems, or world settings, you may need to start a new game and generate a new world before the changes become visible.

### The game crashes after I edit a JSON file
JSON files must follow proper JSON syntax.

Common mistakes include:
* Missing commas
* Missing quotation marks
* Missing brackets ({}, [])
* Invalid color values

If the game fails to load after editing a file, validate the JSON and check for syntax errors.