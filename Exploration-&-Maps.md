# Exploration & Maps

Adventure's world contains procedurally generated civilizations, settlements, and regional environments.

Players can travel across the overworld, enter local maps, discover settlements, and purchase maps containing destination coordinates.

***

# Overworld Travel

The overworld represents the world at a regional scale.

Movement supports eight directions:

- North
- South
- East
- West
- Northeast
- Northwest
- Southeast
- Southwest

The world wraps at its edges. Traveling beyond one edge places the player on the opposite side.

***

## Travel Time

Overworld movement advances game time.

Travel time depends on:

- Local map size
- The player's Speed skill
- Carried weight relative to carrying capacity

Higher Speed reduces travel time. Over-encumbrance increases it.

Character needs decrease as time advances, so carry compatible supplies before undertaking a journey.

***

# Local Maps

Entering a region switches from overworld travel to local movement.

Settlement regions provide town maps containing buildings. Other regions provide biome-based local maps.

The player's entry position depends on the direction from which they last traveled on the overworld.

Moving beyond a local map's boundary returns the player to the overworld.

Local movement takes one tick per movement command.

***

## Buildings

Buildings provide access to settlement activities.

Current interactive buildings include:

| Building | Function |
| --- | --- |
| Market | Buy and sell items |
| Bank | Exchange currency and manage checking accounts |
| Mine | Gather ore while carrying a pickaxe |

Approaching a building's entrance opens its interaction popup.

***

# Discovering Settlements

While on the overworld, the player discovers settlements in their current tile and the eight surrounding tiles.

Discovery also works across the world's wrapped edges.

Newly discovered settlements are added to the character's known locations.

***

## Known Locations

The Character Sheet's location list displays discovered settlement names and overworld coordinates.

The list can be sorted by:

- Name
- Distance

Discovering a settlement records its actual coordinates. This is separate from the potentially inaccurate coordinates written on a purchased map.

***

# Maps

Maps are individual inventory items containing information about a particular settlement.

Cartographers produce maps using Parchment and Ink. These maps can be purchased from settlement Markets when available.

Each map has:

- A destination name
- Recorded overworld coordinates
- A cartography level
- An optional creator

The map's description contains its recorded coordinates.

***

## Following a Map

1. Obtain a map from a Market.
2. Check the destination and coordinates in its item information.
3. Travel toward the recorded overworld coordinates.
4. Look for the destination through normal settlement discovery.

A map provides information rather than automatic travel.

***

## Map Accuracy

Maps are not always accurate.

When a map is created, its cartography level determines the percentage chance that its coordinates will be correct.

| Cartography Level | Chance of Correct Coordinates |
| --- | --- |
| 1 | 1% |
| 25 | 25% |
| 50 | 50% |
| 100 | 100% |

If the accuracy check fails, the recorded coordinates are randomly selected from the entire world.

An inaccurate map can therefore direct the player far from its intended destination. Its coordinates are not simply a small offset from the correct location.

***

## Map Prices

A Cartographer's generated map value combines:

- The local cost of Parchment
- The local cost of Ink
- The map's cartography level

Market pricing then applies the settlement economy's modifiers.

Higher-quality maps generally start with higher values, but price alone does not guarantee accurate coordinates.

***

# Planning a Journey

Exploration connects several systems:

- Markets provide supplies and potential trading opportunities.
- Banks exchange foreign currency.
- Mining provides goods that may sell for more elsewhere.
- Strength determines carrying capacity.
- Speed and encumbrance affect travel time.
- Dietary compatibility determines which supplies sustain the character.

A distant destination may offer better prices or different goods, but reaching it requires enough supplies and manageable carried weight.