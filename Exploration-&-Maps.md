# Exploration & Maps

Adventure's world contains procedurally generated civilizations, settlements, and regional environments.

Travel across the overworld, enter towns and wilderness maps, discover settlements, and use maps to find new destinations.

---

## Overworld Travel

The overworld represents the world at a regional scale.

Movement supports eight directions using the arrow keys and number keys. See [Controls](Controls) for the full movement layout.

The world wraps at its edges. Traveling beyond one edge places the character on the opposite side.

### Travel Time

Overworld movement advances game time.

Travel time depends on:

- Local map size
- The character's Speed skill
- Carried weight relative to carrying capacity

Higher Speed reduces travel time. Over-encumbrance increases it.

Needs decrease as time advances, so carry enough compatible food and drink for the journey.

NPC activity also continues as time passes, including offscreen town activity and migration between settlements.

---

## Local Maps

Press **5** while on the overworld to enter the current region.

Settlement regions provide town maps containing buildings and residents. Other regions provide biome-based wilderness maps.

The character's entry position depends on the direction from which they last traveled on the overworld. For example, traveling north places them near the southern edge of the local map.

Move beyond a local map's boundary to return to the overworld.

### Buildings

Step onto a building's entrance to open its interaction window.

| Building | Function |
| --- | --- |
| Market | Buy and sell items |
| Bank | Exchange currency and manage checking accounts |
| Mine | Gather ore while carrying a pickaxe |

---

## Discovering Settlements

Characters discover settlements in their current overworld tile and the eight surrounding tiles.

Discovery also works across the world's wrapped edges.

Newly discovered settlements are added to that character's known locations and displayed on their overworld map.

### Known Locations

Open the Character Sheet with **@** and select the Locations tab to view discovered settlement names and coordinates.

The list can be sorted by:

- Name
- Distance

Location knowledge belongs to the individual character.

Discovering a settlement records its actual coordinates. This is separate from the potentially inaccurate coordinates written on a map item.

---

## Map Items

Maps are individual inventory items containing information about a particular settlement.

Cartographers produce maps using Parchment and Ink. Maps can be purchased from settlement Markets when available, and characters with the Cartography skill can draw their own.

Each map records:

- A destination name
- Overworld coordinates
- A Cartography level
- A creator, when provided

The map's description includes its recorded coordinates.

### Following a Map

1. Obtain a map.
2. Check its destination and recorded coordinates.
3. Travel toward those coordinates on the overworld.
4. Find the destination through normal settlement discovery.

A map provides directions rather than automatic travel. Its recorded coordinates may be inaccurate.

### Drawing a Map

Drawing a map requires:

- A known destination
- The Cartography skill
- One Parchment, including supported species-specific parchment variants
- One Ink

Drawing consumes the materials, advances time by 60 ticks, and awards Cartography XP upon completion.

The finished map is added to the character's inventory.

### Map Accuracy

The creator's Cartography level determines the percentage chance of recording the destination's correct coordinates.

| Cartography Level | Chance of Passing the Accuracy Check |
| --- | --- |
| 1 | 1% |
| 25 | 25% |
| 50 | 50% |
| 75 | 75% |
| 100 | 100% |

If the check fails, the recorded coordinates are randomly selected from the entire world.

An inaccurate map can therefore direct the character far from the intended destination.

### Map Prices

A map's base value combines:

- The base value of Parchment
- The base value of Ink
- Its Cartography level

Market prices then reflect the settlement economy's pricing modifiers.

Higher-level maps have higher base values, but price alone does not guarantee correct coordinates.

---

## Planning a Journey

Exploration connects several systems:

- Markets provide supplies and trading opportunities.
- Banks exchange foreign currency for local currency.
- Mining and gathering provide goods to sell.
- Strength determines carrying capacity.
- Speed and encumbrance affect travel time.
- Dietary compatibility determines which supplies sustain the character.

A distant settlement may offer different goods or better prices. Reaching it requires sufficient supplies and manageable carried weight.