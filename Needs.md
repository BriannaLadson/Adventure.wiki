# Needs

Needs represent requirements a character must satisfy to survive.

A character's needs, maximum need values, decay rates, and dietary compatibility are generated from their ancestry.

---

## Current Needs

Needs depend on the character's ancestry and the loaded race definitions.

Examples include:

| Need | Description |
| --- | --- |
| Hunger | Restored by consuming compatible food. |
| Thirst | Restored by consuming compatible drinks. |
| Alcohol | Restored by consuming compatible alcoholic drinks, for characters with this need. |

Not every character has the same needs.

---

## Need Decay

Needs decrease as game time advances.

Each need has its own maximum value and decay rate. These properties can differ between characters based on ancestry.

Activities that advance time, including travel and mining, also advance need decay.

---

## Restoring Needs

Needs are restored by consuming compatible items.

Dietary compatibility is generated from the character's ancestry. Characters with mixed ancestry can inherit dietary traits from different ancestral races.

An item that satisfies one character's needs may not satisfy another's.

Consuming an item cannot raise a need above its maximum value.

---

## Automatic Consumption

When one or more of the player's needs reach **25** or lower, the player automatically consumes suitable items from their inventory if they are available.

If no suitable item is available, the player receives a warning notification.

Players should carry compatible supplies before traveling or spending extended periods mining.

---

## Death

If any need reaches **0** and is not restored by automatic consumption during the update, the character dies.