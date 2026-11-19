# Cartographers

Cartographers create maps that help characters find settlements.

Individual Cartographers use their own location knowledge, supplies, and Cartography skill. They sell finished maps at local Markets and purchase replacement materials when available and affordable.

---

## Requirements

Creating a map requires:

- Knowledge of a destination
- One Parchment
- One Ink

Individual Cartographers can use generic Parchment or supported species-specific parchment variants.

NPC Cartographers begin with a randomized Cartography level and starting supplies of five Parchment and five Ink.

---

## Location Knowledge

Cartographers can create maps of locations recorded in their memory.

All generated NPCs know their starting settlement. Cartographers receive additional starting location knowledge based on their Cartography level.

Higher starting skill levels provide knowledge of a larger portion of the world's locations.

Cartographers can also discover locations while migrating, expanding the destinations they can map.

Knowing a destination's actual coordinates does not guarantee that the Cartographer will record them correctly.

---

## Local Work

When the player is in the Cartographer's town, their work routine can include:

1. Traveling to a Market to sell a carried map.
2. Buying missing Ink or Parchment.
3. Choosing a random known location.
4. Drawing a map of that location.

When buying supplies, Cartographers select the cheapest eligible option available within their budget.

Drawing a map consumes one Parchment and one Ink. The finished map enters the Cartographer's inventory, and the character gains Cartography XP.

The map is sold during a later work action.

---

## Offscreen Work

Cartographers can also work while the player is elsewhere.

When selected for an eligible offscreen work update, a Cartographer performs one simplified activity:

- Sell a carried map
- Buy missing Ink
- Buy missing Parchment
- Create a map of a randomly selected known location

Movement between buildings is omitted.

Offscreen map creation uses the NPC's Cartography level, consumes their supplies, awards Cartography XP, and adds the map to their inventory.

Work still depends on their shift and AI priorities. Survival and migration can take precedence.

---

## Map Information

Each map records:

- A destination name
- Overworld coordinates
- A Cartography level
- A creator, when provided

Maps made by individual NPCs record the Cartographer's name.

The recorded coordinates appear in the item's description.

A map provides directions rather than automatic travel. Characters must travel toward the coordinates and discover the destination normally.

---

## Accuracy

A map's Cartography level determines its percentage chance of passing the coordinate-accuracy check.

| Cartography Level | Chance of Passing the Accuracy Check |
| --- | --- |
| 1 | 1% |
| 25 | 25% |
| 50 | 50% |
| 75 | 75% |
| 100 | 100% |

When the check succeeds, the map records the destination's actual coordinates.

When it fails, the coordinates are randomly selected from the entire world. An inaccurate map can therefore lead far from the intended settlement.

For individual NPCs, the map uses their current Cartography level when created.

---

## Prices and Earnings

A map's base value is calculated as:

```text
Parchment base value + Ink base value + Cartography level
```

This calculation uses the generic Parchment base value, including when a species-specific parchment was consumed.

The local economy determines the final Market price.

Cartographers receive the settlement's currency when selling maps. Their earnings depend on map value, local prices, and the cost of replacement supplies.

Markets have unlimited transaction funding, but material stock and the Cartographer's purchasing budget remain limited.

---

## Production Chain

| Profession | Supplies |
| --- | --- |
| Hunter | Animal carcasses |
| Butcher | Hides obtained from carcasses |
| Paper Maker | Parchment made from hides |
| Wood Burner | Coal made from Wood |
| Ink Maker | Ink made from Coal |
| Cartographer | Maps made from Parchment and Ink |

Shortages earlier in these chains can prevent map production.

Hides also support tanning, and Coal supports several other industries. Cartographers therefore depend on materials that competing professions may consume.

---

## Settlement Production

The settlement-level production system also produces maps separately from individual NPC work.

During a production cycle, each selected active Cartographer worker attempts to use:

- One generic Parchment from settlement stock
- One Ink from settlement stock

Successful production creates a map of a randomly selected world location with a random Cartography level from **1–100**.

These maps enter Market stock directly. Their destinations and levels are not based on an individual NPC's memory or skills.

This abstract production routine currently requires generic Parchment rather than species-specific variants.

---

## Player Cartography

Players with the Cartography skill can also draw maps through the Character Sheet's Crafting tab.

Player mapmaking requires:

- A known destination
- One compatible Parchment
- One Ink

Drawing takes 60 ticks, uses the player's Cartography level, and awards Cartography XP upon completion.

See [Exploration & Maps](Exploration-&-Maps) for map use and player cartography.

---

## Related Pages

- [Professions](Professions)
- [Exploration & Maps](Exploration-&-Maps)
- [Market](Market)
- [Items](Items)