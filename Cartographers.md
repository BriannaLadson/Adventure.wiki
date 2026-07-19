# Overview

Cartographers are a settlement profession responsible for producing maps. They support exploration by creating maps that can be purchased from local Markets.

Cartographers are part of the background economy simulation and represent the collective work of a settlement's mapmakers.

***

# Requirements

Cartographers require the following materials:

* Parchment
* Ink

If these materials are unavailable, map production cannot occur.

***

# Production

During the settlement production cycle, each active Cartographer attempts to create a map.

Each successful production attempt consumes:

* 1 Parchment
* 1 Ink

The Cartographer then creates a map containing information about a randomly selected location.

***

# Output

Cartographers produce:

* Maps

Maps are added to the settlement's Market inventory and can be purchased by the player.

***

# Cartography Level

Each map is created with a random cartography level between 1 and 100.

The cartography level represents the quality and accuracy of the map.

Higher cartography levels represent more reliable maps.

***

# Production Chain

Cartographers depend on other professions to create the required materials.

```
Paper Maker
    ↓
Parchment

Ink Maker
    ↓
Ink

Parchment + Ink
    ↓
Cartographer
    ↓
Map
```