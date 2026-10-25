# Dietary Profiles

Dietary Profiles define which items restore a character's needs and how much each item restores.

Profiles are assigned to races. Characters inherit dietary traits from their ancestry.

Dietary Profiles are defined in JSON files beginning with `dietaryprofiles_`, such as `dietaryprofiles_standard.json`.

---

## Profile Structure

Each profile contains an identifier and a set of item entries.

```json
{
	"human_dietaryprofile": {
		"fruit": {
			"hunger": 15
		},
		"animal_meat": {
			"hunger": 25
		},
		"water": {
			"thirst": 25
		}
	}
}
```

This profile allows:

- Fruit to restore 15 Hunger.
- Animal Meat to restore 25 Hunger.
- Water to restore 25 Thirst.

Need values belong to the dietary profile rather than being universal effects shared by every character.

---

## Profile Identifier

The outer key identifies the profile.

```json
"human_dietaryprofile"
```

Races reference this ID through their `dietary_profile` field.

```json
"dietary_profile": "human_dietaryprofile"
```

Multiple races can reference the same profile.

---

## Item Entries

Each entry references either an exact item ID or an item's `type_id`.

### Exact Item IDs

Use an exact ID to define effects for a particular item.

```json
"water": {
	"thirst": 25
}
```

### Item Types

Use a shared `type_id` to cover multiple item varieties.

```json
"fruit": {
	"hunger": 15
}
```

Generated fruit items use `type_id = "fruit"`, so this entry applies to all fruit varieties unless an exact item entry overrides it.

Similarly:

```json
"wine": {
	"thirst": 25
}
```

applies to generated fruit wine varieties.

Item categories used by Market filters are not used for dietary matching.

---

## Matching Priority

When determining an item's effects, the game checks:

1. The exact item ID.
2. The item's `type_id`, if no exact entry exists.

An exact entry replaces the shared type entry for that item. The values are not combined.

For example, if an item has ID `apple` and type `fruit`:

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

Apples restore 25 Hunger, while other fruit varieties restore 15.

If neither the item ID nor its type matches an entry, the item provides no need restoration for that character.

---

## Need Values

Each item entry maps need IDs to restoration amounts.

```json
"example_food": {
	"hunger": 20,
	"thirst": 5
}
```

An item can restore more than one need.

Need IDs must match the character's need definitions. Effects for needs the character does not have are ignored.

Restoration cannot increase a need above its maximum value.

Dietary Profiles do not define maximum need values or decay rates. Those are defined in the race's `needs` field.

---

## Standard Profiles

### Humans

```json
"human_dietaryprofile": {
	"fruit": {
		"hunger": 15
	},
	"animal_meat": {
		"hunger": 25
	},
	"water": {
		"thirst": 25
	}
}
```

### Dwarves

```json
"dwarf_dietaryprofile": {
	"fruit": {
		"hunger": 15
	},
	"animal_meat": {
		"hunger": 25
	},
	"wine": {
		"thirst": 25
	}
}
```

Both standard races have Hunger and Thirst. Humans restore Thirst with Water, while Dwarves restore it with Wine.

Wine satisfies the Dwarf's existing Thirst need; it does not require a separate Alcohol need.

---

## Ancestry and Inheritance

Characters receive their own dietary profile generated from their ancestry.

For mixed ancestry:

- Dietary entries can be inherited from different ancestral races.
- Ancestry ratios influence inheritance chances.
- Restoration values are selected from an ancestral profile rather than averaged.

Two characters with the same ancestry ratios can therefore have different dietary compatibility.

The game also checks that every generated need has at least one dietary entry with a positive restoration value. If necessary, it adds a suitable entry from an ancestral profile.

This check does not guarantee that suitable supplies will be available in the character's location.

---

## Automatic Consumption

The player's automatic consumption uses their inherited dietary profile to identify suitable carried items.

When a need reaches 25 or lower, the player attempts to consume compatible items from their inventory.

An item that restores a need for one character may not restore it for another.

---

## Creating a New Profile

1. Add a unique profile ID to your dietary profile definitions.
2. Add entries for existing item IDs or shared item types.
3. Assign positive restoration amounts for the intended needs.
4. Reference the profile from a race.
5. Generate a new character and test dietary compatibility.

Example:

```json
{
	"fruit_eater_dietaryprofile": {
		"fruit": {
			"hunger": 25
		},
		"water": {
			"thirst": 25
		}
	}
}
```

Assign it to a race with:

```json
"dietary_profile": "fruit_eater_dietaryprofile"
```

This example supports Hunger and Thirst through Fruit and Water.

---

## Loading Multiple Files

The current loader replaces the Dietary Profile collection each time it processes a `dietaryprofiles_` file.

Keep all required profiles together in one active file unless the loader has been changed to merge definitions.

---

## Troubleshooting

### My race cannot find its profile

Check that the race's `dietary_profile` value exactly matches a loaded profile ID.

Also check that another dietary profile file is not replacing the collection.

### An item does not restore a need

Check that:

- The profile references the correct item ID or `type_id`.
- The restoration amount is positive.
- The need ID matches a need the character has.
- An exact item entry is not overriding the shared type entry.

### Character creation fails

Ensure the ancestral profiles contain positive restoration values for every need the character can inherit.

Also confirm that referenced items or item types exist in the game.

### My mixed-ancestry character has unexpected dietary traits

Inheritance is probabilistic. Ancestry ratios influence the result but do not produce a simple average of the ancestral profiles.

### My changes do not affect an existing character

Characters store their generated dietary profiles. Create a new character in a new game to test changes.