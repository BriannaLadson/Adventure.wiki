# Overview

Items represent objects that can be produced, consumed, traded, or used by the player in _Adventure_.

Items are created by professions, stored within settlement Markets, and can affect the economy through supply and demand.

Some items are stackable resources, while others are unique objects with their own properties.

***

# Item Properties

## Value

Items have a value that determines their base worth when traded.

The Market uses this value as a starting point before applying supply and demand modifiers.

***

## Reagents

Some items require other items to be produced.

Reagents define the materials needed to create an item.

Example:

```
Animal Leather

Requires:
Animal Hide
```

***

## Need Values

Some items fulfill character needs when consumed.

| Item | Need |
| --- | --- |
| Fruit | Hunger |
| Animal Meat | Hunger |
| Water | Thirst |
| Wine | Alcohol |

***

## Actions

Some items have actions that can be performed by the player.

Examples:

| Action | Items |
| --- | --- |
| Consume | Fruit, Animal Meat, Water, Wine |
| Use | Maps |

***

# Item Categories

## Raw Materials

Items collected directly from the environment or produced through resource gathering professions.

Examples:

* Animal Corpse
* Wood
* Ore
* Water

***

## Processed Materials

Items created by transforming other materials.

Examples:

* Animal Hide
* Animal Leather
* Coal
* Ink
* Parchment
* Metal Bars

***

## Consumables

Items that fulfill character needs.

Examples:

* Fruit
* Animal Meat
* Water
* Wine

***

## Utility Items

Items that provide functionality to the player.

Examples:

* Maps

***

## Currency

Items used for economic transactions.

Examples:

* Gold Coins
* Platinum Coins